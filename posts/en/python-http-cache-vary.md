---
title: "Separate HTTP Cache Variants with Vary in Python"
category: "Programming"
date: "2026-12-28"
excerpt: "Implement HTTP variant keys with Vary, LRU bounds and reproducible tests to avoid mixing languages and representations."
published: true
sourceSlug: "cache-http-vary-python"
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

A fresh response is not necessarily the right response. If a catalog returns English or Spanish depending on Accept-Language, storing by URL alone can deliver the wrong language even when expiration is calculated correctly. The [freshness chapter](/en/python-http-cache-freshness) explored when to reuse a response; this chapter explores which response to reuse.

## Goal and environment

We will build an educational variant store for public GET responses from a trusted origin. You need Python 3.11 or later and no dependencies. Create variants.py and test_variants.py in an empty directory. The exercise makes no network requests: it separates representation selection from networking and freshness policy.

## The selection contract

Vary identifies request fields that influenced representation selection. For example, Vary: Accept-Language distinguishes two responses for the same URL. Vary: Accept-Encoding can separate compressed and uncompressed representations. An asterisk prevents reuse through ordinary request-field matching.

Adding language to every key is not sufficient: resources can declare different selection policies. We retain the URL, a sorted list of selected fields and their original request values. An absent field is represented by None, distinct from a present but empty field. Field names are case-insensitive; values are preserved apart from surrounding whitespace. This is deliberately conservative and does not attempt to recognize every semantic equivalence in HTTP.

## Implementation

Save the following code in variants.py.

```python
from collections import OrderedDict
from dataclasses import dataclass

ALLOWED = frozenset(("accept-language", "accept-encoding"))

def normalize(headers):
    return {k.lower(): v.strip() for k, v in headers.items()}

@dataclass(frozen=True)
class Entry:
    body: bytes
    vary: tuple
    values: tuple

class Cache:
    def __init__(self, capacity=32):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self.entries = OrderedDict()

    def put(self, url, request, response, body):
        req, res = normalize(request), normalize(response)
        fields = tuple(sorted(set(
            x.strip().lower() for x in
            res.get("vary", "").split(",") if x.strip()
        )))
        # Only explicitly public responses from a trusted origin.
        if (res.get("cache-control", "").lower() != "public"
                or "set-cookie" in res
                or "authorization" in req or "cookie" in req
                or not set(fields).issubset(ALLOWED)):
            return False
        # Drop older variants if the selection policy changes.
        for key in list(self.entries):
            if key[0] == url and key[1] != fields:
                del self.entries[key]
        values = tuple(req.get(f) for f in fields)
        key = (url, fields, values)
        self.entries[key] = Entry(body, fields, values)
        self.entries.move_to_end(key)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)
        return True

    def get(self, url, request):
        req = normalize(request)
        if "authorization" in req or "cookie" in req:
            return None
        for key in reversed(self.entries):
            entry = self.entries[key]
            if key[0] == url and entry.values == tuple(
                req.get(f) for f in entry.vary
            ):
                self.entries.move_to_end(key)
                return entry.body
        return None
```

The ordered dictionary tracks usage order. When storing an entry, we remove older variants if the selection field list changes. This is a conservative design decision in this model, not a universal protocol requirement. Capacity limits entry count rather than bytes.

The get method searches from the most recent entry. If the URL and values match, it updates usage order and returns the bytes. None indicates a cache miss; an empty body remains a valid hit. The put method returns False when the response does not meet our restrictive policy.

## Reproducible tests

Save this file as test_variants.py.

```python
import unittest
from variants import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.c = Cache(2)
        self.h = {"Cache-Control": "public",
                  "Vary": "Accept-Language"}

    def test_languages(self):
        for lang in ("es", "en"):
            self.c.put("/catalog", {"Accept-Language": lang},
                       self.h, lang.encode())
        self.assertEqual(self.c.get("/catalog",
                         {"accept-language": "es"}), b"es")
        self.assertIsNone(self.c.get("/catalog",
                          {"accept-language": "fr"}))

    def test_missing(self):
        self.c.put("/", {}, self.h, b"default")
        self.assertIsNone(self.c.get("/", {"Accept-Language": ""}))

    def test_star(self):
        self.assertFalse(self.c.put("/", {},
                         dict(self.h, Vary="*"), b"x"))

    def test_private(self):
        self.assertFalse(self.c.put("/", {"Cookie": "sid=x"},
                                    self.h, b"x"))

    def test_policy_change(self):
        self.c.put("/", {}, self.h, b"old")
        self.c.put("/", {}, {"Cache-Control": "public"}, b"new")
        self.assertEqual(len(self.c.entries), 1)
        self.assertEqual(self.c.get("/", {}), b"new")

    def test_eviction(self):
        for url in ("/a", "/b", "/c"):
            self.c.put(url, {}, self.h, b"x")
        self.assertIsNone(self.c.get("/a", {}))

if __name__ == "__main__":
    unittest.main()
```

Run python -m unittest -v from the project directory. The expected result is six passing tests. The first demonstrates that one resource can retain two languages and that a third variant does not receive another representation. The second distinguishes absent and empty fields. The remaining tests cover the asterisk, credentials, policy changes and eviction.

## Integrating a real client

Before reusing a body, also check freshness and request directives. If it has expired, use the validator associated with that particular variant, as explained in the [ETag tutorial](/en/python-http-cache-etag). Do not share an ETag across representations. If the origin returns 304, retain the corresponding body and update metadata according to protocol rules. If it returns 200, evaluate storage policy again.

The URL must identify the origin and complete resource, including its query. Do not arbitrarily remove parameters. Relative paths in this exercise belong to one origin. In a multi-origin application, use a trusted absolute identity.

## Security, performance and limitations

The model rejects requests with Cookie or Authorization, responses with Set-Cookie and selection fields outside an allowlist. It accepts only the exact Cache-Control value public as a local demonstration policy. This does not replace complete HTTP directive processing or guarantee that the server classified content correctly. Do not use this class for personal information. The caller must bound body and header sizes, validate successful responses and avoid untrusted origins.

Lookup and policy changes cost O(n) for n entries; eviction of the oldest entry costs O(1). For larger workloads, an index by URL avoids scanning unrelated resources. Also bound variants per resource: an attacker could send many distinct values and displace useful entries. The model is not concurrency-safe and does not implement repeated header fields, complete negotiation, freshness, write invalidation or distributed storage.

## Conclusion

A cache key is part of the representation contract, not merely an optimization. Separate selection, authorization and freshness so a fast response remains correct. Read [RFC 9111, section 4.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1) and the [OrderedDict documentation](https://docs.python.org/3/library/collections.html#collections.OrderedDict) before extending the exercise.
