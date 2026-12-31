---
title: "Honor only-if-cached in an HTTP Cache with Python"
category: "Programming"
date: "2026-12-31"
excerpt: "Implement cache-only HTTP reads, 504 responses and tests that prove the origin is never contacted."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
sourceSlug: "cache-http-only-if-cached-python"
---

A cache is not always allowed to contact its origin server. Imagine a client that needs to display locally available information without triggering an expensive request. If no reusable representation exists, it would rather receive an explicit error. HTTP provides the request directive `only-if-cached` to express that intent.

In the [previous chapter](/en/python-http-cache-unsafe-method-invalidation), we covered invalidation after writes. Now we will control the read path when a client does not want an origin request.

## Goal and environment

Build a local component using Python 3.10 or later, without external dependencies. You should be familiar with functions, classes and dictionaries. Create a directory containing two files: `cache.py` and `test_cache.py`. The goal is not to implement a complete proxy but to separate reuse decisions from network access and prove that the origin is never called when prohibited.

## The read contract

[RFC 9111, section 5.2.1.7](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.1.7) describes this directive. A cache honoring it should return a stored response compatible with the request constraints or a 504 status. Our example adopts that policy strictly. A 504 does not necessarily mean an actual timeout occurred: here it communicates that the request cannot be satisfied from the cache.

An existing entry is not necessarily usable. It may have expired, belong to another variant or require validation. Our model is deliberately conservative: it never serves expired entries, even when other HTTP policies might permit doing so.

| Situation | Cache only | Normal read |
|---|---|---|
| Compatible fresh entry | Local response | Local response |
| Missing or expired entry | 504 | Contact origin |
| Validation required | 504 | Contact origin |

The validation flag represents a decision made earlier by the HTTP layer, for example when processing a no-cache directive. We will not implement header parsing or content negotiation. The key must identify a representation that has already been selected safely.

## Implementation

Save this code in cache.py.

```python
from dataclasses import dataclass
from time import monotonic
from collections import OrderedDict
from typing import Callable

@dataclass(frozen=True)
class Response:
    status: int
    body: bytes

class Cache:
    def __init__(self, capacity=32, clock=monotonic):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self.clock = clock
        self.entries = OrderedDict()

    def put(self, key, response, ttl):
        if response.status != 200 or not 0 < ttl <= 3600:
            return
        self.entries[key] = (response, self.clock() + ttl)
        self.entries.move_to_end(key)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)

    def get(self, key, *, only_if_cached=False,
            require_validation=False,
            origin: Callable[[], Response]):
        entry = self.entries.get(key)
        if entry:
            response, expires = entry
            if self.clock() >= expires:
                del self.entries[key]
            elif not require_validation:
                self.entries.move_to_end(key)
                return response
        if only_if_cached:
            return Response(504, b"")
        return origin()
```

The class stores immutable responses and their expiration timestamps. A monotonic clock prevents wall-clock adjustments from artificially extending the lifetime of an entry. Injecting the clock also lets us test the exact boundary without waiting for real seconds to pass.

Capacity limits the number of entries. OrderedDict lets us move an accessed entry to the end and evict the least recently used one. The write policy accepts only 200 responses with a positive TTL of at most one hour. This is a local example constraint, not a general HTTP rule. The caller of put must first decide whether a response is eligible for storage.

The order of conditions in get matters. First check whether a fresh response exists and can be reused. Then check the restriction on origin access. Only after that do we call the origin function. Reversing the last two operations could start an external request before discovering that it was forbidden.

The origin function is a required parameter even for restricted reads. This keeps the interface consistent and allows tests to use a counter. Passing the function as an argument does not execute it. A normal cache miss returns the origin result without storing it; admission must happen explicitly after evaluating its headers.

## Reproducible tests

Save the following in test_cache.py.

```python
import unittest
from cache import Cache, Response

class CacheTests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, lambda: self.now)
        self.calls = 0
        self.ok = Response(200, b"hello")

    def origin(self):
        self.calls += 1
        return self.ok

    def test_hit(self):
        self.cache.put("a", self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin), self.ok)
        self.assertEqual(self.calls, 0)

    def test_miss(self):
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_expiry(self):
        self.cache.put("a", self.ok, 5)
        self.now = 5
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_validation(self):
        self.cache.put("a", self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                         require_validation=True, origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_normal_miss(self):
        self.assertEqual(self.cache.get("a", origin=self.origin), self.ok)
        self.assertEqual(self.calls, 1)

    def test_eviction(self):
        for key in ("a", "b", "c"):
            self.cache.put(key, self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v` from the directory. The expected result is six passing tests. No Internet access is needed. The calls counter is essential: checking only the 504 status would not detect an origin request made before returning the error.

The expiration test sets the clock precisely at the boundary. The validation test shows that even a fresh entry is insufficient when the client requires origin validation. The eviction test demonstrates that absence may result from memory pressure rather than a first visit.

## Integration and common errors

In a real service, parse HTTP directives before invoking the component. Directive names are case-insensitive. Use a parser that respects HTTP grammar rather than naively splitting arbitrary headers on commas. If a request requires validation and prohibits contacting the origin, do not discard either restriction just to return a successful response.

Do not turn the synthetic 504 into a negative cache entry: a later normal request might retrieve the representation successfully. Do not automatically retry against the origin when the client policy forbids it. If the origin fails during a normal read, let the upper layer handle the exception according to its error policy.

## Security and performance

A key shared across users can expose private data even when expiration logic is correct. Before storing or looking up an entry, enforce authorization, admission and variant selection rules. Do not let a restricted request bypass these checks. This example assumes trusted keys and authorized public responses.

Dictionary operations and LRU updates have constant average cost. Capacity does not bound bytes: a huge response can still consume substantial memory. In production, enforce size limits as well. This component does not synchronize threads or processes; if shared among workers, protect compound operations and coordinate invalidation. A distributed cache may require an explicit policy on whether contacting another node counts as permitted access.

Track hits, normal misses and restricted misses separately. An increase in local 504 responses may indicate a cold cache or insufficient capacity, not an origin outage. Avoid including sensitive keys in logs.

## Conclusion

Separating response selection from permission to contact the origin makes behavior predictable. A cache must not confuse missing data with authorization to fetch it. This small component lets you test that boundary without networking or waiting.

References: [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic), [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [unittest](https://docs.python.org/3/library/unittest.html).
