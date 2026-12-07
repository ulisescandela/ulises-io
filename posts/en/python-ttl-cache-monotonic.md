---
title: "Build a Bounded TTL Cache in Python with a Monotonic Clock"
category: "Programming"
date: "2026-12-07"
excerpt: "Implement a bounded TTL cache with LRU eviction and deterministic tests in Python."
published: true
tags: ["Python", "Backend", "Tutorial"]
sourceSlug: "cache-ttl-python-monotonic"
---

Repeated database or API reads consume time and resources even when the result has not changed. A local cache lets us reuse a result for a defined interval. Keeping results forever, however, introduces stale data and unbounded memory consumption. We will address both problems with a small data structure combining time-based expiration (TTL) and least-recently-used eviction (LRU).

## Goals and prerequisites

You need Python 3.11 or later, a terminal, and two files: cache.py and test_cache.py. No external dependencies are required. We will build a synchronous, single-threaded cache with a maximum capacity measured in entries. You will learn to distinguish a missing key from a None value, choose the right clock, and test expiration without waiting for real seconds.

## Two different policies

TTL means time to live. If we store a price at time 100 with a TTL of 30 seconds, it becomes invalid at time 130. Reading it at time 120 does not change its expiration. LRU means least recently used: if capacity is two and three distinct keys arrive, we remove the least recently used live entry. TTL addresses freshness; LRU addresses capacity. Neither guarantees that the cached value always matches the source.

We use time.monotonic rather than time.time because the former does not move backwards when the civil clock changes. Its origin is arbitrary: only differences between readings of the same clock matter. Do not persist its values in a database expecting to interpret them after a process restart.

## Complete implementation

Save the following as cache.py.

```python
import time
from collections import OrderedDict

class TTLCache:
    def __init__(self, capacity, ttl, clock=time.monotonic):
        if capacity < 1 or ttl <= 0:
            raise ValueError("positive capacity and TTL required")
        self.capacity = capacity
        self.ttl = ttl
        self.clock = clock
        self.data = OrderedDict()

    def get(self, key):
        now = self.clock()
        if key not in self.data:
            raise KeyError(key)
        value, expires = self.data[key]
        if now >= expires:
            del self.data[key]
            raise KeyError(key)
        self.data.move_to_end(key)
        return value

    def put(self, key, value):
        now = self.clock()
        for k, (_, expires) in list(self.data.items()):
            if now >= expires:
                del self.data[k]
        self.data[key] = (value, now + self.ttl)
        self.data.move_to_end(key)
        while len(self.data) > self.capacity:
            self.data.popitem(last=False)

if __name__ == "__main__":
    cache = TTLCache(2, 30)
    cache.put("product:1", 120)
    print(cache.get("product:1"))
```

Run `python cache.py`. The expected output is 120. OrderedDict preserves key order and lets us move an entry to the end. We interpret that end as the most recently used position. Each internal value is a tuple containing the data and its expiration instant.

The get method first checks whether the key exists. If it has expired, it deletes it and raises KeyError, just like a missing key. This lets us store None without confusing it with a cache miss. If the entry is live, it moves the key to the end and returns the data. The put method removes expired entries before inserting, renews the expiration of an existing key, and evicts the oldest entries until capacity is respected.

## Step-by-step example

| Operation | Order from least to most recently used |
|---|---|
| put(a, 1) | a |
| put(b, 2) | a, b |
| get(a) | b, a |
| put(c, 3) | a, c |

Assume all operations occur before expiration. Reading a prevents its eviction but does not extend its TTL. If you need sliding expiration, explicitly change that policy. A price cache will often prefer a fixed expiration so that a popular price does not survive indefinitely.

## Reproducible tests

Save this file as test_cache.py.

```python
import unittest
from cache import TTLCache

class CacheTests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = TTLCache(2, 10, lambda: self.now)

    def test_expiry(self):
        self.cache.put("a", 1)
        self.now = 9
        self.assertEqual(self.cache.get("a"), 1)
        self.now = 10
        with self.assertRaises(KeyError):
            self.cache.get("a")

    def test_lru(self):
        self.cache.put("a", 1)
        self.cache.put("b", 2)
        self.cache.get("a")
        self.cache.put("c", 3)
        with self.assertRaises(KeyError):
            self.cache.get("b")
        self.assertEqual(self.cache.get("a"), 1)

    def test_refresh(self):
        self.cache.put("a", None)
        self.now = 8
        self.cache.put("a", None)
        self.now = 11
        self.assertIsNone(self.cache.get("a"))
```

Run `python -m unittest -v`. Three successful tests are expected. We inject a controllable clock to advance from 9 to 10 seconds without sleeping. This avoids slow tests and lets us check the exact expiration boundary. We also verify that a write renews the deadline and that None is a legitimate value.

## Integration and errors

In a real application, attempt a cache read and catch KeyError only around get. On a miss, query the source and store the result only if the query succeeded. Do not indiscriminately catch source exceptions: a network failure is not a valid price. If an operation changes a product, invalidate or update its entry after the transaction commits. A short TTL limits the duration of stale data but does not replace invalidation.

The key must include every dimension affecting the result, such as product identifier, currency, and region. If caching private data, include the authorization scope and check permissions before accessing the cache. Never share private responses between users by reusing an overly broad key. Avoid storing secrets and mutable objects that other consumers might alter.

## Performance and limitations

OrderedDict reads and moves have average constant cost. A write scans all entries to clean up expiration, so it costs O(n) and creates a temporary O(n) list. This is a deliberate choice to keep the example simple. At large capacities, consider an expiration heap or a specialized library. Capacity limits entries, not bytes: a single value could consume substantial memory.

This implementation is not thread-safe and does not coordinate multiple processes. It also does not prevent simultaneous requests from querying the source on a miss. For that problem, consider per-key coordination and concurrency limits, as discussed in the [semaphore tutorial](/en/limit-concurrency-python-asyncio-semaphore). Do not hold a global lock during a network call. If you need a cache shared across servers, evaluate an external service and its own failure modes.

## Conclusion

A cache is not a source of truth. First define how much staleness you can tolerate and how much memory you can allocate. Then measure hits, misses, evictions, and source latency. Combining TTL, bounded capacity, and an injectable clock provides an understandable and testable foundation for experimenting with those decisions.

## References

- [Python: OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict)
- [Python: time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
