---
title: "Distributed Cache Keys in Python: Stable Encoding and Namespaces"
category: "Programming"
date: "2026-12-16"
excerpt: "Build deterministic multi-tenant cache keys with JSON, SHA-256 and reproducible tests."
published: true
sourceSlug: "claves-cache-distribuida-python"
tags: ["Python", "Backend", "Tutorial"]
---

A local cache can use a tuple as its key. When two processes share an external cache, they need a representation independent of the memory or process that produced it. This tutorial builds a deterministic key function for a multi-tenant catalog without installing Redis or third-party packages. The result can identify entries in a key-value store.

## Contract and setup

Use Python 3.11 or later. Create a directory with two files: cache_keys.py and test_cache_keys.py. The catalog accepts a tenant identifier, a resource and string filters. Filter order is irrelevant; values are significant. Tenant identity must come from an authenticated, authorized session, not an arbitrary client header. Authentication is outside this example.

The [previous tutorial](/en/python-cache-keys-filters) normalized filters for a local cache. Here we solve a different problem: stable serialization of an already normalized identity. Do not use hash() for this purpose: Python randomizes string hashes across processes by default. Joining fields with unescaped colons is also unsafe because field boundaries can become ambiguous.

## Implementation

Save the following code as cache_keys.py.

```python
import hashlib
import json

def cache_key(tenant: str, resource: str, filters: dict[str, str]) -> str:
    for value in (tenant, resource):
        if not isinstance(value, str) or not 1 <= len(value) <= 128:
            raise ValueError("invalid scope")
    if not isinstance(filters, dict) or len(filters) > 32:
        raise ValueError("invalid filters")
    for k, v in filters.items():
        if not isinstance(k, str) or not isinstance(v, str):
            raise ValueError("filters must be strings")
        if not 1 <= len(k) <= 128 or len(v) > 512:
            raise ValueError("filter too large")
    payload = json.dumps(
        [tenant, resource, filters],
        sort_keys=True, ensure_ascii=True, separators=(",", ":")
    ).encode("ascii")
    return "catalog:v1:" + hashlib.sha256(payload).hexdigest()

if __name__ == "__main__":
    print(cache_key("shop-a", "products", {"locale": "es", "page": "1"}))
```

The outer list preserves tenant and resource positions; sort_keys orders dictionary keys. Explicit separators remove whitespace variation, and ensure_ascii fixes Unicode escaping. SHA-256 produces a fixed-length hexadecimal identifier. The prefix identifies the contract and version, not the tenant.

Run python cache_keys.py twice in separate processes. Expect the same 75-character string. Change shop-a to shop-b and expect a different result. No server is required to check this property.

## Reproducible tests

Save the following as test_cache_keys.py and run python -m unittest -v.

```python
import unittest
from cache_keys import cache_key

class KeyTests(unittest.TestCase):
    def test_order(self):
        self.assertEqual(cache_key("a", "p", {"x":"1","y":"2"}),
                         cache_key("a", "p", {"y":"2","x":"1"}))
    def test_scope(self):
        self.assertNotEqual(cache_key("a", "p", {}), cache_key("b", "p", {}))
        self.assertNotEqual(cache_key("a", "p", {}), cache_key("a", "q", {}))
    def test_boundaries(self):
        self.assertNotEqual(cache_key("a:b", "c", {}), cache_key("a", "b:c", {}))
    def test_invalid(self):
        for filters in ({"x": 1}, {"x": "a"*513}):
            with self.assertRaises(ValueError):
                cache_key("a", "p", filters)
    def test_format(self):
        self.assertRegex(cache_key("a", "p", {}), r"^catalog:v1:[0-9a-f]{64}$")

if __name__ == "__main__":
    unittest.main()
```

The five tests cover equivalence, tenant and resource separation, field boundaries, invalid inputs and output format. To check cross-process stability, also run python cache_keys.py with PYTHONHASHSEED=1 and PYTHONHASHSEED=2 in a shell supporting that syntax; the outputs should match.

## Security and evolution

A hash does not encrypt data or replace authorization. Do not store private responses under a shared key when they depend on individual permissions. Include user identity or policy version where necessary, or avoid caching those responses. Low-entropy filters can be guessed; never include passwords or tokens. Restrict store access and avoid logging sensitive data.

Size limits reduce work per request but cannot prevent an attacker from generating many distinct keys. Combine quotas, rate limits, capacity limits and TTL. Sorting n filters takes O(n log n) comparisons; serialization and hashing require work proportional to the bytes processed, in addition to string comparison costs. Measure before optimizing.

When the contract changes, use a v2 prefix. During a rolling deployment, old and new processes will not share incompatible entries. This temporarily increases cache misses; allow old keys to expire with a reasonable TTL. Do not indiscriminately flush a shared cache.

## Limitations and conclusion

This format is deterministic for the restricted types in the example. It is not a universal cross-language canonical JSON standard. If another service writes keys, agree on a byte-level specification and test vectors. Visually equivalent Unicode may have different representations; normalize only when business semantics allow it. Hash collisions have a nonzero probability, although extremely small for this use.

A stable key solves identity, not freshness. Combine it with a [monotonic TTL](/en/python-ttl-cache-monotonic) for local caches and an appropriate expiration policy in the distributed store.

## References

- [Python json](https://docs.python.org/3/library/json.html)
- [Python hashlib](https://docs.python.org/3/library/hashlib.html)
- [Python data model](https://docs.python.org/3/reference/datamodel.html#object.__hash__)
