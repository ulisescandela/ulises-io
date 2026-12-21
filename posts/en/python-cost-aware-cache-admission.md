---
title: "Cost-Aware Cache Admission in Python"
category: "Programming"
date: "2026-12-21"
excerpt: "Implement an LRU cache that admits results according to retrieval cost, with reproducible tests and practical measurement criteria."
published: true
sourceSlug: "cache-python-admision-coste"
tags: ["Python", "Backend", "Tutorial"]
---

Not every result deserves equal cache space. A query that takes one millisecond and another that consumes a hundred units of work may compete for the same slot. In the [previous tutorial](/en/python-cache-admission-time-window), we distinguished recent reuse from isolated requests. Now we will explore another dimension: retrieval cost.

## Goal and environment

We will build a local cache with threshold-based admission and LRU eviction. You need Python 3.11 or later and no external dependencies. Create a directory containing `cache.py` and `test_cache.py`. The loader returns a pair containing the value and a nonnegative integer cost. Units must be consistent, such as estimated milliseconds of origin work. Do not mix money, time and bytes in the same variable.

Admission decides whether to retain a new result. Eviction decides which existing result to remove when space runs out. These are independent policies. Here we use a fixed threshold for the former and recency for the latter. A cheap result still reaches the caller; it simply does not occupy persistent cache space.

## Implementation

Save this code as `cache.py`.

```python
from collections import OrderedDict

class Cache:
    def __init__(self, capacity, min_cost):
        if capacity < 1 or min_cost < 0:
            raise ValueError("invalid limits")
        self.capacity = capacity
        self.min_cost = min_cost
        self.data = OrderedDict()

    def get(self, key, load):
        if key in self.data:
            self.data.move_to_end(key)
            return self.data[key]
        value, cost = load(key)
        if not isinstance(cost, int) or cost < 0:
            raise ValueError("invalid cost")
        if cost >= self.min_cost:
            self.data[key] = value
            if len(self.data) > self.capacity:
                self.data.popitem(last=False)
        return value
```

The ordered dictionary moves a hit to the end and removes the least recent item from the beginning. We check key membership rather than value truthiness, allowing zero, empty strings and None to be stored. The loader runs only on a miss. If it raises an exception, the cache remains unchanged. If it returns an invalid cost, we reject the contract before storing anything.

The threshold is inclusive. With capacity two and threshold ten, a result costing ten is admitted while one costing nine is not. When a third admitted result arrives, we remove the least recently used entry. Its cost is not compared with the incoming entry; that is a deliberate limitation of this policy.

## Reproducible example

Open Python from the same directory and import Cache. Create an instance with capacity two and threshold ten. Run `c.get("a", lambda k: ("A", 20))` followed by `c.get("b", lambda k: ("B", 1))`. Both calls return their values, but only a appears in `list(c.data)`. Another request for a avoids the loader. Another request for b runs it again.

## Tests

Save the following as `test_cache.py`.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def test_cheap(self):
        c = Cache(2, 10)
        self.assertEqual(c.get("a", lambda k: (None, 1)), None)
        self.assertNotIn("a", c.data)

    def test_expensive(self):
        c = Cache(2, 10)
        c.get("a", lambda k: (42, 10))
        self.assertEqual(c.get("a", lambda k: self.fail()), 42)

    def test_eviction(self):
        c = Cache(2, 10)
        for k in "abac":
            c.get(k, lambda x: (x, 10))
        self.assertEqual(list(c.data), ["a", "c"])

    def test_invalid(self):
        c = Cache(2, 10)
        with self.assertRaises(ValueError):
            c.get("a", lambda k: (42, -1))
        self.assertFalse(c.data)

    def test_failure(self):
        c = Cache(2, 10)
        def fail(k):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            c.get("a", fail)
        self.assertFalse(c.data)
```

Run `python -m unittest -v`. The expected result is five passing tests. We cover the exact threshold, null values, eviction, origin errors and invalid costs. There is no need to sleep or rely on a remote server. The eviction test accesses a again before introducing c, so b must disappear.

## Choosing a cost

Observed elapsed time may include network waits, contention and operating system noise. An estimate based on query type may be more stable but can become outdated. Start with an explicit unit and record both estimated and observed costs. Do not let clients directly declare the cost; calculate it inside the trusted service.

A cheap query repeated thousands of times may deserve more memory than an expensive query executed once. This algorithm does not estimate frequency. To compare policies, replay the same trace against ordinary LRU and cost-aware admission. Record origin calls, cumulative work, latency and evictions. A higher hit ratio does not guarantee less total work. If one policy avoids a hundred loads costing one unit each and another avoids two loads costing a hundred units each, the latter avoids more work despite fewer hits.

## Performance, security and limitations

Dictionary operations have constant average cost, excluding hashing and loading. Memory is bounded by entry count rather than actual size. For large values combine this policy with a [byte budget](/en/python-cache-byte-budget). Never store private results under keys shared across tenants; include authorization context and validate permissions before looking up the cache. Limit key sizes and origin requests as well.

This example is synchronous and single-threaded. It has no TTL, invalidation or cross-process coordination. An expensive result is not necessarily valid forever. Freshness must be managed separately. This is not GreedyDual-Size or TinyLFU: it is a simple policy designed to isolate and measure an admission decision.

## Conclusion

Separating admission from eviction lets you experiment without changing the entire architecture. Measure avoided work rather than hits alone, and keep ordinary LRU as a baseline before adopting a more complex policy.

Official references: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) and [unittest](https://docs.python.org/3/library/unittest.html).
