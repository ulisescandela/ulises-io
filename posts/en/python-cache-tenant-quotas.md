---
title: "Per-Tenant Cache Quotas in Python"
category: "Programming"
date: "2026-12-22"
excerpt: "Build an LRU cache with global and per-tenant limits, isolation and reproducible tests."
published: true
sourceSlug: "cache-python-cuotas-tenant"
tags: ["Python", "Backend", "Tutorial"]
---

A cache shared by several customers can have an excellent hit rate while still hurting a small customer. One organization scanning thousands of distinct keys can evict useful results. In the [previous chapter](/en/python-cost-aware-cache-admission), we explored retrieval cost. Today we separate global capacity from per-customer capacity.

## Goal and setup

We will build a synchronous cache with two limits: total capacity and a maximum quota per tenant. Use Python 3.11 or later. Create a directory containing cache.py and test_cache.py. No Redis or external packages are required. A tenant represents an authenticated organization, not an arbitrary identifier supplied by a browser.

A quota is a ceiling, not a reservation. With a global capacity of four and a quota of two, one customer can retain at most two results. Three customers can still compete for four slots. We do not promise two guaranteed slots to each customer. This distinction matters when designing service contracts.

## Design and implementation

We use two ordered indexes: a global index of tenant-key pairs and a per-tenant index of keys. Both run from least recently used to most recently used. An entry belongs to both indexes or neither. On a hit, move it to the end of both. On a miss, load the result before evicting anything. If the tenant has reached its quota, remove its oldest entry; if global capacity is still exhausted, remove the oldest entry in the entire cache.

Save this as cache.py:

```python
from collections import OrderedDict

class TenantCache:
    def __init__(self, capacity, quota):
        if not 1 <= quota <= capacity:
            raise ValueError("invalid limits")
        self.capacity = capacity
        self.quota = quota
        self.data = OrderedDict()
        self.tenants = {}

    def _remove(self, pair):
        tenant, key = pair
        del self.data[pair]
        bucket = self.tenants[tenant]
        del bucket[key]
        if not bucket:
            del self.tenants[tenant]

    def get(self, tenant, key, load):
        pair = (tenant, key)
        if pair in self.data:
            self.data.move_to_end(pair)
            self.tenants[tenant].move_to_end(key)
            return self.data[pair]
        value = load(tenant, key)
        bucket = self.tenants.get(tenant)
        if bucket is not None and len(bucket) >= self.quota:
            self._remove((tenant, next(iter(bucket))))
        if len(self.data) >= self.capacity:
            self._remove(next(iter(self.data)))
        self.data[pair] = value
        self.tenants.setdefault(tenant, OrderedDict())[key] = None
        return value
```

The private removal method keeps both indexes synchronized. When the last entry for an organization disappears, remove its index too. Otherwise, a stream of distinct customers could leave unbounded metadata even with a bounded primary cache. Composite keys prevent two results with identical local identifiers from being confused. None is a valid cached value because we check membership rather than truthiness.

## Example and execution

Open Python in the project directory. Import TenantCache from cache. Create an instance with capacity four and quota two. Call get with tenant a and keys x, y, z, using lambda t,k:k as the loader. The expected result is that only y and z remain for a. Add two keys for tenant b. The cache is now full. If b requests another key, an entry belonging to b is evicted first, not one belonging to a. If a third tenant c arrives, the global policy may evict an entry from a or b according to recency.

## Reproducible tests

Save this as test_cache.py:

```python
import unittest
from cache import TenantCache

class Tests(unittest.TestCase):
    def test_isolation(self):
        c = TenantCache(4, 2)
        self.assertEqual(c.get("a", "x", lambda t,k:t), "a")
        self.assertEqual(c.get("b", "x", lambda t,k:t), "b")

    def test_quota(self):
        c = TenantCache(4, 2)
        for k in "xyz":
            c.get("a", k, lambda t,k:k)
        self.assertEqual(list(c.data), [("a","y"), ("a","z")])

    def test_global(self):
        c = TenantCache(2, 2)
        for t in "abc":
            c.get(t, "x", lambda t,k:t)
        self.assertNotIn("a", c.tenants)
        self.assertEqual(len(c.data), 2)

    def test_recency(self):
        c = TenantCache(4, 2)
        for k in "xyxz":
            c.get("a", k, lambda t,k:k)
        self.assertNotIn(("a","y"), c.data)

    def test_failure(self):
        c = TenantCache(1, 1)
        c.get("a", "x", lambda t,k:None)
        def fail(t,k):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            c.get("b", "x", fail)
        self.assertIn(("a","x"), c.data)
```

Run python -m unittest -v. Expect five passing tests. The isolation test checks that identical local keys do not cross organizations. The quota test forces a local eviction. The global test also checks that empty indexes disappear. The recency test distinguishes FIFO from LRU. The failure test verifies that an origin exception does not destroy a valid entry.

## Performance and security

Each index operation has average constant cost for bounded-size keys. A load can evict at most one entry under these fixed limits: if local eviction frees space, global eviction is unnecessary. The indexes duplicate key references, not values. Space is proportional to capacity, but this is not a byte limit. Large objects require an additional memory budget.

Derive tenant identity from a validated session. Check authorization before accessing the cache and include relevant filters and permissions in the key. Do not log private values. A storage quota does not limit origin calls: an attacker can generate misses continuously. Combine it with request and concurrency limits. This example is synchronous and not thread-safe; it also lacks TTL and invalidation. Do not share it across threads without designing synchronization and load coordination.

## Evaluating the policy

Replay the same request sequence against global LRU and quota-based LRU. Measure hits and loads per tenant as well as aggregate totals. An aggregate improvement can hide a regression for a small customer. Avoid unbounded customer identifiers as metric labels; aggregate by cohorts or use controlled traces. A quota that is too low wastes capacity when few customers are active. A quota that is too high offers little protection from cache pollution. If you need guaranteed reservations, use partitions or an explicit allocation policy; this example does not provide that guarantee.

## Conclusion

Global limits protect the process, while local limits reduce concentration of entries. Keeping these decisions separate lets you tune policy without confusing key isolation with resource fairness.

Official references: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) and [unittest](https://docs.python.org/3/library/unittest.html).
