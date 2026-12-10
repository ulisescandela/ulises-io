---
title: "Negative Caching in Python: Cache Missing Records Without Hiding Failures"
category: "Programming"
date: "2026-12-10"
excerpt: "Implement negative caching with independent TTLs, bounded capacity and explicit invalidation."
published: true
sourceSlug: "cache-negative-python"
tags: ["Python", "Backend", "Tutorial"]
---

A lookup that finds no product still consumes resources. If thousands of requests ask for the same nonexistent identifier, repeating the database query provides no new information. Negative caching temporarily remembers that absence. This tutorial builds a small implementation that distinguishes confirmed absence from infrastructure failure.

## Contract and environment

You need Python 3.11 or later and two files in an empty directory: cache.py and test_cache.py. No packages are required. The loader receives a key and returns a string or None when the record genuinely does not exist. If it cannot query the source, it must raise an exception. Never turn a timeout into None: that loses the distinction between unknown and nonexistent.

| Result | Action |
| --- | --- |
| Record found | Cache for 60 seconds |
| Confirmed absence | Cache for 5 seconds |
| Upstream failure | Propagate without caching |

These values are illustrative, not universal recommendations. Absence often deserves a shorter window because a record may be created immediately after a lookup. A monotonic clock measures intervals independently of system clock adjustments.

## Implementation

Save this block as cache.py.

```python
from collections import OrderedDict
from time import monotonic

class Cache:
    def __init__(self, load, *, clock=monotonic, capacity=128):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.load = load
        self.clock = clock
        self.capacity = capacity
        self.entries = OrderedDict()

    def get(self, key):
        if key in self.entries:
            value, expires = self.entries[key]
            if self.clock() < expires:
                self.entries.move_to_end(key)
                return value
            del self.entries[key]
        value = self.load(key)
        ttl = 5 if value is None else 60
        self.entries[key] = (value, self.clock() + ttl)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)
        return value

    def invalidate(self, key):
        self.entries.pop(key, None)
```

Dictionary membership distinguishes a cache miss from a stored None result. Do not rely on truthiness: an empty string can also be valid. Each entry has its own expiration. At the exact boundary, the source is queried again. The clock is read after loading, so the lifetime applies to the received result.

OrderedDict lets us move an accessed entry to the end and evict the least recently used entry when capacity is exceeded. This bounds the number of entries, not their byte size. Expiration cleanup is lazy: an expired entry can remain until it is accessed or evicted. If the loader raises, the subsequent assignment never happens.

## Reproducible tests

Save this block as test_cache.py and run `python -m unittest -v` from the directory. The expected result is five passing tests. An injected clock lets us test boundaries without sleeping.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.calls = 0
        self.data = {}
        self.cache = Cache(self.load, clock=lambda: self.now, capacity=2)

    def load(self, key):
        self.calls += 1
        if key == "error":
            raise OSError("offline")
        return self.data.get(key)

    def test_missing(self):
        self.assertIsNone(self.cache.get("a"))
        self.data["a"] = "new"
        self.now = 4
        self.assertIsNone(self.cache.get("a"))
        self.assertEqual(self.calls, 1)
        self.now = 5
        self.assertEqual(self.cache.get("a"), "new")
        self.assertEqual(self.calls, 2)

    def test_failure(self):
        for _ in range(2):
            with self.assertRaises(OSError):
                self.cache.get("error")
        self.assertEqual(self.calls, 2)

    def test_invalidate(self):
        self.cache.get("a")
        self.data["a"] = "new"
        self.cache.invalidate("a")
        self.assertEqual(self.cache.get("a"), "new")

    def test_capacity(self):
        for key in ("a", "b", "c"):
            self.cache.get(key)
        self.cache.get("a")
        self.assertEqual(self.calls, 4)

    def test_positive(self):
        self.data["a"] = ""
        self.assertEqual(self.cache.get("a"), "")
        self.now = 59
        self.assertEqual(self.cache.get("a"), "")
        self.assertEqual(self.calls, 1)
        self.now = 60
        self.cache.get("a")
        self.assertEqual(self.calls, 2)
```

The first test simulates creation after a missing lookup. Before five seconds the absence remains visible; at the boundary the new value appears. The second checks that an outage does not become a false negative. The third demonstrates immediate invalidation after a write. The fourth forces eviction, and the fifth checks that an empty string is a positive result.

## Integration and security

In an API, translate None to 404 only when the loader has confirmed absence. A failed connection may warrant 503; it must not become a cached 404. Invalidate after the creation or modification transaction commits, not before: an intervening read could cache the old state again.

Do not share entries between users with different permissions. If visibility depends on a tenant, include the authorized scope in the key or avoid caching that response. Validate identifiers and rate-limit requests: an attacker can generate unique keys to evict useful entries. Do not log sensitive keys without redaction. Capacity bounds memory damage but does not protect the database on its own.

## Performance and limitations

A dictionary hit and order update have average constant cost. The source still dominates the cost of a cache miss. Measure positive hits, negative hits, misses, evictions and upstream latency separately. A high negative hit rate may indicate broken clients or abuse rather than a product improvement.

This implementation is synchronous and intended for one thread. It does not share state across processes or prevent simultaneous lookups. If concurrency is required, consider per-key coordination; if distributed consistency is required, use shared storage and an explicit invalidation strategy. A cache does not replace database integrity constraints.

## Conclusion

Caching absence is useful when absence is a legitimate and relatively stable result. Keep errors separate, use short expirations and define invalidation. Continue with [TTL caching](/en/python-ttl-cache-monotonic) and [single-flight](/en/python-asyncio-singleflight-cache-stampede). References: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [monotonic](https://docs.python.org/3/library/time.html#time.monotonic), and [HTTP caching RFC 9111](https://www.rfc-editor.org/rfc/rfc9111).
