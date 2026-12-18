---
title: "Bound Cache Memory with a Byte Budget in Python"
category: "Programming"
date: "2026-12-18"
excerpt: "Implement a byte-budgeted LRU cache with replacement accounting and reproducible tests."
published: true
sourceSlug: "cache-python-limite-bytes"
tags: ["Python", "Backend", "Tutorial"]
---

A cache limited to one hundred entries can hold a hundred tiny responses or a hundred huge documents. Key count does not describe data cost. After building [distributed cache keys](/en/python-distributed-cache-keys), we will control another dimension: the size of retained content.

## Goal and setup

Use Python 3.11 or later. Create a directory containing cache.py and test_cache.py. No packages are required. The cache accepts string keys and serialized byte responses; it returns None on a miss. A positive budget limits the sum of UTF-8 key bytes and response bytes. This is not an exact process memory limit: objects, dictionaries and the allocator consume memory too.

## Eviction policy

LRU means removing the least recently used entry first. OrderedDict lets us move a key to the end on access and remove the first entry when space runs out. A large entry may evict several small ones. If an entry cannot fit on its own, reject it without destroying existing content. When replacing a key, subtract its previous cost first. This preserves the previous value when a replacement is oversized; callers must invalidate it separately if it is no longer valid.

## Implementation

Save the complete implementation as cache.py.

```python
from collections import OrderedDict

class ByteCache:
    def __init__(self, budget: int):
        if type(budget) is not int or budget < 1:
            raise ValueError("invalid budget")
        self.budget = budget
        self.used = 0
        self.items = OrderedDict()

    def get(self, key: str):
        if key not in self.items:
            return None
        self.items.move_to_end(key)
        return self.items[key]

    def put(self, key: str, value: bytes) -> bool:
        if not isinstance(key, str) or type(value) is not bytes:
            raise TypeError("expected str and bytes")
        size = len(key.encode("utf-8")) + len(value)
        if size > self.budget or size == 0:
            return False
        if key in self.items:
            old = self.items.pop(key)
            self.used -= len(key.encode("utf-8")) + len(old)
        while self.used + size > self.budget:
            k, v = self.items.popitem(last=False)
            self.used -= len(k.encode("utf-8")) + len(v)
        self.items[key] = value
        self.used += size
        return True
```

The used counter tracks admitted sizes. Each successful insertion preserves the invariant `used <= budget`. Count encoded bytes rather than Unicode characters. Values are immutable, so callers cannot grow them after insertion. Zero-cost entries are rejected to avoid an ambiguous policy. The dictionary is internal by contract: do not mutate it externally.

## Example

Open Python in the project directory and run:

```python
from cache import ByteCache
c = ByteCache(6)
c.put("a", b"12")
c.put("b", b"34")
c.get("a")
c.put("c", b"56")
print(c.get("b"), c.used)
```

The expected output is None 6. Reading a changed the recency order; b was evicted to make room for c. An empty byte value differs from None, so check the result of get explicitly.

## Tests

Save test_cache.py and run python -m unittest -v.

```python
import unittest
from cache import ByteCache

class CacheTests(unittest.TestCase):
    def test_lru(self):
        c = ByteCache(6)
        c.put("a", b"12")
        c.put("b", b"34")
        c.get("a")
        c.put("c", b"56")
        self.assertIsNone(c.get("b"))
        self.assertEqual(c.used, 6)

    def test_replace(self):
        c = ByteCache(6)
        c.put("a", b"123")
        c.put("a", b"1")
        self.assertEqual(c.used, 2)

    def test_oversize(self):
        c = ByteCache(3)
        c.put("a", b"12")
        self.assertFalse(c.put("a", b"123"))
        self.assertEqual(c.get("a"), b"12")

    def test_unicode(self):
        c = ByteCache(3)
        self.assertTrue(c.put("é", b"x"))
        self.assertEqual(c.used, 3)

if __name__ == "__main__":
    unittest.main()
```

These tests cover eviction, replacement, non-destructive rejection and Unicode encoding. Expect four passing tests. Add randomized tests that compare used with the actual sum of sizes after every operation.

## Performance and security

Dictionary operations have constant average cost, but encoding a key takes time proportional to its length. An insertion evicting k entries requires k removals. The byte budget alone does not control object count or temporary serialization memory. In production, also limit key length, response size before downloading and entry count. Do not accept arbitrary user keys without authorization and tenant quotas. One tenant could otherwise evict everyone else's data.

This implementation is single-threaded; compound operations are not atomic. If sharing an instance, protect both get and put with the same lock, without performing network calls under that lock. TTL is not included: freshness policy is independent of capacity policy. Measure actual process memory and eviction rates before tuning the budget. For very large values, consider bypassing the cache or using external storage.

## Troubleshooting and conclusion

If used looks correct but resident memory grows, inspect external references, temporary objects and allocator overhead. If hit rate falls, measure the size distribution and prevent a single response from monopolizing capacity. A byte budget controls retained content, not total memory. Combine it with entry limits, expiration and metrics.

## References

- [Python OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict)
- [Python bytes](https://docs.python.org/3/library/stdtypes.html#bytes)
- [Python threading](https://docs.python.org/3/library/threading.html)
