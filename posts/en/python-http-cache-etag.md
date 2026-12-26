---
title: "Revalidate an HTTP Cache with ETags in Python"
category: "Programming"
date: "2026-12-26"
excerpt: "Build a conditional request client that retains a response body and avoids downloading it again when it has not changed."
published: true
sourceSlug: "cache-http-etag-python"
tags: ["Python", "Backend", "Tutorial"]
---

Imagine a service that polls a public catalog every minute. Even if the catalog changes only once an hour, downloading it in full every time consumes bandwidth. Polling less often saves requests, but also delays detecting changes. There is another tool: validate whether the representation we already have is still current.

In the [LRU warmup tutorial](/en/python-lru-cache-warmup), we measured origin calls. Today we will keep the polling frequency fixed and potentially reduce transferred bytes with ETags.

## Model and boundaries

Use Python 3.11 or later and create feed.py and test_feed.py. We will install no dependencies and make no external requests in the example. We simulate one public catalog, one fixed representation variant and an origin that permits retaining the responses. This is not a complete HTTP cache implementation.

A server can attach a version identifier, ETag, to a response. In the next GET request, the client sends that identifier in If-None-Match. If the server finds a match under HTTP rules, it can respond with 304 without transferring the body again. A new 200 response delivers the updated body and possibly another identifier. The client should treat the identifier as opaque: do not strip quotes or the weak W/ prefix.

## Implementation

Save feed.py:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Reply:
    status: int
    etag: str | None = None
    body: bytes | None = None

class PublicFeed:
    """Poll a public, fixed-variant feed with a cooperative origin."""
    def __init__(self, get):
        self.get = get
        self.saved = None

    def refresh(self):
        previous = self.saved
        sent = previous.etag if previous else None
        reply = self.get({"If-None-Match": sent} if sent else {})
        if reply.status == 304:
            if not sent or reply.etag not in (None, sent):
                raise ValueError("304 does not match a stored response")
            return previous.body
        if reply.status != 200 or reply.body is None:
            raise ValueError(f"Unexpected response: {reply.status}")
        self.saved = reply if reply.etag else None
        return reply.body
```

We inject the get function to test the logic without a network. The state retains the identifier and body together. We only send a condition when a stored response exists. On a 304, we retrieve the local bytes rather than bytes from the 304. This example deliberately rejects a different identifier on a 304; a complete HTTP cache has additional rules for selecting and updating metadata.

If a 200 arrives without an ETag, we return its body but discard the old version. An empty body is still valid, which is why we check whether body is None. We also reject unexpected statuses without replacing the saved state. We do not automatically return old content on an error.

## Test the flow

Save test_feed.py:

```python
import unittest
from feed import PublicFeed, Reply

class FakeOrigin:
    def __init__(self, *replies):
        self.replies = iter(replies)
        self.headers = []

    def __call__(self, headers):
        self.headers.append(dict(headers))
        return next(self.replies)

class FeedTests(unittest.TestCase):
    def test_unchanged_weak_tag(self):
        origin = FakeOrigin(Reply(200, 'W/"a"', b"one"), Reply(304))
        feed = PublicFeed(origin)
        self.assertEqual(feed.refresh(), b"one")
        self.assertEqual(feed.refresh(), b"one")
        self.assertEqual(origin.headers, [{}, {"If-None-Match": 'W/"a"'}])

    def test_changed(self):
        origin = FakeOrigin(Reply(200, '"a"', b"one"),
                            Reply(200, '"b"', b"two"), Reply(304, '"b"'))
        feed = PublicFeed(origin)
        self.assertEqual([feed.refresh() for _ in range(3)],
                         [b"one", b"two", b"two"])
        self.assertEqual(origin.headers[-1], {"If-None-Match": '"b"'})

    def test_untagged_empty(self):
        origin = FakeOrigin(Reply(200, '"a"', b"one"), Reply(200, body=b""),
                            Reply(200, '"b"', b"two"))
        feed = PublicFeed(origin)
        feed.refresh()
        self.assertEqual(feed.refresh(), b"")
        self.assertIsNone(feed.saved)
        self.assertEqual(feed.refresh(), b"two")
        self.assertEqual(origin.headers[-1], {})

    def test_unsolicited_304(self):
        with self.assertRaises(ValueError):
            PublicFeed(FakeOrigin(Reply(304))).refresh()

    def test_different_tag(self):
        feed = PublicFeed(FakeOrigin(Reply(200, '"a"', b"one"),
                                     Reply(304, '"b"')))
        feed.refresh()
        with self.assertRaises(ValueError):
            feed.refresh()

    def test_error_preserves_body(self):
        feed = PublicFeed(FakeOrigin(Reply(200, '"a"', b"one"),
                                     Reply(503), Reply(304, '"a"')))
        feed.refresh()
        with self.assertRaises(ValueError):
            feed.refresh()
        self.assertEqual(feed.refresh(), b"one")

if __name__ == "__main__":
    unittest.main()
```

Run:

```sh
python -m unittest -v
```

Six tests should pass, including preserving a weak identifier and handling a temporary error followed by successful validation.

| Request | Condition sent | Response | Body delivered to consumer |
| --- | --- | --- | --- |
| 1 | None | 200, tag a | one |
| 2 | a | 304 | one (local) |
| 3 | a | 200, tag b | two |

The table uses abbreviated tags; the code preserves the actual quotes. There are three origin requests, but only two responses with bodies. With a large catalog and infrequent changes, this can save transfer. Headers, network round trips and validation work still have a cost.

## Before using this in production

Connect get to an HTTP library that returns status, ETag and body bytes without treating 304 as a generic error. Use a timeout and bound response sizes. Define an explicit retry policy; do not automatically send unlimited additional requests when validation fails.

This client always validates: it does not implement freshness, Cache-Control, Vary, authorization, concurrency or complete header updates. Do not use it for private responses or resources with different variants. For a general cache, use an implementation that respects RFC 9111. If you choose to store something, respect origin directives; for example, do not retain a response marked no-store.

Measure 200 and 304 responses, received bytes, response times and errors. The 304 rate helps explain how many bodies you avoid downloading, but it does not replace measuring bandwidth or prove that the server performs fewer database queries.

Conditional validation complements [stale-while-revalidate caching](/en/python-stale-while-revalidate-cache), but it is not the same: here every refresh contacts the server and reuses previous bytes after confirmation.

## References

- [RFC 9110, If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)
- [RFC 9111, validating stored responses and updating metadata](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.3.4)
