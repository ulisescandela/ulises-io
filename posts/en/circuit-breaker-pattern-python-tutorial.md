---
title: "Circuit Breaker Pattern in Python from Scratch: Prevent Cascading Failures"
category: "Programming"
date: "2026-12-03"
excerpt: "Implement a circuit breaker in Python with CLOSED, OPEN and HALF_OPEN states, cooldowns, a simulated clock and automated tests."
published: true
tags: ["Python", "Backend", "Architecture", "Tutorial"]
sourceSlug: "circuit-breaker-python-tutorial"
---

Your application calls an external catalog service to obtain prices. One day that service starts timing out after three seconds. If a hundred requests arrive concurrently, you could have a hundred operations waiting on the same unhealthy dependency. Even though your API has no bug of its own, it may exhaust resources and affect features that don't need the catalog.

In the [Python HTTP retries tutorial](/en/http-retries-python-exponential-backoff-jitter), we explored recovery from transient failures. Today we'll solve the complementary problem: knowing when to stop trying. We'll construct a **circuit breaker** as a state machine, using only the standard library, and verify its behavior with a simulated clock rather than waiting for real seconds to pass.

This project isn't meant to replace a distributed resilience library. It is a synchronous, sequential implementation designed to teach the pattern and provide reproducible tests before applying it to a real architecture.

## 1. A circuit breaker is not a retry

A retry repeats an operation that might succeed on its next attempt. A circuit breaker remembers how a dependency has been behaving and can prevent new calls while there is evidence that it remains unhealthy. Unlike a counter inside a retry loop, its state survives across separate requests.

| Mechanism | Problem addressed | Example |
| --- | --- | --- |
| Timeout | An operation takes too long | Interrupt a slow query |
| Retry | Potentially transient failure | Repeat a GET following a 503 |
| Circuit breaker | Repeated dependency failures | Temporarily stop calling a catalog |
| Concurrency limit | Too many simultaneous operations | Allow only ten active requests |

These mechanisms can work together, but each needs an independent policy. A circuit breaker neither cancels an already running request nor establishes its timeout. It doesn't inherently restrict concurrent operations, either. Its responsibility is to decide whether another operation should be allowed to start.

Consider a payment service and a catalog service. If they share one breaker, three catalog failures might block healthy payments. It is generally useful to maintain separate state per dependency or operation whose health is sufficiently independent.

## 2. The three states

We'll use a threshold of three connectivity errors and a ten-second recovery window. These numbers are educational examples, not universal defaults.

```text
                  failure threshold
  CLOSED --------------------------> OPEN
     ^                                 |
     |                                 | cooldown expires
     |                                 v
     +--------- success ----------- HALF_OPEN
                                       |
                                       +-- failure --> OPEN
```

- CLOSED: allow operations. A connectivity error increments the counter; success resets it.
- OPEN: block an operation immediately until the cooldown expires.
- HALF_OPEN: after cooling down, allow a probe request. Success returns the circuit to CLOSED. Failure moves it back to OPEN with a new deadline.

The names can seem reversed. The analogy comes from an electrical circuit: when closed, current flows; when open, it stops. We decide whether requests flow. In this example, HALF_OPEN is established lazily when the next request arrives; it doesn't require an independent timer or background thread.

## 3. Prerequisites and project structure

Install Python 3.10 or later, verify it works and create a directory:

```bash
python --version
mkdir circuit-breaker
cd circuit-breaker
```

Replace python with python3 if that is the executable on your system. You don't need an external API, network server, API keys, pip or a cloud account.

```text
circuit-breaker/
  breaker.py
  demo.py
  test_breaker.py
```

Each file has a distinct responsibility. The first implements the policy, the second simulates an unreliable catalog using a controllable clock, and the third verifies transitions. This separation makes the class reusable without depending on the simulation.

## 4. Implement the state machine

Create breaker.py:


```python
from enum import Enum
from math import isfinite
from time import monotonic

class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitOpen(Exception):
    """The dependency was not called."""

class CircuitBreaker:
    """Sequential, synchronous example; not thread-safe."""
    def __init__(self, threshold=3, cooldown=10, clock=monotonic):
        if (type(threshold) is not int or threshold < 1
                or not isfinite(cooldown) or cooldown <= 0):
            raise ValueError("Invalid circuit configuration")
        self.threshold = threshold
        self.cooldown = cooldown
        self.clock = clock
        self.state = State.CLOSED
        self.failures = 0
        self.open_until = 0.0

    def _open(self):
        self.state = State.OPEN
        self.open_until = self.clock() + self.cooldown

    def call(self, operation, *args, **kwargs):
        if self.state is State.OPEN:
            if self.clock() < self.open_until:
                raise CircuitOpen("Dependency temporarily unavailable")
            self.state = State.HALF_OPEN

        probe = self.state is State.HALF_OPEN
        try:
            result = operation(*args, **kwargs)
        except (TimeoutError, ConnectionError):
            self.failures += 1
            if probe or self.failures >= self.threshold:
                self._open()
            raise
        except Exception:
            # A probe that did not complete cannot establish health.
            if probe:
                self._open()
            raise
        else:
            self.failures = 0
            self.state = State.CLOSED
            return result
```


The State enumeration keeps string-based state values from being scattered throughout the program. CircuitOpen describes a different condition from TimeoutError: if you receive the former exception, the dependency was never called. This distinction matters for metrics and decisions about serving fallback responses.

The constructor establishes a positive failure threshold and a finite cooldown greater than zero. The clock function returns monotonic time. We care about elapsed time since opening the circuit, not calendar dates or time zones. A wall clock might be adjusted while the service is blocked; a monotonic clock is better suited to measuring elapsed intervals.

The first condition in call checks whether the circuit is open. If the deadline hasn't passed, it raises CircuitOpen without executing operation. Once the deadline passes, it moves to HALF_OPEN and allows a probe. Because this model is sequential, there are no simultaneous requests accessing the same state during the probe.

The operation object is a callable. args and kwargs forward arguments to any compatible function without coupling the breaker to a particular HTTP implementation. A successful result is returned unchanged.

We count TimeoutError and ConnectionError, the transport errors selected in this model. A validation exception must not increment the counter of a closed circuit: an invalid SKU does not prove the dependency is unhealthy. If a HALF_OPEN operation raises an unclassified exception, our conservative policy treats the probe as inconclusive and reopens the circuit; both cases propagate the original exception. A valid response resets the failure count.

This counter doesn't measure an error rate over a time window. It remembers classified failures since the last success, so a low-traffic dependency could accumulate failures over a long period. In variable workloads, a rolling window with a minimum sample count and failure-rate threshold may be preferable.

## 5. Simulate a recovering dependency

Create demo.py:


```python
from breaker import CircuitBreaker, CircuitOpen

class FakeClock:
    def __init__(self):
        self.now = 0.0

    def __call__(self):
        return self.now

    def advance(self, seconds):
        self.now += seconds

class Catalog:
    def __init__(self):
        self.available = False
        self.calls = 0

    def price(self, sku):
        self.calls += 1
        if not self.available:
            raise TimeoutError("Catalog timed out")
        return {"sku": sku, "price_cents": 1250}

def main():
    clock = FakeClock()
    catalog = Catalog()
    breaker = CircuitBreaker(threshold=3, cooldown=10, clock=clock)

    def request():
        try:
            result = breaker.call(catalog.price, "A-1")
        except (TimeoutError, CircuitOpen) as exc:
            result = type(exc).__name__
        print(f"t={clock.now:g} state={breaker.state.value} "
              f"calls={catalog.calls} result={result}")

    for _ in range(5):
        request()
    clock.advance(10)
    request()  # First recovery probe still fails.
    catalog.available = True
    clock.advance(10)
    request()  # Successful probe closes the breaker.
    request()

if __name__ == "__main__":
    main()
```


Catalog represents a price service with an available switch and an invocation counter. When unavailable, it raises an exception rather than waiting. FakeClock is a callable whose clock value we control manually. That lets us examine what happens after ten seconds without waiting for ten real seconds.

Run:

```bash
python demo.py
```

Expected output:

```text
t=0 state=closed calls=1 result=TimeoutError
t=0 state=closed calls=2 result=TimeoutError
t=0 state=open calls=3 result=TimeoutError
t=0 state=open calls=3 result=CircuitOpen
t=0 state=open calls=3 result=CircuitOpen
t=10 state=open calls=4 result=TimeoutError
t=20 state=closed calls=5 result={'sku': 'A-1', 'price_cents': 1250}
t=20 state=closed calls=6 result={'sku': 'A-1', 'price_cents': 1250}
```

Look at the fourth and fifth rows. The caller tried to obtain a price, but the catalog's invocation count remained at three. That's the crucial difference from a retry: the operation isn't attempted at all. In a real integration, we would have avoided two network requests and their potential delays.

At ten seconds, a probe is allowed but still fails. The cooldown starts again. At twenty seconds, the catalog responds successfully; the circuit returns to CLOSED, allowing the next request through normally. HALF_OPEN only exists while the probe is running, so that intermediate state doesn't appear in the final output lines.

## 6. Write automated tests

Resilience patterns can develop subtle bugs during transitions. Observing the successful path isn't enough. Save test_breaker.py:


```python
import unittest
from breaker import CircuitBreaker, CircuitOpen, State
from demo import FakeClock, Catalog

class BreakerTests(unittest.TestCase):
    def setUp(self):
        self.clock = FakeClock()
        self.catalog = Catalog()
        self.breaker = CircuitBreaker(3, 10, self.clock)

    def request(self):
        return self.breaker.call(self.catalog.price, "A-1")

    def fail_three_times(self):
        for _ in range(3):
            with self.assertRaises(TimeoutError):
                self.request()

    def test_threshold_and_fast_failure(self):
        self.fail_three_times()
        self.assertIs(self.breaker.state, State.OPEN)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.assertEqual(self.catalog.calls, 3)

    def test_success_resets_failures(self):
        with self.assertRaises(TimeoutError):
            self.request()
        self.catalog.available = True
        self.request()
        self.assertEqual(self.breaker.failures, 0)
        self.assertIs(self.breaker.state, State.CLOSED)

    def test_failed_probe_reopens(self):
        self.fail_three_times()
        self.clock.advance(10)
        with self.assertRaises(TimeoutError):
            self.request()
        self.assertIs(self.breaker.state, State.OPEN)
        self.assertEqual(self.breaker.open_until, 20)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.assertEqual(self.catalog.calls, 4)

    def test_recovery_probe_closes(self):
        self.fail_three_times()
        self.catalog.available = True
        self.clock.advance(9)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.clock.advance(1)
        self.assertEqual(self.request()["price_cents"], 1250)
        self.assertIs(self.breaker.state, State.CLOSED)
        self.assertEqual(self.breaker.failures, 0)

    def test_validation_error_does_not_trip_closed_circuit(self):
        def invalid():
            raise ValueError("Invalid SKU")
        with self.assertRaises(ValueError):
            self.breaker.call(invalid)
        self.assertEqual(self.breaker.failures, 0)
        self.assertIs(self.breaker.state, State.CLOSED)

    def test_inconclusive_probe_reopens(self):
        self.fail_three_times()
        self.clock.advance(10)
        def invalid():
            raise ValueError("Invalid SKU")
        with self.assertRaises(ValueError):
            self.breaker.call(invalid)
        self.assertIs(self.breaker.state, State.OPEN)
        self.assertEqual(self.breaker.open_until, 20)

if __name__ == "__main__":
    unittest.main()
```


Run the tests:

```bash
python -m unittest -v
```

The expected result is six successful tests. test_threshold_and_fast_failure confirms blocked requests never reach the catalog. test_success_resets_failures checks that a success clears previous failures. Recovery tests check the precise time boundary and a failed probe that starts another cooldown. The remaining two cases verify how unclassified exceptions behave in different states.

There is no need for time.sleep or a working internet connection. Each test creates an independent clock, catalog and breaker. If you accidentally allow a request one second before its deadline, the boundary assertions catch that regression.

## 7. Real integration and limitations

To use this class with an HTTP function, first adapt its exception model. A 503 response and a socket exception aren't necessarily represented the same way across libraries. Define which failures indicate unhealthy service behavior; typically, you don't want all 4xx responses or business-level rejections to count. The wrapped operation must raise an appropriate classified exception when it encounters a condition you want to count. Returning a dictionary containing status 503 would be treated as success because no exception was raised.

Also decide where the circuit breaker lives relative to retries. If every individual attempt goes through the breaker, every failure may contribute to its state. If you wrap an operation that already contains multiple retries, the breaker observes the result of the overall operation rather than each network request. In either case, the retry loop must stop when it receives CircuitOpen.

This implementation isn't thread-safe or safe for concurrent asynchronous tasks: two requests could observe the same state and both run a probe. Real services must protect state transitions and limit the number of in-flight probes; avoid holding a global lock across slow network operations. Use maintained libraries that account for your runtime's concurrency model. Multiple application replicas will have independent breaker state unless you design additional coordination. That's not necessarily wrong, but it may increase the number of probes during an outage.

While OPEN, a service can return a temporary error, serve explicitly stale cached data or queue work for later. Don't invent prices or report false success when reliable information is unavailable. Don't use stale cache data for decisions that require current information, like verifying a balance or charging an order.

Record the dependency name, transitions, classified errors and blocked requests. Avoid logging credentials or personal data. You can examine those events with the [Python JSON log analysis tool](/en/analyze-json-logs-python). Changing thresholds without metrics can turn a minor incident into unnecessary downtime.

## 8. Frequently asked questions

**Why are calls blocked even when the dependency has recovered?** While OPEN, requests are blocked until the deadline. The service might become healthy earlier; the probe detects recovery without flooding it. A cooldown that's too long hurts perceived availability.

**Can each user have a breaker?** Only if the isolation policy justifies it. Breakers per dependency or operation are usually more useful, while an unbounded collection of per-user breakers consumes memory. Don't confuse an individual authorization rejection with a global outage.

**Does the breaker open only on errors?** In this example, yes. A more advanced version might observe latency or failure rate with appropriate limits and sample sizes. Start with a policy that you can explain and measure.

## Conclusion

A good system isn't one that never encounters errors; it's one that limits their consequences. A circuit breaker converts a sequence of failures into a control decision: stop calling, allow a probe, and resume normal operations when there is evidence of recovery.

The project is small, runnable and testable. Understanding its transitions gives you a foundation for more resilient integrations. Keep timeouts, retries and concurrency limits as explicit policies, and use measurements to decide how to combine them.

## Official references

- [Microsoft Azure Architecture Center: Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Python: time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
