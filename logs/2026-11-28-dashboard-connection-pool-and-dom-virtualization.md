---
title: "Fixing Connection Pool Hangs and UI Freezes on 1,800-Package Dashboards"
date: "2026-11-28"
year: 2026
type: log
tags: ["frontend", "react", "performance", "fedora"]
---

Opening a large Fedora maintainer account in Packager Dashboard used to fail in two ways: cold caches froze the browser tab while polling for data, and warm caches froze the UI while rendering 1,800+ package cards at once. Both bugs came from naive defaults scaling poorly past a few dozen packages.

## cold-cache polling and socket exhaustion

When Oraculum does not have fresh data for every package in a query, it dispatches background Celery tasks and returns `HTTP 202 Accepted`. The frontend then polls until the backend returns `HTTP 200 OK`.

Previously, `DashboardNG` ran a fixed 3-second `setInterval`:

```d2
direction: right
Browser: Browser (6-socket limit)
Interval: 3s setInterval
Server: Oraculum Staging API

Interval -> Browser: Fires request every 3s
Browser -> Server: Overlapping GET /api/v2/dashboard
Server -> Browser: Takes >3s on cold cache (202)
Browser -> Browser: All 6 HTTP/1.1 sockets saturate and tab hangs
```

On staging or cold caches where a request took longer than 3 seconds, `setInterval` kept stacking new requests before previous ones finished. Browsers cap concurrent HTTP/1.1 connections per host at 6 sockets, so the pool saturated and froze navigation and retries. On top of that, `dashboard_query` was not consistently synced when changing routes, causing Redux to drop valid incoming responses.

I replaced the interval with sequential `setTimeout` polling driven by `AbortController`:

- Every new query or route change cancels any active `AbortController` and clears pending timers.
- The next poll only schedules after the previous request settles.
- Polling uses progressive backoff (`Math.min(3000 + pollAttempts * 1500, 12000)`), scaling from 3 seconds up to 12 seconds, and stops at 30 attempts with an explicit timeout alert and retry button.

```javascript
if (data.status === 202) {
  this.pollAttempts += 1
  if (this.pollAttempts >= 30) {
    this.setState({ pollTimedOut: true })
    return
  }

  const delay = Math.min(3000 + this.pollAttempts * 1500, 12000)
  this.coldPollTimeout = setTimeout(() => {
    this.fetchDashboard(query)
  }, delay)
}
```

## render cascades and dom virtualization

Once the 200 response arrived, rendering 1,800+ package cards introduced severe lag on every click, pin toggle, or hover:

- `Widget.shouldComponentUpdate` compared JSX icon elements using `R.equals`. Because React creates fresh Fiber object references on every render, `R.equals(ownershipIcon, nextProps.ownershipIcon)` always returned `false`, forcing every card in the dashboard to re-render when a single card changed.
- `mapStateToProps` subscribed every card to the entire `state.pinned` object rather than its own package key (`state.pinned?.[ownProps.title]`).
- `initTooltips()` ran `document.querySelectorAll('[data-bs-toggle="tooltip"]')` inside `componentDidMount` and `componentDidUpdate` on every widget, creating `O(N^2)` DOM scans.

I fixed the prop comparison by comparing `icon.props.className` and `icon.props.title` directly, narrowed the Redux selector per card, and replaced per-widget tooltip queries with a single delegated Bootstrap tooltip instance attached to `document.body`.

For the remaining DOM weight on massive accounts, off-the-shelf fixed-height virtual list libraries did not fit because cards live in two independent masonry columns and change height dynamically when collapsible bug, PR, or update lists expand. I built `VirtualCard` using two shared observer singletons:

- One shared `IntersectionObserver` with an `800px` top and bottom `rootMargin` to mount cards before they enter the viewport.
- One shared `ResizeObserver` to cache each mounted card's measured height in `heightRef.current` so unmounted off-screen cards keep an exact placeholder height without scrollbar jumps.

During testing, pinning or filtering caused one subtle edge case: a card could jump from the bottom of the page to the top before `IntersectionObserver` reported it visible. Adding an `isInitialVisible` prop sync in `VirtualCard` keeps newly promoted top cards mounted immediately while allowing them to unmount normally once the user scrolls past them.

## outcome

Large maintainer accounts now stay responsive while hydrating cold caches and scrolling through 1,800+ package cards, and the dashboard renders without re-rendering unrelated cards or thrashing Bootstrap tooltips.
