---
title: "Evaluate If-Modified-Since and ETags on an HTTP Server in Python"
category: "Programming"
date: "2027-01-01"
excerpt: "Implement the decision between HTTP 200 and 304 for a public resource, testing validator precedence with reproducible tests."
published: true
sourceSlug: "validadores-http-fecha-etag-python"
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

In the [ETag tutorial](/en/python-http-cache-etag), we built a client that retains a body and contacts the origin again with its version identifier. Now we will look at the other side of the connection: what should a server return when it receives both a date-based condition and an identifier-based condition?

An implementation treating both conditions as interchangeable could return 304 for a version that actually changed. This exercise isolates that decision and tests it before connecting it to a web framework.

## Scope of the example

You need Python 3.11 or later. Create conditional.py and test_conditional.py; there are no external dependencies. Assume a GET for an existing public resource that would otherwise return 200. Authorization, content negotiation and representation selection have already happened. We do not implement other preconditions, ranges or write methods.

Last-Modified indicates when the representation changed; a client can send that value back through If-Modified-Since. If the modification date is later than the supplied date, we need to return the representation. Otherwise, we can communicate that it has not changed with 304.

HTTP dates have second-level resolution. Two changes during the same second may share a date, so a version identifier can be more precise. When If-None-Match is present, it takes precedence over If-Modified-Since, even when no tag matches.

## Implementation

Save conditional.py:

```python
def weak_value(tag):
    return tag[2:] if tag.startswith("W/") else tag

def get_status(*, current_tag, modified, none_match=None, since=None):
    """For an existing public resource with an otherwise successful GET."""
    if none_match is not None:
        if none_match == "*":
            return 304
        # The adapter has parsed a list of valid entity tags.
        if current_tag is not None and any(
            weak_value(tag) == weak_value(current_tag)
            for tag in none_match
        ):
            return 304
        return 200
    # Both dates are validated integer UTC seconds, or None.
    if modified is not None and since is not None and modified <= since:
        return 304
    return 200
```

The function receives data already interpreted by an HTTP adapter: integer UTC seconds, valid tags including their quotes, and a list of tags for If-None-Match, or the wildcard. None represents absence; an invalid date is treated as absent. The wildcard matches because the resource exists, even if it has no ETag.

For GET, tag comparison is weak: ignore the W/ prefix but preserve the quotes and characters of the value. If no tag matches, return 200 directly. Crucially, do not fall through to the date comparison. Evaluate the date only when the tag condition is absent.

## Check the contract

Suppose the current version is v2 and it was last modified at second 200. Tags in the table are abbreviated.

| If-None-Match | If-Modified-Since | Status |
| --- | ---: | ---: |
| Absent | 199 | 200 |
| Absent | 200 | 304 |
| v1 | 200 | 200 |
| v2 | 199 | 304 |

The third case is the one I most want to test: although the date matches, the tag shows that the client has a different version. The fourth avoids resending a body when the tag matches even if the date condition alone would have requested an update.

Save test_conditional.py:

```python
import unittest
from conditional import get_status

class ConditionalTests(unittest.TestCase):
    def status(self, **overrides):
        args = dict(current_tag='"v2"', modified=200)
        args.update(overrides)
        return get_status(**args)

    def test_dates(self):
        self.assertEqual(self.status(since=199), 200)
        self.assertEqual(self.status(since=200), 304)
        self.assertEqual(self.status(since=201), 304)

    def test_precedence(self):
        self.assertEqual(self.status(none_match=['"v1"'], since=200), 200)
        self.assertEqual(self.status(none_match=['"v2"'], since=199), 304)

    def test_weak_match(self):
        self.assertEqual(self.status(none_match=['"v1"', 'W/"v2"']), 304)

    def test_wildcard(self):
        self.assertEqual(self.status(current_tag=None, none_match="*"), 304)

    def test_no_date(self):
        self.assertEqual(self.status(modified=None, since=200), 200)

    def test_unconditional(self):
        self.assertEqual(self.status(), 200)
        self.assertEqual(self.status(current_tag=None,
                                     none_match=['"v2"'], since=200), 200)

if __name__ == "__main__":
    unittest.main()
```

Run from the same directory:

```sh
python -m unittest -v
```

Six tests should pass. They cover equality and date boundaries, precedence, weak tags, wildcard, missing dates and an unconditional request.

## Integrate the decision carefully

The function does not directly parse request headers. In production, use an HTTP parser that follows date and tag-list syntax; simply splitting on commas can break a tag value. Handle malformed input according to the protocol and bound header size before processing it. Do not invent a modification date if the origin has none.

A 304 response must not carry the resource body. The framework must emit the required metadata so the client can update its stored entry. Generate validators for the selected representation, not another variant: remember [separation by Vary](/en/python-http-cache-vary). Obtain the version and body from one consistent state so a concurrent write cannot produce an incorrect combination.

Measure full responses and 304 responses, bytes sent and representation generation cost. Avoiding body transfer does not guarantee avoiding the work needed to detect changes. In a write API, conditions have other consequences; do not reuse this function for PUT or DELETE.

## References

- [RFC 9110, If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)
- [RFC 9110, If-Modified-Since](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.3)
- [RFC 9110, evaluation order](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.2.2)
