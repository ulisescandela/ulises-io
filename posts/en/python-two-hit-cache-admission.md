---
title: "Keep One-Off Requests from Flushing Your Python LRU Cache"
category: "Programming"
date: "2026-12-19"
excerpt: "Admit a key only after two recent misses to protect reused values, then compare the policies with deterministic Python tests."
published: true
sourceSlug: "cache-python-admision-dos-accesos"
tags: ["Python", "Backend", "Tutorial"]
---

A catalog keeps two frequently requested queries in cache: A and B. Then six distinct queries arrive and nobody repeats any of them. An ordinary LRU cache admits every response. It knows to evict the least recently used entry, but it still makes room for values it may never read again. When someone asks for A or B next, the service has to redo part of the work.

Eviction answers **what leaves when space runs out**. Admission answers **whether the result you just loaded should take up space at all**. Here we keep LRU eviction but wait for a second recent miss before storing a key's value. The first request still receives its response. We just don't give it a slot among the retained values.

## Two structures with separate limits

Use one ordered dictionary for cached values and another for recent miss markers. A live hit moves its entry to the end; when the cache fills, remove its oldest entry. A key's first miss leaves a marker, not a cached payload. If it misses again while that marker exists, store the new result and remove the marker. A live entry doesn't need to pass admission again while it remains cached.

A marker's window is measured in **entries**, not seconds. A history that holds four markers drops the oldest when a fifth new marker arrives. It isn't a running count of lifetime popularity. The cap keeps a stream of new keys from growing the history indefinitely, although large keys still use more memory.

## Implementation and tests

Save this as `cache.py` in an empty directory. Python 3.11 and the standard library are enough. The loader runs before the cache changes the history or evicts anything, so an origin exception doesn't count toward admission. We check whether the key is present rather than whether the value is truthy: `b""` is a valid cache entry.

```python
from collections import OrderedDict

class Cache:
    def __init__(self, capacity, history, *, two_hit=True):
        if capacity < 1 or history < 1:
            raise ValueError("capacity and history must be positive")
        self.capacity = capacity
        self.history = history
        self.two_hit = two_hit
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def get(self, key, load):
        if key in self.live:
            self.live.move_to_end(key)
            return self.live[key]

        value = load(key)
        if self.two_hit:
            if key not in self.seen:
                self.seen[key] = None
                if len(self.seen) > self.history:
                    self.seen.popitem(last=False)
                return value
            del self.seen[key]

        self.live[key] = value
        if len(self.live) > self.capacity:
            self.live.popitem(last=False)
        return value
```

Save the next block as `test_cache.py` and run `python -m unittest -v` to measure the difference.

```python
import unittest
from cache import Cache

TRACE = "A A B B X1 X2 X3 A B X4 X5 X6 A B".split()

def origin_calls(cache, trace):
    calls = []
    def load(key):
        calls.append(key)
        return b""
    for key in trace:
        assert cache.get(key, load) == b""
    return len(calls)

class CacheTests(unittest.TestCase):
    def test_trace(self):
        self.assertEqual(origin_calls(Cache(2, 4, two_hit=False), TRACE), 12)
        self.assertEqual(origin_calls(Cache(2, 4), TRACE), 10)

    def test_empty_bytes(self):
        self.assertEqual(origin_calls(Cache(2, 4), "AAA"), 2)

    def test_history_boundary(self):
        c = Cache(2, 1)
        self.assertEqual(origin_calls(c, "ABAAA"), 4)
        self.assertLessEqual(len(c.seen), 1)

    def test_live_hit_refreshes_recency(self):
        c = Cache(2, 4)
        origin_calls(c, "AABBACC")
        self.assertEqual(list(c.live), ["A", "C"])

    def test_loader_failure_preserves_state(self):
        c = Cache(2, 4)
        origin_calls(c, "AAB")
        before = (list(c.live.items()), list(c.seen.items()))
        def fail(key):
            raise RuntimeError("origin unavailable")
        with self.assertRaises(RuntimeError):
            c.get("B", fail)
        self.assertEqual((list(c.live.items()), list(c.seen.items())), before)
```

## What the trace shows

With two value slots and four history markers, the trace starts with A, A, B, B. Plain LRU loads twice in that prefix; two-hit admission loads four times. That's the cold-start cost. Two bursts of distinct keys follow. Plain LRU replaces A and B during each burst, while the admission filter stores only markers for those new requests. The full trace produces **12 origin calls with plain LRU and 10 with two-hit admission**. That's a deterministic example, not a latency or savings promise for production.

Before enabling it, replay a sample of your workload and compare origin calls, hits, and memory spent on history. If most keys are immediately reused and one-off bursts are rare, the extra load may not pay for itself. This example doesn't expire values, coalesce concurrent loads, or synchronize threads. It also caps entries by count, not bytes: add your [byte budget](/en/python-cache-byte-budget) if payload sizes vary substantially.

References: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) and [unittest](https://docs.python.org/3/library/unittest.html).
