---
title: "Async Queues in Python with asyncio.Queue and Backpressure"
category: "Programming"
date: "2026-12-05"
excerpt: "Practice backpressure in Python with a bounded queue, a fixed worker pool, and tests that show when the producer waits."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
sourceSlug: "colas-asincronas-python-asyncio-queue-backpressure"
---

If you read jobs from a file or a paginated API, you can discover them faster than your program can process them. Creating a task for every job lets the backlog grow with the input. With a bounded queue, the consumer sets the pace. When the queue fills, the producer waits before it can add another item. That wait creates *backpressure*.

The [asyncio.Semaphore tutorial](/en/limit-concurrency-python-asyncio-semaphore) limits the operations running at once. Here we will also control how many jobs wait and how many tasks the program creates.

## Set up a queue with room for three jobs

Use Python 3.11 or later. Save the code as `queue_demo.py` and run `python queue_demo.py`. The program takes eight numbers from a range and uses `asyncio.sleep` to simulate I/O. It runs without dependencies or external services.

```python
import asyncio
from collections.abc import Awaitable, Callable, Iterable
from typing import TypeVar

Item = TypeVar("Item")


async def run_queue(
    items: Iterable[Item],
    handle: Callable[[Item], Awaitable[None]],
    *,
    workers: int = 2,
    capacity: int = 3,
) -> None:
    if workers < 1 or capacity < 1:
        raise ValueError("workers and capacity must both be positive")

    stop = object()
    queue = asyncio.Queue(maxsize=capacity)

    async def consume() -> None:
        while True:
            item = await queue.get()
            try:
                if item is stop:
                    return
                await handle(item)
            finally:
                queue.task_done()

    async with asyncio.TaskGroup() as group:
        for _ in range(workers):
            group.create_task(consume())

        for item in items:
            if queue.full():
                print(f"Queue full; waiting to enqueue {item}")
            await queue.put(item)

        for _ in range(workers):
            await queue.put(stop)

        await queue.join()


async def main() -> None:
    async def handle(item: int) -> None:
        await asyncio.sleep(0.05)
        print(f"Processed {item}")

    await run_queue(range(8), handle)


if __name__ == "__main__":
    asyncio.run(main())
```

With two workers and capacity for three items, two jobs can be in progress and three can wait in the queue. The producer can hold one more job while `put()` waits for a slot. The queue bounds the number of items. If every job contains a large file, consider queuing paths and opening the files inside each worker. For an asynchronous source, use `async for` and keep `await queue.put(item)` inside that loop.

A worker pairs each `get()` with `task_done()` in a `finally` block. After the last job, the producer adds one stop marker per worker. The queue is FIFO, so workers take earlier jobs before taking the markers. `join()` waits for every enqueued item to be accounted for, including the markers. The order in which workers take jobs can differ from the order in which they finish.

If a handler fails, `TaskGroup` cancels the other workers and interrupts the producer. The caller receives the error in an `ExceptionGroup`. Jobs still queued are left unprocessed. If jobs need to survive restarts, store their state outside the process.

## Test that the producer waits

Save the following as `test_queue_demo.py` and run `python -m unittest -v`.

```python
import asyncio
import contextlib
import io
import unittest

from queue_demo import run_queue


class QueueTests(unittest.IsolatedAsyncioTestCase):
    async def test_full_queue_blocks_until_workers_resume(self):
        started = asyncio.Event()
        release = asyncio.Event()
        fourth_item_pulled = asyncio.Event()
        active = peak = 0
        pulled = []
        processed = []

        def source():
            for item in range(7):
                pulled.append(item)
                if item == 3:
                    fourth_item_pulled.set()
                yield item

        async def handle(item):
            nonlocal active, peak
            active += 1
            peak = max(peak, active)
            if active == 2:
                started.set()
            try:
                await release.wait()
                processed.append(item)
            finally:
                active -= 1

        with contextlib.redirect_stdout(io.StringIO()) as output:
            async with asyncio.timeout(2):
                async with asyncio.TaskGroup() as group:
                    group.create_task(run_queue(source(), handle, workers=2, capacity=1))
                    await started.wait()
                    await fourth_item_pulled.wait()
                    self.assertEqual(pulled, [0, 1, 2, 3])
                    self.assertEqual(processed, [])
                    release.set()

        self.assertIn("Queue full", output.getvalue())
        self.assertCountEqual(processed, range(7))
        self.assertEqual(peak, 2)
        self.assertEqual(active, 0)

    async def test_worker_failure_cancels_its_peer(self):
        peer_started = asyncio.Event()
        peer_closed = asyncio.Event()

        async def handle(item):
            if item == 0:
                try:
                    peer_started.set()
                    await asyncio.Event().wait()
                finally:
                    peer_closed.set()
            else:
                await peer_started.wait()
                raise RuntimeError("handler failed")

        with self.assertRaises(ExceptionGroup) as caught:
            await asyncio.wait_for(run_queue(range(2), handle), timeout=2)

        self.assertTrue(peer_closed.is_set())
        self.assertEqual([str(exc) for exc in caught.exception.exceptions], ["handler failed"])

    async def test_empty_and_invalid_configuration(self):
        async def handle(item):
            self.fail("empty input must not invoke the handler")

        await asyncio.wait_for(run_queue([], handle), timeout=2)
        for options in ({"workers": 0}, {"capacity": 0}):
            with self.subTest(options=options), self.assertRaises(ValueError):
                await run_queue([], handle, **options)
```

In the first test, two workers wait for a signal. A third job fills the single queue slot, and the producer holds a fourth job while it waits. The remaining items stay in the source until the workers are released. The events let the test check this sequence independently of job duration. The second test checks that a worker failure runs its peer's cleanup code. The third covers empty input and rejects settings with no workers or no positive limit.

## What happens when the queue runs out of room?

Picture one worker and a queue with one slot. The producer adds A. When the worker takes A, the slot opens even though A is still in progress. The producer adds B and suspends when it tries to add C. Once the worker finishes A and takes B, C can finally enter. The key distinction: **get() frees a slot; task_done() updates the counter join() waits on**.

The demo can print `Queue full; waiting to enqueue 3` before `Processed 0`. That is not an error: the producer filled the queue and yielded control. By the end, all eight jobs should have been processed. Do not rely on the exact line order to establish correctness; real handlers can take different amounts of time for different jobs.

## Which limit should you use?

| What you want to control | A starting point |
| --- | --- |
| Active operations around a shared resource | A semaphore. |
| Active operations and pending jobs | A fixed worker pool and a bounded queue. |
| Requests per second | A rate limiter; concurrency does not set a per-second rate. |
| Jobs that must survive a restart | External persistence; this queue lives in memory. |

A larger buffer absorbs short bursts, but it does not make consumers faster. If producers spend more and more time waiting in `put()`, measure handler duration and time spent in the queue before raising capacity. When a service has a deadline, decide whether a timeout should reject the job, retry it, or persist it elsewhere. Each choice changes what the service can promise callers.

Common mistakes: `maxsize=0` makes the queue unbounded; a missing `task_done()` leaves `join()` waiting; and loading every item into a list beforehand loses the benefit of reading on demand. If a handler blocks the event loop, adding more workers will not fix that blockage.

Set two limits first: how much work you can run and how much you can hold. Then tune them with queue wait and processing times, not with the total size of the input.

See the Python documentation for [asyncio.Queue](https://docs.python.org/3.11/library/asyncio-queue.html) and [TaskGroup](https://docs.python.org/3.11/library/asyncio-task.html#task-groups).
