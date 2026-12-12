---
title: "Measure Cache Effectiveness in Python: Hits, Misses and Evictions"
category: "Programming"
date: "2026-12-12"
excerpt: "Instrument a TTL cache and calculate windowed hit ratios to diagnose capacity, expiration and upstream failures."
published: true
sourceSlug: "metricas-cache-python"
tags: ["Python", "Backend", "Tutorial"]
---

A cache is not automatically a performance improvement. If most keys are requested only once, it may consume memory without saving work. If entries expire too quickly, upstream requests may increase despite sufficient capacity. And when the upstream service fails, a high hit ratio can hide serious problems for users who need fresh data.

We will build an instrumented local cache to distinguish these cases. The goal is not to implement a metrics server, but to understand which events to measure and how to interpret changes between two points in time.

## Environment and contract

You need Python 3.11 or later. Create cache.py and test_cache.py in the same directory. No external packages are required. The example is synchronous and intended for one thread. For the underlying storage policy, see [bounded TTL caching](/en/python-ttl-cache-monotonic) and [TTL jitter](/en/python-cache-ttl-jitter).

A hit means a fresh value exists. A cache miss means an upstream lookup is needed, even if that lookup subsequently fails. An observed expiration means a read encountered an expired entry. An eviction means an entry was removed to free capacity. Do not confuse a cache miss with an exception.

## Implementation

Save the following code as cache.py.

```python
from collections import Counter, OrderedDict
from time import monotonic

class Cache:
    def __init__(self, capacity, ttl, clock=monotonic):
        if capacity < 1 or ttl <= 0:
            raise ValueError("positive capacity and TTL required")
        self.capacity, self.ttl, self.clock = capacity, ttl, clock
        self.data = OrderedDict()
        self.counts = Counter()

    def get(self, key, load):
        now = self.clock()
        if key in self.data:
            value, deadline = self.data[key]
            if now < deadline:
                self.data.move_to_end(key)
                self.counts["hit"] += 1
                return value
            del self.data[key]
            self.counts["expired"] += 1
        self.counts["miss"] += 1
        self.counts["load"] += 1
        try:
            value = load(key)
        except Exception:
            self.counts["load_error"] += 1
            raise
        if len(self.data) >= self.capacity:
            self.data.popitem(last=False)
            self.counts["eviction"] += 1
        self.data[key] = (value, self.clock() + self.ttl)
        return value

    def snapshot(self):
        c = dict(self.counts)
        return {**c, "size": len(self.data)}

def hit_ratio(before, after):
    hits = after.get("hit", 0) - before.get("hit", 0)
    misses = after.get("miss", 0) - before.get("miss", 0)
    if min(hits, misses) < 0:
        raise ValueError("counter reset")
    return hits / (hits + misses) if hits + misses else None

if __name__ == "__main__":
    cache = Cache(2, 60)
    before = cache.snapshot()
    for key in ("a", "a", "b", "c", "a"):
        cache.get(key, str.upper)
    print(cache.snapshot())
    print(hit_ratio(before, cache.snapshot()))
```

The ordered dictionary keeps entries from least to most recently used. Each hit moves its key to the end. When space is needed, we remove the first entry. Expiration is calculated after loading the value, so a slow lookup does not itself consume the freshness window. An injectable clock lets us test the exact boundary without waiting ten seconds.

Counter stores only event names defined by the program. The snapshot method returns a copy and adds the current size. It exposes neither customer keys nor values. Counters are cumulative, whereas size is an instantaneous measurement. Subtracting two sizes is not equivalent to counting evictions: insertions and removals can cancel each other out.

The example accepts None as a legitimate value because it checks key membership rather than value truthiness. If None represents absence in your domain, consider an explicit [negative caching policy](/en/negative-caching-python).

## Running and interpreting the result

Run `python cache.py`. Expect one hit, four misses, four loads, two evictions and a size of two. The expected ratio is 0.2. The first request for a loads it; the second reuses it. b fills the remaining space, c evicts a, and the final request for a loads it again, evicting b.

The ratio is hits divided by hits plus misses. To diagnose a recent change, take two snapshots and use their differences. If you had 900 hits and 100 misses since startup, followed by 10 hits and 90 misses in the last minute, the historical ratio is about 83%, but the minute's ratio is 10%. The latter detects recent degradation much more effectively.

A window without requests returns None, not zero. Zero would imply requests occurred but none hit. If counters decrease, the function rejects the window because a restart may have occurred. A restart without a visible decrease cannot be detected this way: in production also retain process identity or use a time-series system that handles resets.

## Reproducible tests

Save the following as test_cache.py.

```python
import unittest
from cache import Cache, hit_ratio

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, 10, lambda: self.now)

    def test_hit_and_expiration(self):
        self.cache.get("a", str.upper)
        self.cache.get("a", lambda _: self.fail("unexpected load"))
        self.now = 10
        self.cache.get("a", str.upper)
        c = self.cache.snapshot()
        self.assertEqual((c["hit"], c["miss"], c["expired"]), (1, 2, 1))

    def test_eviction(self):
        for key in ("a", "b", "a", "c"):
            self.cache.get(key, str.upper)
        self.assertNotIn("b", self.cache.data)
        self.assertEqual(self.cache.snapshot()["eviction"], 1)

    def test_failure(self):
        def fail(_):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            self.cache.get("a", fail)
        self.assertEqual(self.cache.snapshot()["load_error"], 1)
        self.assertEqual(self.cache.snapshot()["size"], 0)

    def test_window(self):
        self.assertIsNone(hit_ratio({}, {}))
        self.assertEqual(hit_ratio({"hit": 9}, {"hit": 10, "miss": 1}), .5)
        with self.assertRaises(ValueError):
            hit_ratio({"hit": 9}, {"hit": 1})
```

Run `python -m unittest -v`. Four passing tests are expected. The first checks expiration exactly at the deadline; the second demonstrates that a read changes eviction order. The third ensures an exception is not turned into a cached value. The last distinguishes an empty window from a real ratio and detects decreasing counters.

## Diagnosis and decisions

If evictions dominate and hits are rare, examine key distribution before increasing capacity. A stream of unique keys does not necessarily benefit from more memory. If observed expirations dominate, review TTL against freshness requirements. If loads fail, investigate the upstream service and its limits; increasing TTL does not repair a broken dependency.

The expired metric does not count every expired entry: a key that is never requested again may remain until eviction. Size therefore includes expired entries still present. An eviction may also remove an expired entry. If you need to measure reclaimable memory, introduce periodic cleanup with its own counter.

Measure upstream latency and end-to-end service latency as well. A 99% hit ratio does not guarantee good p99 latency: the remaining one percent can be very slow. Do not average ratios across processes without weighting by requests. First sum hit and miss increments across instances, then calculate the global proportion.

## Security, performance and limitations

Do not use keys, user identifiers, tokens or arbitrary URLs as metric labels. This can expose information and multiply observability memory consumption. Event names should belong to a small, stable set. Protect diagnostic endpoints and avoid returning cached content.

Dictionary operations and ordering updates take constant time on average. Entry count is bounded, but the byte size of each value is not. Validate object sizes and use appropriate memory limits if data comes from clients. In production also validate that TTL is finite and capacity is a positive integer; this exercise assumes valid internal configuration.

The example does not synchronize threads or coordinate processes. In an asynchronous service, multiple requests can load the same key; see [single-flight](/en/python-asyncio-singleflight-cache-stampede). In that design, distinguish requests that miss the cache from physical upstream loads: their counts may differ. Do not hold a global lock during a network operation.

## Conclusion

Instrumenting before optimizing helps distinguish capacity, freshness and availability problems. Start with counters for hits, misses, loads, errors and evictions; calculate windowed ratios and correlate them with latency and traffic. Change one policy at a time and compare equivalent windows.

Primary references: [collections.Counter and OrderedDict](https://docs.python.org/3/library/collections.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic) and [unittest](https://docs.python.org/3/library/unittest.html).
