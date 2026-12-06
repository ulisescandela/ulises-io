---
title: "How to Share a Deadline Across asyncio Tasks in Python"
category: "Programming"
date: "2026-12-06"
excerpt: "Run two dependency calls concurrently, share one time budget, and cancel outstanding work with TaskGroup and asyncio.timeout_at."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
sourceSlug: "plazo-compartido-tareas-asyncio-python"
---

Your endpoint needs both the product price and the shipping charge to return a quote. The calls are independent, and you need both results. If either call fails, the other result is no longer useful. If the caller expects a response within 250 milliseconds, you also need to account for work that happened before the two calls started.

Python 3.11 lets you group the calls with `asyncio.TaskGroup` and give them one deadline with `asyncio.timeout_at`. The example uses simulated async calls and requires no third-party packages.

## Calculate the deadline once

The event loop uses a monotonic clock. Compute the deadline with `loop.time() + budget_in_seconds` at the start of the workflow. If another async operation runs before you build the quote, pass the same deadline to `build_quote`. The quote gets the time that remains. Use the loop clock directly. Wall-clock timestamps from `time.time()` use a different reference point.

Save this as `quote.py` and run `python quote.py`. It prints `Total: 34.40`.

```python
import asyncio
from collections.abc import Callable, Coroutine
from dataclasses import dataclass
from decimal import Decimal
from typing import Any


@dataclass(frozen=True)
class Quote:
    price: Decimal
    shipping: Decimal

    @property
    def total(self) -> Decimal:
        return self.price + self.shipping


async def build_quote(
    get_price: Callable[[], Coroutine[Any, Any, Decimal]],
    get_shipping: Callable[[], Coroutine[Any, Any, Decimal]],
    *,
    deadline: float,
) -> Quote:
    async with asyncio.timeout_at(deadline):
        async with asyncio.TaskGroup() as group:
            price = group.create_task(get_price())
            shipping = group.create_task(get_shipping())
    return Quote(price.result(), shipping.result())


async def main() -> None:
    async def get_price() -> Decimal:
        await asyncio.sleep(0.02)
        return Decimal("29.90")

    async def get_shipping() -> Decimal:
        await asyncio.sleep(0.04)
        return Decimal("4.50")

    deadline = asyncio.get_running_loop().time() + 0.25
    try:
        quote = await build_quote(get_price, get_shipping, deadline=deadline)
    except TimeoutError:
        print("Quote deadline expired")
    else:
        print(f"Total: {quote.total}")


if __name__ == "__main__":
    asyncio.run(main())
```

The tasks can make progress while the other is waiting for I/O. The task group waits for both before it exits, so you can read their results after the block. The timeout encloses the entire group and sets the point at which pending work should start cancelling.

## Walk through the budget

Suppose the endpoint has 250 ms and spends 80 ms on validation and reading the cart. The price and shipping calls share the remaining 170 ms. If they take 90 and 150 ms respectively, the group can finish after roughly 150 ms because the two waits overlap. If shipping takes 200 ms, it is still pending when the deadline arrives. Starting a fresh 250 ms timer after reading the cart would ignore time the request already spent.

If the shipping call has its own transport timeout and hits it first, that exception leaves the group as a dependency failure. A `TimeoutError` from the outer context means the operation collecting both results ran out of time. Record those cases separately so you can tell whether the bottleneck is one dependency or the entire flow.

Leave some time to serialize and return the response. For example, under a 250 ms budget you might leave 25 ms outside the dependency block and calculate that margin with the same clock. It is an operational buffer, not a guarantee: cancellation is cooperative and cannot roll back actions a remote server has already accepted. Do not send `loop.time()` to another process as a shared timestamp; the value only makes sense against the clock that produced it.

## Handle a deadline differently from a dependency failure

When the deadline expires, `asyncio.timeout_at` cancels the task running the block. The group cancels the children and waits for them to finish cleaning up. Outside the timeout context the application can catch `TimeoutError` and return a timeout response. When one call raises an error such as `ValueError`, the group cancels its sibling and propagates an `ExceptionGroup` containing the failures. The example lets those errors reach the caller. A real endpoint can translate them at the boundary where it maps failures to responses.

Use `async with` or `try/finally` to close resources owned by a coroutine. If you catch `asyncio.CancelledError` to add context, re-raise it after cleanup. The deadline controls when cancellation starts. The response may still arrive later if cleanup takes time or if a call blocks the event-loop thread. For example, a synchronous library called directly from a coroutine keeps the loop from processing the timeout while the call is busy.

## Exercise all three paths without a network

Save the tests as `test_quote.py` and run `python -m unittest -v`. The first test has each call wait for its peer to start, so both must run concurrently. The second waits for the sibling before raising and then checks that the sibling ran its cleanup. The third supplies an expired deadline and leaves both calls suspended to exercise the timeout path. An outer two-second limit bounds the wait for that final test.

```python
import asyncio
import unittest
from decimal import Decimal

from quote import build_quote


class QuoteTests(unittest.IsolatedAsyncioTestCase):
    async def test_reads_start_concurrently_and_return_total(self):
        price_started = asyncio.Event()
        shipping_started = asyncio.Event()

        async def get_price():
            price_started.set()
            await shipping_started.wait()
            return Decimal("29.90")

        async def get_shipping():
            shipping_started.set()
            await price_started.wait()
            return Decimal("4.50")

        deadline = asyncio.get_running_loop().time() + 2
        quote = await build_quote(get_price, get_shipping, deadline=deadline)
        self.assertEqual(quote.total, Decimal("34.40"))

    async def test_dependency_failure_cancels_sibling_and_waits_for_cleanup(self):
        shipping_started = asyncio.Event()
        shipping_closed = asyncio.Event()

        async def get_price():
            await shipping_started.wait()
            raise ValueError("price unavailable")

        async def get_shipping():
            try:
                shipping_started.set()
                await asyncio.Event().wait()
            finally:
                shipping_closed.set()

        deadline = asyncio.get_running_loop().time() + 2
        with self.assertRaises(ExceptionGroup) as caught:
            await build_quote(get_price, get_shipping, deadline=deadline)
        self.assertEqual(
            [str(error) for error in caught.exception.exceptions],
            ["price unavailable"],
        )
        self.assertTrue(shipping_closed.is_set())

    async def test_expired_budget_raises_timeout_error(self):
        async def never_returns():
            await asyncio.Event().wait()

        deadline = asyncio.get_running_loop().time() - 1
        async with asyncio.timeout(2):
            with self.assertRaises(TimeoutError):
                await build_quote(never_returns, never_returns, deadline=deadline)
```

Use this pattern for a quote with a small set of required calls. For an incoming stream of thousands of jobs, use the [bounded asyncio.Queue pattern](/en/python-asyncio-queue-backpressure). To limit simultaneous calls to a shared dependency, see the [asyncio.Semaphore tutorial](/en/limit-concurrency-python-asyncio-semaphore).

See Python’s [TaskGroup documentation](https://docs.python.org/3.11/library/asyncio-task.html#task-groups) and [timeout documentation](https://docs.python.org/3.11/library/asyncio-task.html#timeouts).
