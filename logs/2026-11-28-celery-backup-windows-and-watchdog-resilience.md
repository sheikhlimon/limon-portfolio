---
title: "Stopping Midnight Database Lock Timeouts and False Watchdog Alerts"
date: "2026-11-28"
year: 2026
type: log
tags: ["backend", "python", "celery", "postgresql", "fedora"]
---

Every night around midnight UTC, Oraculum started throwing `sync_failed` watchdog alert emails and database connection timeouts. Nothing in the Python application code changed at midnight, and the jobs passed normally for the other 22 hours of the day.

## tracing the failure across infra and celery

Correlating pod logs with Fedora Infrastructure's maintenance schedule exposed the collision. Infrastructure runs automated daily PostgreSQL backups starting at `00:00 UTC` with a randomized delay of up to two hours.

During that window, Oraculum's Celery Beat scheduler continued queueing periodic package bug, PR, and static cache sync tasks. Heavy concurrent writes and cache refreshes hit PostgreSQL while backup locks and I/O pressure were active, causing lock contention, query timeouts, and failed Celery tasks. Watchdog then saw the missed cache timestamps and fired alert emails.

At the same time, two secondary bugs amplified the noise:

- When a Celery refresh failed mid-transaction, the SQLAlchemy session was left in an aborted state (`PendingRollbackError`), breaking subsequent reads on that worker.
- Watchdog checked obsolete non-RPM packages and lazy on-demand static caches as if they were stale scheduled datasets, firing false alerts even outside the backup window.

## quiet window guards and worker hardening

To eliminate the midnight contention cleanly, I added a `BACKUP_QUIET_HOURS_UTC` setting (defaulting to `(0, 2)`) and a helper `is_in_backup_window()` in `oraculum/utils/celery_utils.py`. Scheduled sync tasks (`celery_sync_package_bugs`, `celery_sync_package_prs`, `celery_sync_static_package_caches`, and `plan_celery_refresh`) skip queueing while UTC time sits inside the configured quiet hours:

```python
if start_hour < end_hour:
    return start_hour <= hour < end_hour
else:  # wraps over midnight, e.g. (23, 2)
    return hour >= start_hour or hour < end_hour
```

User-triggered refreshes can still pass `force=True` when needed, while background cron sweeps pause until backups complete.

I also hardened the surrounding failure paths:

- Added explicit database session rollbacks and cleanup in Celery and dashboard controllers (`b05c5b6`) so one failed task never leaves a poisoned SQLAlchemy session behind.
- Added a `threading.Lock()` and reset `self._bz = None` on failure in `LazyBugzilla` (`6457021`) so failed Bugzilla auth or network timeouts recover cleanly on the next call.
- Updated `watchdog_utils.py` (`f4b3193`, `79db480`) to prune orphaned non-RPM and whitespace-padded cache entries atomically from PostgreSQL and Redis, and downgraded routine cache staleness to pod log warnings rather than alert emails.

## outcome

Correlating infrastructure backup schedules with application cron timing stopped the nightly database lock timeouts and false watchdog emails completely, backed by unit tests in `tests/test_celery_backup_window.py` and `tests/test_watchdog.py`.
