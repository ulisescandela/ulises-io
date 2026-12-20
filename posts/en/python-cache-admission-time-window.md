---
title: "Time-Bounded Two-Hit Cache Admission in Python"
category: "Programming"
date: "2026-12-20"
excerpt: "Combine two-hit admission, a monotonic clock and bounded history to distinguish recent reuse from isolated requests."
published: true
sourceSlug: "cache-python-admision-ventana-tiempo"
tags: ["Python", "Backend", "Tutorial"]
---

A query repeated after a week does not necessarily deserve the same treatment as one repeated nine seconds later. In the [two-hit admission tutorial](/en/python-two-hit-cache-admission), we bounded the history by entry count. Today we add a time limit without losing that protection against unbounded growth.

## Goal and environment

You need Python 3.11 or later and a directory containing two files: `cache.py` and `test_cache.py`. No Redis instance or third-party packages are required. We will build a local LRU cache with independent limits for retained values and request history. The history stores only a key and its expiration deadline. A second successful load before that deadline admits the value. A load after expiration starts a new window.

Do not confuse this window with a value TTL. The window governs admission; a TTL governs the freshness of a value that has already been admitted. These are separate decisions. This example does not implement value TTL.

## Implementation

Save the following code as `cache.py`.

```python
from collections import OrderedDict
from time import monotonic
from math import isfinite

class Cache:
    def __init__(self, capacity, history, window, clock=monotonic):
        if capacity < 1 or history < 1:
            raise ValueError("positive limits required")
        if not isfinite(window) or window <= 0:
            raise ValueError("positive finite window required")
        self.capacity = capacity
        self.history = history
        self.window = window
        self.clock = clock
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def get(self, key, load):
        if key in self.live:
            self.live.move_to_end(key)
            return self.live[key]
        value = load(key)
        now = self.clock()
        while self.seen:
            oldest = next(iter(self.seen))
            if self.seen[oldest] > now:
                break
            self.seen.popitem(last=False)
        if key in self.seen:
            del self.seen[key]
            self.live[key] = value
            if len(self.live) > self.capacity:
                self.live.popitem(last=False)
        else:
            self.seen[key] = now + self.window
            if len(self.seen) > self.history:
                self.seen.popitem(last=False)
        return value
```

A monotonic clock measures intervals without depending on civil clock adjustments. Injecting the clock lets us test boundaries without sleeping. Every marker has the same lifetime, so deadlines remain ordered by insertion. We can remove expired markers from the beginning of the dictionary without scanning every valid marker.

First look for a live value. A hit updates its LRU position. On a miss, run the loader and read the clock after it finishes. This choice measures time between successful loads, rather than request arrivals. An origin failure leaves state unchanged. A marker expiring exactly now is no longer valid. If a valid marker exists, consume it and retain the result; otherwise, register a new marker.

## Reproducible tests

Save the following block as `test_cache.py` and run `python -m unittest -v`.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, 2, 10, lambda: self.now)
        self.calls = 0

    def load(self, key):
        self.calls += 1
        return key

    def get(self, key):
        return self.cache.get(key, self.load)

    def test_admit(self):
        self.get("a")
        self.now = 9
        self.get("a")
        self.get("a")
        self.assertEqual(self.calls, 2)

    def test_boundary(self):
        self.get("a")
        self.now = 10
        self.get("a")
        self.assertNotIn("a", self.cache.live)
        self.get("a")
        self.assertIn("a", self.cache.live)

    def test_history_limit(self):
        for key in "abc":
            self.get(key)
        self.assertEqual(list(self.cache.seen), ["b", "c"])

    def test_failure(self):
        self.get("a")
        def fail(key):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            self.cache.get("a", fail)
        self.assertIn("a", self.cache.seen)
        self.assertNotIn("a", self.cache.live)

    def test_eviction(self):
        for key in "aabbacc":
            self.get(key)
        self.assertEqual(list(self.cache.live), ["a", "c"])
```

The expected result is five passing tests. In the first test, requests at seconds zero and nine load the origin; the third retrieves the retained value. In the second test, arriving exactly at second ten starts a new window. The remaining tests cover history capacity, error behavior and LRU eviction.

## Performance and security

Dictionary operations have constant average cost. A cleanup may remove many markers in one call, but each marker is inserted and removed at most once per admission cycle. Amortized maintenance cost is constant per request, excluding the loader and key hashing cost. Memory is bounded by entry count, not bytes. For large responses, also apply a [byte budget](/en/python-cache-byte-budget).

A window that is too short increases origin calls; one that is too long admits rarely repeated requests. Replay representative traces and measure hits, origin calls and latency before choosing settings. Do not accept arbitrarily large keys or share results across users without including their authorization context. Admission does not replace rate limiting or access controls.

This example is synchronous and single-threaded. Expired markers are cleaned during successful misses, not by a background process; their count remains bounded even if no new requests arrive. Multiple workers require additional coordination. The example neither caches origin errors nor guarantees freshness of admitted values.

## Conclusion

A time window makes recent reuse explicit. Independent limits let you tune admission without confusing popularity with freshness. Start with conservative settings and compare against plain LRU using real workload data.

Official references: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [monotonic](https://docs.python.org/3/library/time.html#time.monotonic) and [unittest](https://docs.python.org/3/library/unittest.html).
