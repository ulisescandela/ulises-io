---
title: "Spread Cache Expiration with TTL Jitter in Python"
category: "Programming"
date: "2026-12-11"
excerpt: "Spread cache expiration spikes with bounded TTL jitter and reproducible tests."
published: true
sourceSlug: "cache-jitter-ttl-python"
tags: ["Python", "Backend", "Tutorial"]
---

A cache can work correctly for minutes and still cause a load spike when thousands of entries expire together. This happens during service warm-up, catalog imports or process restarts. A TTL bounds entry age but does not guarantee that expirations are spread out. This tutorial introduces controlled random variation, measures its effect and preserves an upper freshness bound.

## Environment and contract

You need Python 3.11 or later. Create a directory containing jitter.py and test_jitter.py. No dependencies are required. The exercise models expiration times, not a database or distributed cache. If you need a cache implementation first, read [bounded TTL caching with a monotonic clock](/en/python-ttl-cache-monotonic).

Suppose a thousand products are loaded at the same instant with a 60-second TTL. Without variation, all expire at second 60. If each product receives a random lifetime between 48 and 60 seconds, potential load is spread across several seconds. The lifetime never exceeds the configured maximum. This matters when the TTL represents a freshness constraint rather than merely a performance preference.

## Implementation

Save the following code as jitter.py.

```python
from random import Random
from math import isfinite

def expiration(now, ttl, fraction, rng):
    if not all(isfinite(x) for x in (now, ttl, fraction)):
        raise ValueError("finite values required")
    if ttl <= 0 or not 0 <= fraction < 1:
        raise ValueError("invalid TTL or fraction")
    return now + ttl * (1 - fraction * rng.random())

def simulate(count, ttl, fraction, seed=42):
    rng = Random(seed)
    buckets = {}
    for _ in range(count):
        second = int(expiration(0, ttl, fraction, rng))
        buckets[second] = buckets.get(second, 0) + 1
    return buckets

if __name__ == "__main__":
    for fraction in (0, 0.2):
        buckets = simulate(1000, 60, fraction)
        print(fraction, len(buckets), max(buckets.values()))
```

The expiration function accepts the current instant, maximum lifetime, variation fraction and random generator. A zero fraction returns the ordinary expiration. A fraction of 0.2 reduces the lifetime by up to twenty percent. The generator returns values from zero inclusive to one exclusive. The formula never extends data lifetime. We validate finite values to prevent NaN or infinity from creating entries that do not expire correctly.

The simulation groups expirations into integer-second buckets. It does not represent actual requests: an expired entry triggers a lookup only when requested, unless an active refresh process exists. The results therefore measure potential concentration, not predicted latency or throughput.

## Running the experiment

Run `python jitter.py`. The first row should report one bucket containing a thousand expirations. The second should report multiple buckets and a maximum below a thousand. A fixed seed makes the experiment reproducible. In production, do not initialize every process with the same seed: that would reintroduce correlation. Use a normally initialized Random instance or the process's default generator.

## Tests

Save this code as test_jitter.py and run `python -m unittest -v`. Four passing tests are expected.

```python
import unittest
from random import Random
from jitter import expiration, simulate

class Tests(unittest.TestCase):
    def test_bounds(self):
        rng = Random(42)
        for _ in range(1000):
            self.assertTrue(48 <= expiration(0, 60, .2, rng) <= 60)

    def test_no_jitter(self):
        self.assertEqual(simulate(1000, 60, 0), {60: 1000})

    def test_spread(self):
        buckets = simulate(1000, 60, .2)
        self.assertEqual(sum(buckets.values()), 1000)
        self.assertGreater(len(buckets), 1)
        self.assertLess(max(buckets.values()), 1000)

    def test_invalid(self):
        for ttl, fraction in [(0, .2), (60, 1), (60, -.1), (float("nan"), 0)]:
            with self.assertRaises(ValueError):
                expiration(0, ttl, fraction, Random(42))
```

The tests check properties rather than an exact histogram. This allows changes to the generator without coupling the contract to a particular sequence. The bounds test is especially important because a sign error could extend freshness beyond the permitted maximum.

## Integrating with a real cache

Calculate expiration after successfully receiving data from the source. Use time.monotonic to measure intervals within a process. Store the expiration alongside the value and check whether the clock has reached it before returning the value. Do not recalculate lifetime on every read: that would create a sliding window and could preserve old data indefinitely. If the source fails, do not automatically renew freshness.

TTL jitter does not prevent two concurrent requests from loading the same key. Use [single-flight](/en/python-asyncio-singleflight-cache-stampede) for that problem. It also does not replace invalidation after writes. If you cache missing records, apply a separate maximum as described in [negative caching](/en/negative-caching-python).

## Performance and security

The calculation takes constant time and memory per entry. The simulation uses memory proportional to occupied buckets rather than storing every expiration. In production, measure upstream requests per second, hits, latency and evictions. Compare equivalent traffic windows before and after the change. Reducing average lifetime can increase total upstream requests even while reducing peaks.

Do not use randomness as an authorization mechanism. Scope keys by access permissions and do not let external clients choose arbitrary lifetimes. For permission revocation or critical information, a TTL cache does not guarantee immediate invalidation. Monotonic clocks are not comparable across machines either; use server-side expiration operations in distributed storage.

## Conclusion

Jitter spreads expirations without increasing maximum data age. Start with a small fraction, measure the cost of reducing average TTL and combine the technique with per-key coordination when appropriate. Primary references: [random](https://docs.python.org/3/library/random.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic).
