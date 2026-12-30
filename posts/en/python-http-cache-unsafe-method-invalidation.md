---
title: "Invalidate HTTP Cache Entries After Writes in Python"
category: "Programming"
date: "2026-12-30"
excerpt: "Invalidate HTTP variants after successful writes and prevent stale in-flight reads from refilling the cache using generations."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
sourceSlug: "invalidacion-cache-http-metodos-inseguros-python"
---

A response can be fresh according to its TTL and still be outdated after a write. In the [HTTP admission chapter](/en/python-http-cache-storage-policy), we decided what to store. Now we will decide when to remove it.

## Goal and environment

Use Python 3.10 or later, with no dependencies. Create cache.py and test_cache.py. We will build a local component that invalidates every variant of a URL after observing a successful response to an unsafe method. It is not a complete HTTP proxy.

## What unsafe means

In HTTP, safe describes method semantics, not cryptographic protection. GET, HEAD, OPTIONS and TRACE are safe; PUT and DELETE are idempotent but unsafe. A successful write can change the representation that a subsequent GET should receive.

RFC 9111 section 4.4 requires invalidating the target URI upon receiving a non-error response to an unsafe method. A 2xx or 3xx response qualifies. A redirect does not prove that a database changed: conservative invalidation avoids reusing questionable data.

## Implementation

Each entry has an absolute URL and a previously calculated variant. A global generation acts as a barrier against reads started before invalidation. Save this as cache.py.

```python
from threading import Lock

class Cache:
    def __init__(self):
        self.lock = Lock()
        self.entries = {}
        self.epoch = 0

    def begin(self):
        with self.lock:
            return self.epoch

    def store(self, url, variant, body, epoch):
        with self.lock:
            if epoch != self.epoch:
                return False
            self.entries[(url, variant)] = body
            return True

    def get(self, url, variant):
        with self.lock:
            return self.entries.get((url, variant))

    def after_write(self, method, url, status):
        if method.upper() in {"GET", "HEAD", "OPTIONS", "TRACE"}:
            return
        if not 200 <= status < 400:
            return
        with self.lock:
            self.epoch += 1
            for key in list(self.entries):
                if key[0] == url:
                    del self.entries[key]
```

Before fetching from the origin, capture begin(). After receiving a response eligible for storage, call store with that generation. If a write occurred while the fetch was in flight, store returns False. The caller can repeat the read if it needs a post-write representation. The barrier does not guarantee that a response already delivered to a client is current.

Invalidation and storage use the same lock. Otherwise a write could occur between checking the generation and inserting the entry. Do not hold the lock during network requests: that would prevent other clients from making progress.

## Reproducible tests

Save the following as test_cache.py.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.c = Cache()
        self.url = "https://example.com/items/1"
        self.other = "https://example.com/items/2"
        for url in (self.url, self.other):
            for lang in ("es", "en"):
                self.c.store(url, lang, b"old", self.c.begin())

    def test_write(self):
        self.c.after_write("PUT", self.url, 204)
        self.assertIsNone(self.c.get(self.url, "es"))
        self.assertIsNone(self.c.get(self.url, "en"))
        self.assertEqual(self.c.get(self.other, "es"), b"old")

    def test_failed_write(self):
        self.c.after_write("DELETE", self.url, 500)
        self.assertEqual(self.c.get(self.url, "es"), b"old")

    def test_safe_method(self):
        self.c.after_write("GET", self.url, 200)
        self.assertEqual(self.c.get(self.url, "en"), b"old")

    def test_late_fill(self):
        epoch = self.c.begin()
        self.c.after_write("PATCH", self.url, 200)
        self.assertFalse(self.c.store(self.url, "es", b"old", epoch))
        self.assertTrue(self.c.store(self.url, "es", b"new", self.c.begin()))

if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v`. The expected result is four passing tests. The first verifies that both language variants disappear without removing another URL. The second and third distinguish errors and safe methods. The last reproduces a late read without timers or a real network.

## Integration and errors

The component must observe the actual origin response status and request method, not a status supplied by the client. If a write times out, its outcome may be unknown: an application requiring consistency can invalidate conservatively and query the operation status. Do not retry arbitrary writes without considering idempotency.

Use exactly the same resource identity for reads and writes. Do not indiscriminately remove query parameters: they can identify different resources. Updating a product may also affect a product listing; the application must explicitly model that dependency.

## Security and performance

Do not let an external response invalidate resources from another origin. RFC 9111 allows considering Location and Content-Location subject to origin restrictions; this example deliberately does not process them. It also does not check private responses or Cache-Control: integrate the admission policy from the previous chapter before calling store.

Dictionary lookup is efficient, but invalidation scans every entry: O(n). An index of variants by URL reduces this to O(k), where k is the number of variants of that resource. The global generation avoids keeping an unlimited registry of per-URL versions, at the cost of rejecting some concurrent reads of unrelated resources. Add memory limits and expiration before using this component in a real service.

Across processes, a local lock is insufficient. You need a shared invalidation strategy and coordinated version barrier; a lost message can leave stale data behind. Do not confuse eventual consistency with a read-after-write guarantee.

## Conclusion

Invalidation belongs to the write contract, not just periodic cleanup. Separate admission, freshness and removal following changes. Pay particular attention to reads that complete after a write.

## References

- [RFC 9111, section 4.4](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.4)
- [RFC 9110, safe methods](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.1)
- [Python threading](https://docs.python.org/3/library/threading.html)
