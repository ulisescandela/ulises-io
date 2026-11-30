---
title: "REST API Idempotency: Prevent Duplicate Orders with Node.js and SQLite"
category: "Programming"
date: "2026-11-29"
excerpt: "Learn why timeouts do not imply failed operations. Implement idempotency keys, request fingerprints and atomic persistence to prevent duplicate orders."
published: true
tags: ["Node.js", "SQLite", "Backend", "Architecture", "Tutorial"]
sourceSlug: "idempotencia-api-rest-nodejs-sqlite"
---

A customer clicks Buy. The backend creates an order and commits the transaction, but the connection drops before the response reaches the customer. The client cannot tell whether the order exists. If retrying the exact request creates another order, we now have two business operations despite the customer intending only one.

This situation occurs in shops, booking platforms and SaaS products. The question isn't how to guarantee that networks never fail; it is how to make systems behave correctly when they do. In chapter seven of Backend Engineering from Scratch, we'll examine idempotency for a local order-creation operation.

## 1. What idempotent means

An operation is idempotent with respect to its intended effect when repeating it has the same effect as performing it once. Setting a task's completed status to true repeatedly leaves the same final state. Incrementing a counter by one instead produces a different result each time.

RFC 9110 defines HTTP method semantics, including GET, PUT and DELETE as idempotent in their intended effects. This doesn't imply identical HTTP responses: an initial DELETE might succeed and a subsequent one report the resource missing. POST is not defined as idempotent, but an application contract can provide that property for a particular operation.

## 2. Give the client's intent an identity

The client generates a random key before submitting the operation. If the response is lost, it uses exactly the same key when retrying. If it intends to create a second legitimate order, it generates a different key. The server retains a result associated with that identity.

| Situation | Expected behavior |
|---|---|
| First request with key A | Create order and store result |
| Repeat A with identical data | Retrieve original result |
| Repeat A with different data | Reject with a conflict |
| New key B | Evaluate a new operation |

This key does not identify the user. It needs an explicit scope: in our model, (owner_id, key). Applications sharing one idempotency table between endpoints should also include the operation type. One user's key must not allow another user's private response to be retrieved.

## 3. Build the runnable project

Use Node.js 24 with its built-in node:sqlite module. Create an idempotency-demo directory and a file named demo.cjs. There are no external dependencies or payment providers: this example creates orders within the same SQLite database. The goal is to demonstrate how an operation's identity can be stored atomically.

Copy the entire file.


```javascript
const { DatabaseSync } = require('node:sqlite');
const { createHash } = require('node:crypto');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE orders (
    id INTEGER PRIMARY KEY, owner_id INTEGER NOT NULL,
    sku TEXT NOT NULL, quantity INTEGER NOT NULL
  );
  CREATE TABLE requests (
    owner_id INTEGER NOT NULL, key TEXT NOT NULL,
    fingerprint TEXT NOT NULL, response TEXT NOT NULL,
    PRIMARY KEY(owner_id, key)
  );
`);
const lookup = db.prepare('SELECT * FROM requests WHERE owner_id = ? AND key = ?');
function createOrder(ownerId, key, body) {
  if (typeof key !== 'string' || !/^[a-zA-Z0-9_-]{16,100}$/.test(key) ||
      typeof body?.sku !== 'string' || !/^[a-zA-Z0-9_-]{1,40}$/.test(body.sku) ||
      !Number.isInteger(body.quantity) || body.quantity < 1 || body.quantity > 100)
    throw new Error('Invalid request');
  const { sku, quantity } = body;
  const fingerprint = createHash('sha256')
    .update(JSON.stringify([sku, quantity])).digest('hex');

  db.exec('BEGIN IMMEDIATE');
  try {
    const previous = lookup.get(ownerId, key);
    if (previous) {
      if (previous.fingerprint !== fingerprint)
        throw Object.assign(new Error('Key reused with different data'), { status: 409 });
      const response = JSON.parse(previous.response);
      db.exec('COMMIT');
      return response;
    }
    const result = db.prepare('INSERT INTO orders(owner_id,sku,quantity) VALUES (?,?,?)')
      .run(ownerId, sku, quantity);
    const response = { status: 201, body: { id: Number(result.lastInsertRowid), sku, quantity } };
    db.prepare('INSERT INTO requests VALUES (?,?,?,?)')
      .run(ownerId, key, fingerprint, JSON.stringify(response));
    db.exec('COMMIT');
    return response;
  } catch (error) {
    db.exec('ROLLBACK');
    throw error;
  }
}
const count = () => db.prepare('SELECT COUNT(*) AS n FROM orders').get().n;
const key = 'request-example-0001';
const body = { sku: 'BOOK', quantity: 2 };
const first = createOrder(1, key, body);
const replay = createOrder(1, key, { quantity: 2, sku: 'BOOK' });
assert.deepEqual(first, replay);
assert.equal(count(), 1);
assert.throws(() => createOrder(1, key, { ...body, quantity: 3 }),
  error => error.status === 409);
assert.equal(count(), 1);
createOrder(2, key, body);
assert.equal(count(), 2);
console.log({ first, replay, orders: count() });
db.close();
```


Run node demo.cjs. The first result and replay contain the same order ID. Reusing the key with a different quantity is rejected. When a second owner uses the same key string, an independent order is created. The final order count is two.

## 4. Detect key reuse with a different intent

Storing only a key is insufficient. Suppose a frontend bug reuses an old key to request ten units rather than two. Returning the old result without identifying the conflict could hide a consequential error.

We therefore fingerprint the validated semantic fields. The input becomes an ordered array containing SKU and quantity before calculating SHA-256, so JSON property ordering doesn't change the fingerprint. We're neither encrypting nor signing an order; this is a stable representation for detecting changed data.

In a real system, include every field that affects the operation, relevant route parameters and contract version where appropriate. Don't blindly serialize arbitrary objects: normalize values that the API considers equivalent and reject unexpected inputs if they could have meaning.

## 5. The database is the source of truth

A conceptual server might check whether a key exists, create an order and store its response. If those three operations commit independently, concurrent requests can both create an order before recording the key.

We use BEGIN IMMEDIATE, lookup, insertion and response storage inside one transaction. The [SQL transactions chapter](/en/sqlite-transactions-nodejs-inventory) explained why multiple writes can belong to one unit. Here it means the order and its idempotency record belong together.

If the process stops before COMMIT, the writes should not remain independently committed. If it commits but the HTTP response is lost, the next attempt retrieves the saved result. The composite primary key enforces uniqueness at the database level.

The lab uses a single in-memory connection. To evaluate persistence, switch to a new database file and adapt initialization so it doesn't overwrite existing data. To test actual races, use multiple connections to a temporary file and handle SQLITE_BUSY with bounded retries. A JavaScript Map alone is insufficient when several processes serve requests.

## 6. Integrate with HTTP

To integrate the function into an API, define an Idempotency-Key header requirement for POST /orders. The client can create the value with crypto.randomUUID() and retain it throughout the retry cycle. The server resolves ownerId from the verified session, validates the body and key, calls createOrder and returns the status and body supplied by the function.

If the function raises a conflict with status 409, tell the client that the key was already used with a different intent. Don't automatically replace that key to resolve the conflict; it might create an unwanted order. A temporary service failure may allow a retry with the same key if that policy is documented.

Our contract replays the original 201 even though the repeated request does not create a new row. Another API could choose a different status and explicitly label the response as a replay. The precise choice matters less than clear, testable semantics.

## 7. The difficult case: external services

A SQLite transaction does not encompass a request sent to another provider. Suppose you contact a payment service and lose the connection before receiving a response. A local key cannot prove whether a charge occurred. If the provider supports idempotency, use a stable identity for the remote operation and reconcile its state before initiating a different one. Design explicit business states and reconciliation.

You also need a retention policy: deleting a key and accepting the same request later may recreate an order. Define how long retries are guaranteed, how old requests are handled and what sensitive data can be retained. A result table should not become an indefinite copy of all customer information.

## Conclusion

A timeout means a response was not received on time, not that the operation was reversed. Giving an intent a separate identity from the network request makes retries manageable. With explicit scope, input fingerprints and a local transaction, repeated order requests need not multiply their business effects.

## References

- [RFC 9110, HTTP Semantics, section 9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)
- [SQLite Transaction Control](https://www.sqlite.org/lang_transaction.html)
- [Node.js SQLite](https://nodejs.org/api/sqlite.html)
- [Node.js crypto](https://nodejs.org/api/crypto.html)
