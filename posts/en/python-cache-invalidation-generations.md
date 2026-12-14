---
title: "Prevent Stale Cache Refills in Python with Generation Tokens"
category: "Programming"
date: "2026-12-14"
excerpt: "Protect cache invalidation from concurrent reads using generation tokens, bounded capacity and deterministic tests."
published: true
sourceSlug: "invalidacion-cache-python-generaciones"
tags: ["Python", "Backend", "Tutorial"]
---

Deleting a cache key is not always enough to invalidate it. Imagine a reader querying the database, another operation updating the record and deleting its cache entry, and finally the first reader finishing and storing the previous value again. Invalidation happened correctly, yet stale data returned.

In the [TTL cache cleanup tutorial](/en/python-ttl-cache-heap-cleanup), we used versions to prevent an old expiration record from deleting a newer write. Today we apply a related idea to the reverse problem: preventing an old load from publishing after invalidation.

## Contract and environment

You need Python 3.11 or later. Create a directory with two files: cache.py and test_cache.py. No external packages are required. The example is a local cache shared by threads, with capacity measured in keys, FIFO eviction and an explicit retry policy. It is not a distributed cache and does not implement TTL.

Each key has a generation token and a readiness flag. A reader reserves a generation before querying the origin. When it finishes, it can publish only if that generation still exists and nobody has published first. Invalidation removes the reservation along with the value. Recreating the key assigns another token.

The distinction between a reservation and an available value matters: None can be a valid result. We must not automatically interpret it as a miss.

## Complete implementation

Save this code in cache.py.

```python
from threading import Lock
from itertools import count

class Cache:
    def __init__(self, capacity=128):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("invalid capacity")
        self.capacity = capacity
        self.lock = Lock()
        self.seq = count()
        self.entries = {}

    def begin(self, key):
        with self.lock:
            if key not in self.entries:
                if len(self.entries) == self.capacity:
                    del self.entries[next(iter(self.entries))]
                self.entries[key] = (next(self.seq), False, None)
            return self.entries[key]

    def finish(self, key, token, value):
        with self.lock:
            entry = self.entries.get(key)
            if entry is None or entry[0] != token or entry[1]:
                return False
            self.entries[key] = (token, True, value)
            return True

    def invalidate(self, key):
        with self.lock:
            self.entries.pop(key, None)

    def get(self, key, load, attempts=3):
        for _ in range(attempts):
            token, ready, value = self.begin(key)
            if ready:
                return value
            value = load(key)
            if self.finish(key, token, value):
                return value
        raise RuntimeError("cache refill conflicted")
```

The lock protects only operations on the dictionary and counter. We do not hold it while load runs: a slow query should not prevent invalidating another key. The finish method checks and writes inside the same critical section. Separating these operations would allow another invalidation to occur between them.

The counter generates unique identifiers throughout the instance's lifetime. We do not use a per-key counter that resets when a key is deleted. That would introduce the ABA problem: a key disappears and reappears with the same identifier, making an old operation look current.

Capacity includes pending reservations. If there are too many keys, we evict the earliest inserted one. This bounds the number of entries, although it does not bound their byte size or the number of concurrent calls to the origin. An evicted load loses its right to publish.

## Reproduce the race without relying on scheduling

Open a Python console in the project directory and run:

```python
from cache import Cache
c = Cache()
token, ready, value = c.begin("product:1")
c.invalidate("product:1")
print(c.finish("product:1", token, "old"))
print(c.get("product:1", lambda key: "new"))
```

The expected output is False and new on separate lines. The first operation represents a query that started before invalidation. We do not need a real thread to demonstrate the problematic ordering: we explicitly control the operations.

If two readers share a generation, both may query the origin, but only the first publisher wins. The other checks the cache again. This does not replace [single-flight](/en/python-asyncio-singleflight-cache-stampede), which reduces duplicate loads; these are different guarantees.

## Reproducible tests

Save the following as test_cache.py.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def test_invalidation(self):
        c = Cache()
        token, _, _ = c.begin("a")
        c.invalidate("a")
        self.assertFalse(c.finish("a", token, "old"))
        self.assertEqual(c.get("a", lambda k: "new"), "new")

    def test_recreated_key(self):
        c = Cache(1)
        old, _, _ = c.begin("a")
        c.begin("b")
        new, _, _ = c.begin("a")
        self.assertNotEqual(old, new)
        self.assertFalse(c.finish("a", old, 1))
        self.assertTrue(c.finish("a", new, 2))

    def test_none(self):
        c = Cache()
        self.assertIsNone(c.get("a", lambda k: None))
        self.assertIsNone(c.get("a", lambda k: self.fail("loaded")))

    def test_retry(self):
        c = Cache()
        calls = []
        def load(key):
            calls.append(key)
            if len(calls) == 1:
                c.invalidate(key)
                return "old"
            return "new"
        self.assertEqual(c.get("a", load), "new")
        self.assertEqual(len(calls), 2)

    def test_failure(self):
        c = Cache()
        def load(key):
            raise OSError("origin unavailable")
        with self.assertRaises(OSError):
            c.get("a", load)
        self.assertEqual(c.get("a", lambda k: 42), 42)

    def test_competing_refills(self):
        c = Cache()
        token, _, _ = c.begin("a")
        self.assertTrue(c.finish("a", token, 1))
        self.assertFalse(c.finish("a", token, 2))
        self.assertEqual(c.get("a", lambda k: 3), 1)
```

Run python -m unittest -v. Six passing tests are expected. The recreation test forces eviction and demonstrates that an old token is not reused. The retry test simulates invalidation during loading. The failure test checks that an origin error propagates instead of becoming an available value.

## Integrating with a database

In a service that modifies products, commit the write transaction first and then invalidate the corresponding key. If you invalidate before committing, a reader may retrieve the previous data and publish it under a new generation. If the transaction fails, do not present the update as successful.

Even with this ordering, there is a window between commit and invalidation. A lagging read replica can also return older data after invalidation. Tokens protect the local ordering of cache operations; they do not prove the freshness of an external query. For stronger guarantees, consider persistent record versions, primary reads or an appropriate transactional protocol.

## Performance and security

Dictionary operations normally have constant average cost. FIFO eviction avoids sorting every key. The lock serializes short critical sections, but contention can increase latency. Average complexity is not a substitute for measurement.

Limit calls to the origin with concurrency budgets and deadlines. The default three attempts bound conflict retries, not query duration. A load with side effects should not be retried this way. Include authorization scope in cache keys and avoid storing secrets in them. For mutable values, agree on a copying or immutability policy to prevent external modifications.

Across processes, each instance maintains independent generations. Distributed invalidation requires additional coordination; a lost message can leave a remote cache stale. We also do not guarantee that a read completed before invalidation cannot reach the client afterward. The specific guarantee is preventing late publication by invalidated generations.

## Conclusion

Invalidation is a protocol, not just deletion. Separating load reservation from publication allows us to check that a result still belongs to a valid generation. Combine this technique with capacity limits, deterministic tests and a consistency policy appropriate for the origin.

References: [threading.Lock](https://docs.python.org/3/library/threading.html#lock-objects), [itertools.count](https://docs.python.org/3/library/itertools.html#itertools.count), [unittest](https://docs.python.org/3/library/unittest.html).
