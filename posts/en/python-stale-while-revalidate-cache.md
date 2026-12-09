---
title: "Stale-While-Revalidate in Python: Serve Cached Data While It Refreshes"
category: "Programming"
date: "2026-12-09"
excerpt: "Serve a public catalog from cache while refreshing it in the background, with a strict upper limit on age."
published: true
sourceSlug: "cache-stale-while-revalidate-python"
tags: ["Python", "Asyncio", "Backend", "Tutorial"]
---

Imagine a shop loads its public catalog from a service that takes two seconds to respond. Making requests wait whenever the cache expires is unnecessary if the shop can show a slightly old copy. The team has agreed to use a copy less than 90 seconds old, but nothing older. That is the idea behind *stale-while-revalidate*: return the last acceptable snapshot while requesting a new one in the background.

## Three decisions based on age

| Snapshot age | Response | Background work |
| --- | --- | --- |
| Under 30 s | Return the fresh snapshot | None |
| 30 s to under 90 s | Return the previous snapshot without waiting | Start a refresh if none is running |
| 90 s or more, or no snapshot | Wait for the refresh result | Join a refresh already in progress |

The 90 seconds start when the last successful response was stored, not when the first refresh failed or when the first 30 seconds elapsed. If a 45-second-old snapshot is already refreshing and another request arrives, that request gets the old copy immediately. At age 90 seconds, requests wait for the same refresh. They do not get an over-age snapshot even if the upstream service fails.

## A single-process implementation

Save the first block as `swr.py`. Pass an async loader to `CatalogCache`; it returns a snapshot, which is a string in this example. Share one instance across requests in the same process. There is no `await` between checking and storing the task, so two coroutines on one event loop do not create two tasks in that section. This does not coordinate multiple processes or servers.

`asyncio.timeout(2)` limits the upstream wait when the loader cooperates with cancellation. `asyncio.shield` prevents cancellation of a waiting request from cancelling the shared refresh. Refresh failures are logged and do not renew the previous snapshot. At the hard age limit, the failure reaches the caller; map it to an appropriate unavailable response at the HTTP layer. At application shutdown, call `await cache.aclose()` to cancel and await any pending refresh.

```python
import asyncio
import logging
from contextlib import suppress
from time import monotonic

log = logging.getLogger(__name__)


class CatalogCache:
    """One public snapshot, owned by one asyncio event loop."""

    def __init__(self, load, *, clock=monotonic):
        self._load = load
        self._clock = clock
        self._snapshot = None
        self._refresh = None
        self._closed = False

    async def get(self):
        if self._closed:
            raise RuntimeError("Cache is closed")
        snapshot = self._snapshot
        age = self._clock() - snapshot[1] if snapshot else float("inf")
        if age < 30:
            return snapshot[0]
        # No await between checking and storing the task.
        if self._refresh is None or self._refresh.done():
            self._refresh = asyncio.create_task(self._reload())
            self._refresh.add_done_callback(self._report_failure)
        if age < 90:
            return snapshot[0]
        return await asyncio.shield(self._refresh)

    async def _reload(self):
        async with asyncio.timeout(2):
            value = await self._load()
        self._snapshot = (value, self._clock())
        return value

    @staticmethod
    def _report_failure(task):
        if not task.cancelled() and (error := task.exception()) is not None:
            log.warning("Catalog refresh failed: %s", type(error).__name__)

    async def aclose(self):
        self._closed = True
        if self._refresh is not None and not self._refresh.done():
            self._refresh.cancel()
            with suppress(asyncio.CancelledError):
                await self._refresh
```

## Test the transitions without waiting 90 seconds

Save the tests as `test_swr.py` and run `python -m unittest -v`. An injected clock advances the snapshot's age without wall-clock delays, and two events control the loader. The tests cover fresh reads, stale reads while a refresh is pending, the hard limit, refresh failure, and caller cancellation.

```python
import asyncio
import unittest

from swr import CatalogCache


class CacheTests(unittest.IsolatedAsyncioTestCase):
    def setUp(self):
        self.now = 0
        self.calls = 0
        self.started = asyncio.Event()
        self.release = asyncio.Event()
        self.fail = False
        self.cache = CatalogCache(self.load, clock=lambda: self.now)
        self.addAsyncCleanup(self.cache.aclose)

    async def load(self):
        self.calls += 1
        if self.calls == 1:
            return "catalog-v1"
        self.started.set()
        await self.release.wait()
        if self.fail:
            raise OSError("upstream unavailable")
        return "catalog-v2"

    async def test_fresh_hit_does_not_reload(self):
        self.assertEqual(await self.cache.get(), "catalog-v1")
        self.now = 29
        self.assertEqual(await self.cache.get(), "catalog-v1")
        self.assertEqual(self.calls, 1)

    async def test_stale_hits_return_before_refresh_and_share_it(self):
        await self.cache.get()
        self.now = 30
        self.assertEqual(await self.cache.get(), "catalog-v1")
        await self.started.wait()
        self.assertEqual(await asyncio.gather(self.cache.get(), self.cache.get()),
                         ["catalog-v1", "catalog-v1"])
        self.assertEqual(self.calls, 2)
        self.assertFalse(self.release.is_set())

    async def test_max_age_joins_existing_refresh_and_never_serves_stale(self):
        await self.cache.get()
        self.now = 30
        await self.cache.get()
        await self.started.wait()
        self.now = 90
        waiter = asyncio.create_task(self.cache.get())
        await asyncio.sleep(0)  # Yield one turn, not a wall-clock delay.
        self.assertFalse(waiter.done())
        self.release.set()
        self.assertEqual(await waiter, "catalog-v2")
        self.assertEqual(await self.cache.get(), "catalog-v2")
        self.assertEqual(self.calls, 2)

    async def test_failure_does_not_renew_the_snapshot(self):
        await self.cache.get()
        self.now = 80
        self.fail = True
        with self.assertLogs("swr", level="WARNING"):
            self.assertEqual(await self.cache.get(), "catalog-v1")
            await self.started.wait()
            completed = asyncio.Event()
            self.cache._refresh.add_done_callback(lambda _: completed.set())
            self.release.set()
            await completed.wait()
        self.now = 90
        with self.assertLogs("swr", level="WARNING"):
            with self.assertRaises(OSError):
                await self.cache.get()

    async def test_cancelled_caller_does_not_cancel_shared_refresh(self):
        await self.cache.get()
        self.now = 90
        cancelled = asyncio.create_task(self.cache.get())
        await self.started.wait()
        cancelled.cancel()
        with self.assertRaises(asyncio.CancelledError):
            await cancelled
        self.release.set()
        self.assertEqual(await self.cache.get(), "catalog-v2")
        self.assertEqual(self.calls, 2)
```

## Choose data that can tolerate being stale

Use this for public read-only data, such as an informational catalog or directory. Do not reuse one snapshot across users if it holds private data, and do not use stale reads to check access, balances, or stock availability at checkout. A fast upstream failure can still cause repeated refresh attempts across successive requests: add a separate cooldown or backoff and measure refresh failures and snapshot age. Do not let that cooldown extend the hard age limit.

The [monotonic TTL cache](/en/python-ttl-cache-monotonic) handles expiration; [single-flight](/en/python-asyncio-singleflight-cache-stampede) keeps concurrent requests from repeating the same load. The separate question here is when a request can skip waiting for that load. Reference: [tasks, cancellation, and timeouts in Python 3.11](https://docs.python.org/3.11/library/asyncio-task.html).
