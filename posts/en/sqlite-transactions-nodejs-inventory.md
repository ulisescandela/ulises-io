---
title: "SQL Transactions with Node.js and SQLite: Prevent Negative Inventory"
category: "Programming"
date: "2026-11-28"
excerpt: "Build an inventory reservation workflow using BEGIN IMMEDIATE, COMMIT, ROLLBACK, SQL constraints and tests that catch partial writes."
published: true
tags: ["Node.js", "SQLite", "SQL", "Databases", "Tutorial"]
sourceSlug: "transacciones-sqlite-nodejs-inventario"
---

Imagine a shop with five units of a product. A customer requests two. The backend decrements inventory and then attempts to create an order. The second operation fails because the order reference already exists. If each statement commits independently, there are now three available units and no new order explaining where the other two went.

The solution is a fundamental database concept that remains relevant whether you use an ORM or build distributed services: a transaction. In chapter six of Backend Engineering from Scratch, we'll implement a small SQLite reservation workflow and deliberately trigger controlled failures to understand how state is protected.

## 1. The business invariant

Inventory must remain a non-negative integer, and every successful reservation must be represented by an order. In simple terms, the sum of available and reserved units should remain constant while there are no replenishments or cancellations.

A successful HTTP response alone cannot guarantee that rule. The database must also prevent a partially completed operation from leaving inconsistent data.

| Action | Inventory | Orders |
|---|---:|---:|
| Initial state | 5 | 0 |
| Reserve 2 successfully | 3 | 1 |
| Reject reservation of 4 | 3 | 1 |
| Reject duplicate reference for 1 | 3 | 1 |
| Final reservation of 3 | 0 | 2 |

The third and fourth steps are especially interesting. The third rejects before creating an order; the fourth must undo a change that already took place inside the transaction.

## 2. Understand ACID rather than memorizing initials

Atomicity means that a transaction's changes are committed as a unit. If a reservation requires two writes, neither should be left applied independently. Consistency means that rules expressed through constraints and application logic remain valid. This isn't magic: a database cannot guess every business rule.

Isolation defines how concurrent transactions interact. Two buyers should not treat the same available inventory as if they have exclusive access to it. Durability concerns preserving committed operations according to the storage system's guarantees and configuration. An in-memory exercise demonstrates invariants and atomicity, not survival after a power loss.

SQLite uses transactions even for individual database operations; an explicit transaction lets us group statements. The relevant commands are BEGIN, COMMIT and ROLLBACK. BEGIN IMMEDIATE attempts to acquire write access at the start, rather than waiting for a later update.

## 3. Prepare the environment

Use Node.js 24 with its built-in node:sqlite module. Create a transaction-demo directory and a file named demo.cjs. You don't need real customers, a web server or a payment account. Reservation is a local operation, and we'll verify results using assert.

Copy the complete program:


```javascript
const { DatabaseSync } = require('node:sqlite');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  PRAGMA foreign_keys = ON;
  CREATE TABLE products (
    id INTEGER PRIMARY KEY, stock INTEGER NOT NULL CHECK(stock >= 0)
  );
  CREATE TABLE orders (
    id INTEGER PRIMARY KEY, product_id INTEGER REFERENCES products(id) NOT NULL,
    quantity INTEGER NOT NULL CHECK(quantity > 0),
    reference TEXT NOT NULL UNIQUE
  );
  INSERT INTO products VALUES (1, 5);
`);
const decrement = db.prepare(`
  UPDATE products SET stock = stock - ?
  WHERE id = ? AND stock >= ?
`);
const addOrder = db.prepare(`
  INSERT INTO orders(product_id, quantity, reference) VALUES (?,?,?)
`);
function reserve(productId, quantity, reference) {
  if (!Number.isSafeInteger(quantity) || quantity < 1)
    throw new Error('Invalid quantity');
  db.exec('BEGIN IMMEDIATE');
  try {
    const result = decrement.run(quantity, productId, quantity);
    if (result.changes !== 1) throw new Error('Unavailable');
    const order = addOrder.run(productId, quantity, reference);
    db.exec('COMMIT');
    return Number(order.lastInsertRowid);
  } catch (error) {
    db.exec('ROLLBACK');
    throw error;
  }
}
const stock = () => db.prepare('SELECT stock FROM products WHERE id = 1').get().stock;
const orderCount = () => db.prepare('SELECT COUNT(*) AS n FROM orders').get().n;
assert.equal(reserve(1, 2, 'order-1'), 1);
assert.equal(stock(), 3);
assert.throws(() => reserve(1, 4, 'order-2'), /Unavailable/);
assert.equal(stock(), 3);
assert.throws(() => reserve(1, 1, 'order-1'), /UNIQUE/);
assert.equal(stock(), 3);
assert.equal(orderCount(), 1);
assert.equal(reserve(1, 3, 'order-3'), 2);
assert.equal(stock(), 0);
assert.equal(orderCount(), 2);
console.log({ stock: stock(), orders: orderCount() });
db.close();
```


Run node demo.cjs. The expected output contains stock: 0 and orders: 2. If an invariant fails, assert interrupts execution and reports the unmet expectation.

## 4. Why the conditional UPDATE matters

A naive approach would SELECT stock, store it in a JavaScript variable and subtract the quantity through a later UPDATE. With multiple connections, the read might no longer represent current state when the write happens. Checking in JavaScript and writing afterwards is not, by itself, a sufficient guarantee.

Our UPDATE puts the availability check in its own condition: it changes the row only when stock is at least the requested quantity. The affected-row count tells us whether the reservation was possible. If the product does not exist or stock is insufficient, we raise an error and roll back.

The CHECK constraint complements the conditional update. It guards against other statements trying to introduce a negative number. Database invariants provide a second defense when another module or process writes to the same table.

## 5. Trigger an error between the two writes

Look at the reservation with the repeated order-1 reference. First, the stock is sufficient and the database performs the decrement inside the transaction. The INSERT then violates UNIQUE. The catch block executes ROLLBACK, restoring the previous stock without adding another order.

This distinguishes a meaningful transaction test from one that only verifies the happy path. In a real system the second write may fail because of a constraint, an application error or storage trouble; the contract must account for what happens to preceding changes.

BEGIN sits outside the try block because a failed transaction start leaves no transaction of our own to roll back. In a larger application, consider rollback errors carefully and preserve the original failure for diagnosis.

## 6. Concurrency and SQLite

A SQLite database can support multiple readers but only one writer at a time. BEGIN IMMEDIATE helps make the point at which write access is requested explicit. With multiple connections, SQLite can return SQLITE_BUSY if the resource is occupied. Configure bounded waits, controlled retries for appropriate operations and metrics for contention.

Don't place a remote HTTP call or a long await between BEGIN and COMMIT. Doing so extends the locking window and introduces a system that does not participate in the transaction. Keep local transactions short and design external actions around explicit retries and reconciliation.

A genuine concurrency test requires multiple connections to the same temporary file. Our exercise uses one in-memory connection: it verifies rollback and stock rules, not every production race. An additional test could start two processes attempting to reserve the last unit, inspect their results and verify final state. Never run this test against a real shop's database.

## 7. Apply the pattern elsewhere

The same ideas appear when reserving seats, consuming SaaS credits, transferring quantities between records or creating an object alongside its audit entry. First decide which modifications belong to one logical unit; then verify that all of them actually participate in the transaction.

A distributed service architecture does not automatically provide a SQLite transaction that encompasses network calls. A payment provider may complete an operation while your local database is unavailable. Design business states and reconciliation instead of promising atomicity the architecture cannot supply.

## Conclusion

A transaction protects state when a business operation requires several inseparable writes. Conditional SQL, database constraints and tests that deliberately fail the second write are complementary mechanisms. The objective is not to make the successful path work once; it's to preserve the business invariant even when something goes wrong.

## References

- [SQLite Transaction Control](https://www.sqlite.org/lang_transaction.html)
- [Node.js SQLite](https://nodejs.org/api/sqlite.html)
