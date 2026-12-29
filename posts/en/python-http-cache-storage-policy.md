---
title: "Decide Which HTTP Responses to Cache with Python"
category: "Programming"
date: "2026-12-29"
excerpt: "Build a conservative shared HTTP cache admission policy with Python and reproducible tests."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
sourceSlug: "cache-http-politica-almacenamiento-python"
---

A fast cache can become a liability if it retains information that should never have been stored. After [separating variants with Vary](/en/python-http-cache-vary), distinguish admission, freshness and reuse. This tutorial builds a conservative admission policy for a shared cache of public API responses.

## Goal and environment

You need Python 3.10 or later and a terminal. There are no dependencies or servers to install. The project consists of policy.py and test_policy.py. The function accepts metadata from an already received response and returns a decision with a reason. It neither stores bodies nor makes requests: it is a functional component to integrate before inserting an entry into a cache.

## Three separate decisions

Admission asks whether a response can be stored. Freshness asks how long it can be reused without contacting the origin. Validation asks whether an existing copy remains valid. An admitted response is not necessarily fresh. HTTP allows a no-cache response to be stored but requires validation before reuse; our implementation deliberately rejects it. No-store prohibits storage, while private restricts shared storage. Do not confuse these directives.

Our contract accepts only GET, status 200, an explicit public policy and positive max-age. Requests with credentials, cookies or ranges and responses with cookies or variants are rejected. This is not a general RFC 9111 implementation: it is a strict admission allowlist for a controlled service.

## Implementation

Save this as policy.py:

```python
from dataclasses import dataclass
import re

@dataclass(frozen=True)
class Decision:
    store: bool
    reason: str

def decide(method, status, request, response):
    req = {k.lower(): v for k, v in request.items()}
    res = {k.lower(): v for k, v in response.items()}
    if method != "GET" or status != 200:
        return Decision(False, "unsupported")
    if any(k in req for k in ("authorization", "cookie", "range")):
        return Decision(False, "sensitive-request")
    if any(k in res for k in ("set-cookie", "vary", "content-range")):
        return Decision(False, "unsupported-response")
    # Deliberately accept only a narrow, unambiguous policy.
    if req.get("cache-control") or req.get("pragma"):
        return Decision(False, "request-policy")
    raw = res.get("cache-control", "")
    parts = [p.strip().lower() for p in raw.split(",")]
    if len(parts) != 2 or parts.count("public") != 1:
        return Decision(False, "policy")
    age = next(p for p in parts if p != "public")
    if not re.fullmatch(r"max-age=[0-9]{1,9}", age):
        return Decision(False, "policy")
    if int(age.split("=")[1]) == 0:
        return Decision(False, "zero-lifetime")
    return Decision(True, "candidate")
```

Header name normalization handles different capitalization. The permitted directive set is deliberately narrow: unknown extensions, quoted values and duplicate directives result in rejection. The nine-digit limit avoids converting arbitrarily large integers. A candidate decision means eligibility, not permission to serve the response indefinitely.

## Reproducible tests

Save test_policy.py:

```python
import unittest
from policy import decide

class PolicyTests(unittest.TestCase):
    def test_public(self):
        self.assertTrue(decide("GET", 200, {},
            {"Cache-Control": "public, max-age=60"}).store)

    def test_rejections(self):
        good = {"Cache-Control": "public, max-age=60"}
        cases = [
            ("POST", 200, {}, good),
            ("GET", 206, {}, good),
            ("GET", 200, {"Cookie": "session=x"}, good),
            ("GET", 200, {"Authorization": "Bearer x"}, good),
            ("GET", 200, {}, {**good, "Set-Cookie": "id=x"}),
            ("GET", 200, {}, {**good, "Vary": "Accept-Language"}),
            ("GET", 200, {}, {"Cache-Control": "private, max-age=60"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=0"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=60, no-store"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=60, max-age=90"}),
        ]
        for method, status, req, res in cases:
            with self.subTest(req=req, res=res, status=status):
                self.assertFalse(decide(method, status, req, res).store)

if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v`. The expected result is two passing test methods, one containing ten subcases. No internet connection is required. Change max-age to zero in the positive case and check that the test fails, then restore the value. This demonstrates that the test catches a real regression.

## Integration and common mistakes

Call decide after receiving headers and before inserting the body. If store is false, deliver the response to the caller without retaining it in the shared cache. Otherwise also enforce a byte budget, a key containing the origin and full URL, and HTTP age calculation. Do not reset freshness when receiving a response that already has an Age header. See the [freshness chapter](/en/python-http-cache-freshness) for that calculation.

The example assumes validated headers without ambiguous duplicates. A dictionary can lose repeated header lines: the HTTP adapter must correctly combine Cache-Control and reject ambiguous input before invoking the function. Checking Authorization alone is also insufficient: APIs can personalize responses using other headers or URL parameters. Restrict this policy to explicitly approved public routes. Never log tokens or cookies when counting rejection reasons.

## Performance and limitations

Cost is linear in the size of the supplied headers. Bound that size at the transport layer. Rejection may increase origin traffic, but avoids assuming an unknown response is safe. Measure candidates, rejections by reason, actual hits and retained bytes separately. Do not confuse candidate counts with hit rates.

This policy does not support 304 responses, private caches, s-maxage, Expires, variants or heuristic storage. To support them, implement their rules explicitly and add tests before broadening the allowlist. The conclusion is simple: decide whether to store a response first, then determine how long to retain it and how to reuse it.

## References

- [RFC 9111, section 3: storage](https://www.rfc-editor.org/rfc/rfc9111.html#section-3)
- [RFC 9111, section 5.2: Cache-Control](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2)
- [Python unittest](https://docs.python.org/3/library/unittest.html)
