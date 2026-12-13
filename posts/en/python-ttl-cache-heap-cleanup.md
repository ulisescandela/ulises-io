---
title: "Clean Up Expired TTL Cache Entries in Python with a Heap"
category: "Programming"
date: "2026-12-13"
excerpt: "Reclaim expired TTL cache entries with a min-heap, versioning and compaction."
published: true
sourceSlug: "limpieza-cache-ttl-python-heap"
tags: ["Python", "Backend", "Tutorial"]
---

A TTL cache can retain expired entries if nobody requests their keys again. This matters when users access different objects every day: the reported size does not necessarily represent fresh data. In [cache metrics](/en/python-cache-metrics), we distinguished expiration from eviction. Here we will build an expiration index that reclaims space without scanning the entire dictionary on every read.

## Environment and design

You need Python 3.11 or later, with no external dependencies. Create cache.py and test_cache.py in an empty directory. The contract is synchronous and single-threaded: put stores a value with a positive TTL, get returns a fresh value or raises KeyError, and purge removes expired entries and returns their count. If cleanup cannot free enough space, put rejects the insertion. We will not implement LRU: the capacity policy is deliberately explicit.

A dictionary provides direct key lookup but does not order expiration times. A min-heap places the earliest deadline at its root. We can inspect that root and stop when it is still fresh. Each heap record contains a deadline, version and key. Versions are unique even when two writes share a deadline, so Python never needs to compare heterogeneous keys to break ties.

## Implementation

Save this code as cache.py.

```python
from heapq import heappush, heappop, heapify
from itertools import count
from math import isfinite
from time import monotonic

class Cache:
    def __init__(self, capacity, clock=monotonic):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("invalid capacity")
        self.capacity = capacity
        self.clock = clock
        self.data = {}
        self.heap = []
        self.seq = count()

    def purge(self):
        now = self.clock()
        removed = 0
        while self.heap and self.heap[0][0] <= now:
            deadline, version, key = heappop(self.heap)
            entry = self.data.get(key)
            if entry is not None and entry[1:] == (deadline, version):
                del self.data[key]
                removed += 1
        return removed

    def put(self, key, value, ttl):
        if not isfinite(ttl) or ttl <= 0:
            raise ValueError("invalid TTL")
        self.purge()
        if key not in self.data and len(self.data) >= self.capacity:
            raise OverflowError("cache full")
        deadline = self.clock() + ttl
        if not isfinite(deadline):
            raise ValueError("invalid deadline")
        version = next(self.seq)
        self.data[key] = (value, deadline, version)
        heappush(self.heap, (deadline, version, key))
        if len(self.heap) > 2 * self.capacity:
            self.heap = [(d, v, k) for k, (_, d, v) in self.data.items()]
            heapify(self.heap)

    def get(self, key):
        self.purge()
        return self.data[key][0]
```

A monotonic clock avoids dependence on system wall-clock adjustments. Every write creates a new version. We do not search for the previous version inside the heap: that would require a linear search. Instead, the old record remains until it reaches the root. When popping it, we check that its version and deadline match the dictionary. If they do not, we ignore the obsolete record.

This technique is known as lazy deletion. It has a cost: if one key is updated repeatedly, the heap can grow even though the dictionary contains only one entry. That is why we rebuild the index when it exceeds twice the capacity. heapify constructs a heap from current entries in linear time. The limit controls the number of references, not the byte size of values.

## Step-by-step example

Open Python in the project directory and run:

```python
from cache import Cache
now = [0]
c = Cache(2, lambda: now[0])
c.put("a", "old", 5)
c.put("a", "new", 10)
now[0] = 5
print(c.get("a"))
now[0] = 10
print(c.purge())
print(len(c.data))
```

The expected output is new, 1 and 0, each on its own line. At five seconds we remove the old record without deleting the new one. At ten seconds the current version expires. The boundary is inclusive: an entry whose deadline equals the clock is no longer valid. The simulated clock avoids waiting and makes the example reproducible.

## Tests

Save the following as test_cache.py.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.c = Cache(2, lambda: self.now)

    def test_boundary(self):
        self.c.put("a", None, 5)
        self.assertIsNone(self.c.get("a"))
        self.now = 5
        self.assertEqual(self.c.purge(), 1)
        with self.assertRaises(KeyError):
            self.c.get("a")

    def test_replacement(self):
        self.c.put("a", 1, 5)
        self.c.put("a", 2, 10)
        self.now = 5
        self.assertEqual(self.c.get("a"), 2)

    def test_capacity(self):
        self.c.put("a", 1, 1)
        self.c.put("b", 2, 10)
        with self.assertRaises(OverflowError):
            self.c.put("c", 3, 10)
        self.now = 1
        self.c.put("c", 3, 10)
        self.assertEqual(self.c.get("c"), 3)

    def test_compaction(self):
        for i in range(100):
            self.c.put("a", i, 10)
        self.assertLessEqual(len(self.c.heap), 4)
        self.assertEqual(self.c.get("a"), 99)
```

Run `python -m unittest -v`. Four passing tests are expected. The first distinguishes None from a missing entry; the second protects newer versions from deletion; the third checks that expiration frees capacity; the fourth forces index rebuilds. Avoid sleep when testing time boundaries: operating-system scheduling introduces variability.

## Performance and decisions

With n records, inspecting the root costs O(1), while insertion and removal cost O(log n). A cleanup that removes k records costs O(k log n); rebuilding costs O(n). Do not promise constant request latency: if thousands of entries expire together, a single read can pay for the entire cleanup. To reduce that spike, spread expirations with [jitter](/en/python-cache-ttl-jitter), or design periodic maintenance. If you bound the work performed by purge, get must also check its own key's deadline to avoid serving expired data.

For a small cache, periodically scanning the dictionary may be simpler. A heap becomes attractive when there are many entries and few expire in each interval. Measure both approaches with the same distribution of writes and expirations before choosing. Asymptotic complexity is not a real benchmark.

## Security and limitations

Include the authorization scope in keys when caching private data. Do not accept arbitrary client-provided TTLs; enforce size and write-rate limits. The example retains references to old keys until cleanup or compaction, so do not use secrets as keys. It does not guarantee secure memory erasure. The injected clock must be monotonic and finite. Do not share this instance across threads without synchronization, or across processes expecting automatic coherence. A maintenance task can call purge periodically under the same synchronization policy, but this example creates no background tasks.

## Conclusion

Separating storage from the time index enables efficient expiration cleanup while retaining a clear capacity policy. Versioning prevents old expiration records from deleting newer writes; compaction limits index growth. Test these two invariants before adding concurrency or persistence.

References: [heapq](https://docs.python.org/3/library/heapq.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic), [unittest](https://docs.python.org/3/library/unittest.html).
