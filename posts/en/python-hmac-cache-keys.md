---
title: "HMAC Cache Keys in Python: Protect Predictable Identifiers and Rotate Secrets"
category: "Programming"
date: "2026-12-17"
excerpt: "Build keyed cache identifiers with HMAC, tenant isolation and secret rotation in Python."
published: true
sourceSlug: "claves-cache-python-hmac"
tags: ["Python", "Backend", "Tutorial"]
---

An unkeyed SHA-256 cache key lets someone observing the store test low-entropy candidates. If an identifier is a known email or predictable search, computing the same hash can confirm a guess. The [previous tutorial](/en/python-distributed-cache-keys) built stable keys; this time we add a secret using HMAC. The goal is not response encryption but making offline candidate verification harder for someone who only sees stored keys.

## Setup and contract

Use Python 3.11 or later and create keys.py and test_keys.py. No Redis server or external dependencies are required. Each key identifies a tenant and an already normalized catalog query. Tenant identity comes from an authorized session. Generate the secret using a cryptographic random generator and share it only with authorized processes that need to produce matching keys.

HMAC combines a secret key and a message using a hash function. Do not invent a construction by concatenating the secret and message. The standard library provides an interoperable implementation. Identical inputs and secrets produce identical outputs; changing the secret changes the key space.

## Implementation

Save this code in keys.py.

```python
import hmac
import json

def cache_key(secret: bytes, version: str, tenant: str, query: str) -> str:
    if not isinstance(secret, bytes) or len(secret) < 32:
        raise ValueError("secret must contain at least 32 bytes")
    if version not in ("v1", "v2"):
        raise ValueError("unknown version")
    for value in (tenant, query):
        if not isinstance(value, str) or not 1 <= len(value) <= 512:
            raise ValueError("invalid input")
    payload = json.dumps(
        ["catalog", version, tenant, query],
        ensure_ascii=True, separators=(",", ":")
    ).encode("ascii")
    return f"catalog:{version}:" + hmac.digest(secret, payload, "sha256").hex()
```

The JSON array preserves field boundaries without relying on delimiters that might appear inside the query. The version is included in both the message and prefix. The prefix identifies the active policy without exposing the secret. Length limits reduce per-request work but do not replace quotas.

To experiment, open Python in the project directory and run:

```python
import secrets
from keys import cache_key
secret = secrets.token_bytes(32)
a = cache_key(secret, "v1", "shop", "red")
print(a)
print(a == cache_key(secret, "v1", "shop", "red"))
print(a == cache_key(secret, "v1", "other", "red"))
```

Expect a catalog:v1: prefix followed by 64 hexadecimal characters, then True and False. Restarting the interpreter and generating a new secret changes the key. In production, load a persistent secret from a secret manager; do not generate one per request or commit it to source control.

## Reproducible tests

Save the following as test_keys.py and run python -m unittest -v.

```python
import unittest
from keys import cache_key

class KeyTests(unittest.TestCase):
    def setUp(self):
        self.secret = b"a" * 32  # test fixture only

    def test_repeat(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertEqual(a, cache_key(self.secret, "v1", "shop", "red"))
        self.assertRegex(a, r"^catalog:v1:[0-9a-f]{64}$")

    def test_isolation(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertNotEqual(a, cache_key(self.secret, "v1", "other", "red"))
        self.assertNotEqual(a, cache_key(self.secret, "v1", "shop", "blue"))

    def test_rotation(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertNotEqual(a, cache_key(b"b"*32, "v1", "shop", "red"))
        self.assertNotEqual(a, cache_key(self.secret, "v2", "shop", "red"))

    def test_invalid(self):
        for args in [(b"x", "v1", "shop", "red"),
                     (self.secret, "v3", "shop", "red"),
                     (self.secret, "v1", "", "red")]:
            with self.assertRaises(ValueError):
                cache_key(*args)

if __name__ == "__main__":
    unittest.main()
```

The four tests check determinism, tenant and query separation, rotation and rejection of invalid inputs. Repeated-byte secrets are test fixtures only: length does not guarantee entropy.

## Rotate without mixing versions

Distribute the new secret before activating v2. During a rolling deployment, each process writes only to its active version. A simple strategy is to accept cache misses during the transition and let v1 expire. There is no need to delete every key immediately. If the old secret was compromised, do not fall back to reads using it; revoke access and follow your incident response procedure.

A fallback migration must establish that old responses retain the correct permissions, schema and freshness. Do not copy an old entry with a fresh TTL without knowing its age. For a catalog cache, recomputing from the source is usually simpler. Control concurrency to avoid overloading the database during warmup.

## Security and performance

HMAC does not encrypt content or hide the fact that identical requests share a key. It also cannot protect against an attacker who has the secret or access to a key oracle. Avoid logging secrets, sensitive queries and private responses. Store access controls remain necessary. If a response depends on individual permissions, include the authorized context in the contract or avoid caching it.

Serialization and authentication take time proportional to message bytes. Output size is constant; entry cardinality is not. Measure latency and miss rates during rotation and bound store capacity. Collisions remain theoretically possible.

## Troubleshooting and conclusion

If two processes cannot share entries, check version, secret, normalization and encoding. Never print the secret for troubleshooting. Use test vectors with fictional secrets to establish interoperability. If ValueError occurs, check the input contract before accessing the cache.

HMAC provides a specific property over public hashing: offline candidate verification is harder without the secret. It does not replace authentication, expiration or tenant isolation. Adopt it when the threat model warrants it and document rotation from the start.

## References

- [Python hmac](https://docs.python.org/3/library/hmac.html)
- [Python secrets](https://docs.python.org/3/library/secrets.html)
- [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)
