---
title: "How to Prevent a Cache Stampede in Python with asyncio and Single-Flight"
category: "Programming"
date: "2026-12-08"
excerpt: "Share one in-flight load for the same key without letting a cancelled client interrupt everyone else."
published: true
sourceSlug: "evitar-estampida-cache-python-asyncio"
tags: ["Python", "Asyncio", "Backend", "Tutorial"]
---

If a hundred requests for the same book arrive just after a TTL cache entry expires, they can trigger a hundred calls to the origin. Every caller sees a miss before the first one can store the result. With *single-flight*, one task loads that key and the other callers await the same task.

The example needs Python 3.11, has no external dependencies, and assumes a single event loop. It shares concurrent work; it is not a new cache.

## One in-flight task per key

Imagine two requests for `book` and one for `magazine`. The first `book` request creates a task. The second sees it in the task dictionary and awaits it. The `magazine` request starts its own task because it uses another key. When tasks finish, their entries are removed.

| Time | Request | Work at the origin |
| --- | --- | --- |
| 0 ms | A asks for `book` | One load starts |
| 10 ms | B asks for `book` | No new load; B waits for A's |
| 20 ms | C asks for `magazine` | A separate load starts |
| 80 ms | `book` finishes | A and B receive the same result |

The timings are illustrative. Even if B stops waiting at 50 ms, A should still be able to receive the result.

## Complete implementation

Save the code as `singleflight.py`.

```python
import asyncio


class SingleFlight:
    """Share one in-progress async load per key on one event loop."""

    def __init__(self, load, timeout=2.0):
        self._load = load
        self._timeout = timeout
        self._pending = {}

    async def get(self, key):
        task = self._pending.get(key)
        if task is None or task.done():
            task = asyncio.create_task(self._run(key))
            self._pending[key] = task
            task.add_done_callback(lambda finished: self._finish(key, finished))
        return await asyncio.shield(task)

    async def _run(self, key):
        async with asyncio.timeout(self._timeout):
            return await self._load(key)

    def _finish(self, key, task):
        if self._pending.get(key) is task:
            del self._pending[key]
        if not task.cancelled():
            task.exception()  # Observe failures even if every waiter has left.


async def main():
    calls = 0
    started = asyncio.Event()
    release = asyncio.Event()

    async def load(key):
        nonlocal calls
        calls += 1
        started.set()
        await release.wait()
        return f"result:{key}"

    lookup = SingleFlight(load)
    first = asyncio.create_task(lookup.get("book"))
    await started.wait()
    second = asyncio.create_task(lookup.get("book"))
    await asyncio.sleep(0)  # Let the second caller attach before releasing the load.
    release.set()
    print(await asyncio.gather(first, second))
    print(f"loader calls: {calls}")


if __name__ == "__main__":
    asyncio.run(main())
```

Run `python singleflight.py` to see two identical responses and `loader calls: 1`. The demo uses two events to control the simulated load: one marks its start and the other allows it to finish.

`get` looks up and registers the task without an intervening `await`. On one event loop another caller cannot interleave during that stretch; this is not thread safety. `asyncio.shield` stops cancellation of a waiter from cancelling the shared task. The caller still receives its own cancellation. `asyncio.timeout` gives the shared load a separate deadline; if the origin takes too long, callers still waiting receive the timeout error.

The cleanup callback removes the entry only if it still points to the task that completed. A delayed callback cannot remove a newer load for that key. It also retrieves the task's exception if all waiters have left, without preventing remaining callers from receiving it.

## Tests

Save the tests as `test_singleflight.py` and run `python -m unittest -v`.

```python
import asyncio
import unittest

from singleflight import SingleFlight


class SingleFlightTests(unittest.IsolatedAsyncioTestCase):
    async def test_same_key_shares_work_but_result_is_not_cached(self):
        started, release = asyncio.Event(), asyncio.Event()
        loads = []

        async def load(key):
            loads.append(key)
            started.set()
            await release.wait()
            return key.upper()

        flight = SingleFlight(load)
        a = asyncio.create_task(flight.get("book"))
        await started.wait()
        b = asyncio.create_task(flight.get("book"))
        await asyncio.sleep(0)
        release.set()
        self.assertEqual(await asyncio.gather(a, b), ["BOOK", "BOOK"])
        self.assertEqual(loads, ["book"])
        self.assertEqual(await flight.get("book"), "BOOK")
        self.assertEqual(loads, ["book", "book"])

    async def test_cancelled_waiter_does_not_cancel_shared_load(self):
        started, release = asyncio.Event(), asyncio.Event()
        loads = []

        async def load(key):
            loads.append(key)
            started.set()
            await release.wait()
            return key.upper()

        flight = SingleFlight(load)
        a = asyncio.create_task(flight.get("book"))
        await started.wait()
        b = asyncio.create_task(flight.get("book"))
        await asyncio.sleep(0)
        a.cancel()
        with self.assertRaises(asyncio.CancelledError):
            await a
        release.set()
        self.assertEqual(await b, "BOOK")
        self.assertEqual(loads, ["book"])

    async def test_failed_load_is_not_reused(self):
        calls = 0

        async def load(key):
            nonlocal calls
            calls += 1
            if calls == 1:
                raise OSError("upstream unavailable")
            return key

        flight = SingleFlight(load)
        with self.assertRaisesRegex(OSError, "upstream unavailable"):
            await flight.get("book")
        self.assertEqual(await flight.get("book"), "book")
        self.assertEqual(calls, 2)

    async def test_different_keys_do_not_share_work(self):
        started, release = asyncio.Event(), asyncio.Event()

        async def load(key):
            if key == "slow":
                started.set()
                await release.wait()
            return key

        flight = SingleFlight(load)
        slow = asyncio.create_task(flight.get("slow"))
        await started.wait()
        self.assertEqual(await flight.get("fast"), "fast")
        release.set()
        self.assertEqual(await slow, "slow")

    async def test_shared_load_has_its_own_deadline(self):
        never = asyncio.Event()

        async def load(key):
            await never.wait()

        flight = SingleFlight(load, timeout=0)
        with self.assertRaises(TimeoutError):
            await flight.get("book")
```

Events control when the load starts and can finish. `sleep(0)` gives the other waiter a turn; it does not rely on an arbitrary millisecond delay. The tests check shared work, waiter cancellation, retry after failure, distinct keys, and a separate loader deadline.

## Combine it with a TTL cache

1. Look up the value in the [bounded TTL cache](/en/python-ttl-cache-monotonic). Return a fresh value immediately if present.
2. On a miss, call `singleflight.get(key)`.
3. Inside the shared loader, check the cache again, fetch from the origin if still missing, and put the value in the cache before returning. If the load fails, do not store a pretend success.

TTL decides how long a result stays fresh. Single-flight decides how many simultaneous loads run for one key. A [concurrency semaphore](/en/limit-concurrency-python-asyncio-semaphore) caps loads across different keys rather than merging them. In production, bound pending work across many distinct keys as well. Share only results with the same effective parameters and access scope, and do not assume that this in-memory dictionary coordinates multiple processes or replicas.

Reference: [Python 3.11 tasks, cancellation, and timeouts](https://docs.python.org/3.11/library/asyncio-task.html#shielding-from-cancellation).
