---
title: "How to Limit Concurrency in Python with asyncio.Semaphore"
category: "Programming"
date: "2026-12-04"
excerpt: "Build an asynchronous Python processor with bounded concurrency, timeouts, ordered results and reproducible tests."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
sourceSlug: "limitar-concurrencia-python-asyncio-semaphore"
---

An API that responds in 200 milliseconds may seem fast until a process tries to call it thousands of times concurrently. Every operation consumes resources: connections, memory, server capacity and execution time. In this tutorial we will build an asynchronous processor that limits active operations, preserves result order and releases permits even when an operation exceeds its deadline.

This exercise complements the [Circuit Breaker pattern](/en/circuit-breaker-pattern-python-tutorial) and [HTTP retries](/en/http-retries-python-exponential-backoff-jitter). Our goal is to understand concurrency control, not build a complete HTTP client.

## 1. Concurrency is not parallelism

A coroutine is a function declared with async def. Calling it produces a coroutine object; execution requires someone to await or schedule it. When it reaches an await that suspends execution, the event loop can advance other tasks. This lets us use I/O waiting time without needing one thread per request. It does not mean Python instructions are executing simultaneously across multiple CPU cores.

A semaphore maintains a number of permits. With three permits, the first three tasks can enter the protected section. A fourth waits until another leaves. A permit represents available capacity, not ownership of a particular resource.

| Mechanism | What it controls |
| --- | --- |
| Semaphore | Active operations |
| Timeout | Operation duration |
| Rate limiter | Operations per interval |
| Circuit breaker | Admission based on dependency health |

A limit of three operations does not imply three requests per second. If each operation takes 100 milliseconds, the system could complete roughly thirty per second under ideal conditions; if each takes a second, roughly three. These are estimates, not measurements.

## 2. Prepare the environment

You need Python 3.11 or later because we use TaskGroup and asyncio.timeout, introduced in that version. No external dependencies or internet connection are required. Create a directory and two files, worker.py and test_worker.py. Check your version with python --version; on some systems the command is python3.

## 3. Complete implementation

Save this code in worker.py. The simulated operation doubles a number after an asynchronous wait. In a real project you could replace it with a database query or an HTTP call using an asynchronous client.


```python
import asyncio

async def fetch(item):
    await asyncio.sleep(0.01)
    return item * 2

async def process(items, operation, limit=3, timeout=1):
    if type(limit) is not int or limit < 1:
        raise ValueError("limit must be a positive integer")
    gate = asyncio.Semaphore(limit)

    async def run(item):
        async with gate:
            try:
                async with asyncio.timeout(timeout):
                    return await operation(item)
            except TimeoutError:
                return None

    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(run(item)) for item in items]
    return [task.result() for task in tasks]

async def main():
    print(await process(range(6), fetch))

if __name__ == "__main__":
    asyncio.run(main())

```


The process function receives a collection of items, an asynchronous function and a limit. It validates that the limit is a positive integer: a semaphore with zero permits could leave every task waiting indefinitely. Each invocation creates its own semaphore; two concurrent invocations do not share capacity.

The inner run function acquires a permit using async with. If no permits are available, it waits without blocking the event loop. On leaving the block, even through an exception, the context manager releases the permit. This property is essential: losing a permit after an error permanently reduces available capacity.

The timeout starts after acquiring the permit. It therefore measures service time, not total time spent waiting in the queue. When the deadline expires, asyncio.timeout cancels the operation's wait and transforms that cancellation into TimeoutError outside its block. We return None to represent a timeout in this exercise. In a real application, use a structured result if None is also a valid response.

TaskGroup schedules tasks and waits for completion when leaving its context. If a task raises an unexpected exception, the group cancels the others and propagates errors through ExceptionGroup. We do not hide programming errors. Tasks are stored in input order and their results are read in that order, even if they finish in a different sequence.

## 4. Run and understand the result

Run python worker.py. The expected result is [0, 2, 4, 6, 8, 10]. With six items and three permits, there are conceptually two groups of work, but there is no barrier requiring the entire first group to finish. As soon as one task releases a permit, another can begin.

Imagine the first three tasks take 100, 200 and 500 milliseconds. The fourth can start around 100 milliseconds, not 500. This difference explains why a semaphore often uses capacity more efficiently than manually dividing items into rigid batches.

## 5. Reproducible tests

Save test_worker.py:


```python
import asyncio
import unittest
from worker import process

class Tests(unittest.IsolatedAsyncioTestCase):
    async def test_limit_and_order(self):
        active = peak = 0
        async def operation(item):
            nonlocal active, peak
            active += 1
            peak = max(peak, active)
            try:
                await asyncio.sleep(0.01)
                return item * 2
            finally:
                active -= 1
        self.assertEqual(
            await process(range(8), operation, limit=2),
            list(range(0, 16, 2)))
        self.assertEqual(peak, 2)
        self.assertEqual(active, 0)

    async def test_timeout_releases_slot(self):
        async def operation(item):
            if item == 0:
                await asyncio.sleep(10)
            return item
        self.assertEqual(
            await process([0, 1], operation, limit=1, timeout=0.02),
            [None, 1])

    async def test_invalid_limit(self):
        with self.assertRaises(ValueError):
            await process([], lambda x: x, limit=0)

if __name__ == "__main__":
    unittest.main()

```


Run python -m unittest -v. We expect three successful tests. The first measures active operations and verifies that the observed maximum is two, as well as result order. The counter is decremented in finally to accurately reflect exit even when cancellation occurs. The second forces a task to exceed its deadline and verifies that the next can enter: if the permit were lost, the test would hang. The third checks limit validation. The waits are short and local, but an extremely overloaded machine can affect timing-based tests.

## 6. Production decisions

This example creates one task per item. The semaphore limits active operations but not the number of pending tasks. If you have millions of items, use an asyncio.Queue with bounded capacity and a fixed number of consumers. This introduces backpressure: the producer waits when the queue is full instead of accumulating unlimited work.

Share a semaphore per dependency when different routes must respect a common budget. With four processes and ten permits each, you could reach forty active operations. A local limit is not a distributed limit. Also consider connection pool size and provider restrictions.

Do not run requests.get or time.sleep inside a coroutine expecting asynchronous behavior. Both can block the event loop. Use asynchronous libraries or, for suitable blocking work, asyncio.to_thread; cancelling the wait for a thread does not guarantee that its underlying operation stops.

When combining retries and semaphores, avoid holding permits during long backoff periods if a permit represents an active connection. Decide whether the limit covers each attempt or the entire logical operation. Do not automatically retry writes that may duplicate side effects. A timeout does not prove that the remote server failed to execute a request.

Record queue latency, service latency, active operations, timeouts and errors. Do not log tokens or private information. Tune limits using measurements and load tests; increasing the limit can worsen latency when a dependency is saturated.

## 7. Exercises

Change the limit to one and then six. Observe that results remain ordered. Add an operation that raises ValueError and check that TaskGroup propagates the failure. Then add monotonic time measurements before and after acquiring a permit to distinguish waiting time from service time.

## Conclusion

A semaphore is a small tool for expressing an important constraint: do not start more work than the system can handle. Combine it with deadlines, backpressure and independent resilience policies. The goal is not to maximize the number of tasks created but to complete useful work predictably.

## Official references

- [Python: asyncio synchronization primitives](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Semaphore)
- [Python: tasks, TaskGroup and timeouts](https://docs.python.org/3/library/asyncio-task.html)
- [Python: asyncio queues](https://docs.python.org/3/library/asyncio-queue.html)
