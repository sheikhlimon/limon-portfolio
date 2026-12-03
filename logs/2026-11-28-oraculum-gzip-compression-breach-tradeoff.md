---
title: "Cutting 15 MB Fedora API Responses by 90% Without Exposing Private CVEs"
date: "2026-11-28"
year: 2026
type: log
tags: ["backend", "fedora", "performance", "security"]
---

For Fedora packagers who maintain over a thousand packages, loading the Packager Dashboard hits a single API endpoint (`/api/v2/packager_dashboard`). Under the hood, Oraculum queries roughly 5,500 cached rows across package metadata, Pagure pull requests, and Bugzilla tickets, merges them in Python, and serializes a 10 to 15 MB JSON response.

After a Fedora packager reported slow dashboard loads in the Matrix channel, inspecting the network payload showed we were sending that full uncompressed JSON response all at once. Turning on HTTP compression seemed obvious, except the endpoint also handles authenticated security data.

## the security constraint

Oraculum distinguishes between anonymous visitors and authenticated Fedora packagers via OpenID Connect (Ipsilon SSO). When an unauthenticated user loads a dashboard, the backend queries public Bugzilla tickets (`packager-dashboard_bugs`). When a logged-in member of the `packager` FAS group loads the same route, Oraculum merges private, embargoed CVE tickets (`packager-dashboard_bugs_private`) into the response and sets `Cache-Control: no-store, must-revalidate, max-age=0`.

Enabling global compression across the entire Flask app or Nginx reverse proxy creates two problems:

- Compression side-channel exposure (BREACH): if an endpoint mixes user-controlled or reflected input with sensitive secrets or session tokens in the same compressed HTTP body, an attacker who can inject text and observe response lengths can infer secret bytes.
- Broken proxy streaming: compressing streaming or proxied endpoints buffers chunks instead of flushing them to the client.

Because of those constraints, flipping `COMPRESS_REGISTER = True` globally in Flask was off the table.

## opt-in compression in oraculum

Instead of compressing everything, I configured `flask-compress` in `oraculum/config.py` as explicit opt-in with streaming disabled:

```python
COMPRESS_REGISTER = False
COMPRESS_STREAMS = False
COMPRESS_ALGORITHM = ["gzip"]
COMPRESS_LEVEL = 6
COMPRESS_MIN_SIZE = 1024
COMPRESS_MIMETYPES = ["application/json", "text/html", "text/css", "application/javascript"]
```

With `COMPRESS_REGISTER = False`, routes stay uncompressed by default. Only high-volume JSON endpoints explicitly opt in via `@compress.compressed()`:

- `/api/v2/packager_dashboard`
- `/api/v1/packager_dashboard/all_fedora_packages`
- `/api/v1/packager_dashboard/all_fedora_packagers`

Authentication routes, OIDC callbacks, and streaming proxy handlers remain untouched. Alongside the Flask configuration, I added `gzip_vary on` and level-6 JSON compression in Nginx for responses above 1 KB, while preserving `no-store` cache headers on dashboard payloads.

## trimming upstream queries too

Compression shrinks bytes on the wire, but the worker still has to fetch data cleanly from upstream services. In `oraculum/utils/bugzilla.py`, `get_trackers()` used to pull entire bug objects from Red Hat Bugzilla just to collect tracker bug IDs for `FTBFS`, `Blocker`, and `FreezeException` aliases:

```python
tracker_ids.extend(bug.id for bug in BUGZILLA.getbugs(trackers_to_fetch, include_fields=["id"]))
```

An earlier comment in the file noted that field filtering was blocked by a `python-bugzilla` issue. Once our environment ran `python-bugzilla >= 3.3.0`, passing `include_fields=["id"]` dropped the unneeded bug fields from every tracker refresh.

## outcome and verification

Compressing repetitive JSON package dictionaries at Gzip level 6 cut 10 to 15 MB dashboard responses by up to 90% over the wire. To prevent regressions when routes or config flags change later, I added `tests/test_compression.py` verifying seven cases: opted-in endpoints compress JSON above 1 KB, small payloads under `COMPRESS_MIN_SIZE` stay raw, `Vary: Accept-Encoding` is set, and non-opted-in endpoints remain uncompressed.

The bigger lesson was separating transport optimization from blanket middleware. Setting `COMPRESS_REGISTER = False` kept the security boundary explicit at the route decorator rather than hidden inside a web server config.
