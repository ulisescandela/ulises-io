---
title: "Cursor Pagination with Node.js and SQLite: From LIMIT and OFFSET to Indexes"
category: "Programming"
date: "2026-11-27"
excerpt: "Build stable cursor pagination, validate page parameters, use composite indexes and inspect SQLite query plans in a runnable Node.js example."
published: true
tags: ["Node.js", "SQLite", "Backend", "Databases", "Tutorial"]
sourceSlug: "paginacion-cursor-sqlite-nodejs"
---

When an API stores ten tasks, returning them all seems reasonable. When it stores millions, that same operation can consume unnecessary memory, bandwidth and CPU time. Pagination limits how many records a request returns. But the chosen method also determines what happens when the dataset changes between requests.

In chapter five of Backend Engineering from Scratch, we'll continue the private-task data model introduced in the [authentication tutorial](/en/secure-rest-api-authentication-nodejs-sqlite). This is a standalone lab: we'll study the database query and its contract before wiring it into an HTTP server.

## 1. OFFSET: start with a simple approach

Suppose one user's tasks have these IDs in ascending order:

| Initial position | ID |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 5 |
| 4 | 7 |
| 5 | 9 |
| 6 | 11 |

With a page size of two, the first query uses LIMIT 2 OFFSET 0 and the second uses LIMIT 2 OFFSET 2. The database skips two records and returns the following ones. ORDER BY matters: without a defined ordering, the result isn't a sequence the client can rely on.

Now delete ID 1 after reading the first page. The visible sequence becomes 3, 5, 7, 9, 11. A request using OFFSET 2 starts at 7 and never returns 5. An insertion before the boundary may likewise repeat records across pages. OFFSET isn't broken: it represents a position in the current result, rather than a continuation of an earlier read.

Large offsets also commonly require the database to traverse rows it will discard. An index helps find an ordering, but it doesn't guarantee that skipping a million positions is free. Measure actual queries before deciding.

## 2. A cursor represents a boundary

Cursor or keyset pagination uses the last delivered record's key as a boundary. If page one ends at ID 3, the next request looks for IDs greater than 3. Deleting ID 1 no longer changes the meaning of that filter.

For our project, we'll use a unique ascending integer ID. Every query must use an ordering compatible with its cursor comparison. Sorting by a timestamp instead requires a unique tiebreaker, such as the pair (created_at, id). Multiple rows can share the same timestamp; a timestamp-only comparison might skip them.

A cursor is not a page number. This approach works especially well for load-more interfaces and sequential feeds, but it is less convenient when a user needs to jump directly to page 147.

## 3. Set up a reproducible lab

Install Node.js 24 and verify that node:sqlite is available. Create a fresh pagination-demo directory with a file named demo.cjs. No dependencies are required. The program creates an in-memory database with one hundred tasks split between two owners.

Copy the complete file:


```javascript
const { DatabaseSync } = require('node:sqlite');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    owner_id INTEGER NOT NULL,
    title TEXT NOT NULL
  );
  CREATE INDEX tasks_owner_id ON tasks(owner_id, id);
`);
const insert = db.prepare('INSERT INTO tasks VALUES (?, ?, ?)');
for (let id = 1; id <= 100; id++)
  insert.run(id, id % 2 ? 1 : 2, 'Task ' + id);

const query = db.prepare(`
  SELECT id, title FROM tasks
  WHERE owner_id = ? AND id > ?
  ORDER BY id ASC LIMIT ?
`);
function page(ownerId, cursor = '0', limit = 5) {
  if (!/^(0|[1-9][0-9]*)$/.test(String(cursor)) ||
      !Number.isSafeInteger(Number(cursor)))
    throw new Error('Invalid cursor');
  if (!Number.isInteger(limit) || limit < 1 || limit > 50)
    throw new Error('Invalid limit');
  const rows = query.all(ownerId, Number(cursor), limit + 1);
  const hasMore = rows.length > limit;
  const items = rows.slice(0, limit);
  return {
    items,
    nextCursor: hasMore ? String(items.at(-1).id) : null
  };
}

const first = page(1);
assert.deepEqual(first.items.map(x => x.id), [1, 3, 5, 7, 9]);
assert.equal(first.nextCursor, '9');
db.prepare('DELETE FROM tasks WHERE id = ?').run(1);
const second = page(1, first.nextCursor);
assert.deepEqual(second.items.map(x => x.id), [11, 13, 15, 17, 19]);
assert.equal(page(1, '99').nextCursor, null);
assert.throws(() => page(1, '-1'));
assert.throws(() => page(1, '0', 500));
console.log(first, second);
console.log(db.prepare(`
  EXPLAIN QUERY PLAN SELECT id, title FROM tasks
  WHERE owner_id = ? AND id > ? ORDER BY id LIMIT ?
`).all(1, 9, 6));
db.close();
```


Run node demo.cjs. The script prints two pages, runs assertions and displays the query plan. Owner 1's first page contains IDs 1, 3, 5, 7 and 9; the second contains 11, 13, 15, 17 and 19 even after ID 1 has been deleted.

## 4. Understand the extra row

The page function requests limit + 1 rows but returns only limit. If we ask for five and receive six, we know that another row was available at that moment. We don't need a separate COUNT(*) on every request. The next cursor comes from the last delivered item, not the discarded sixth row: using the sixth would skip it.

If there is no following page, nextCursor is null. This tells the frontend to stop requesting more data. A changing dataset can receive new records afterwards; hasMore describes what the query observed, not a promise about the future.

The limit is validated between 1 and 50 to prevent oversized requests. The cursor is converted to a number only after checking its syntax and requiring a safe JavaScript integer. For 64-bit IDs larger than Number.MAX_SAFE_INTEGER, design a representation using BigInt or strings and test it end to end.

## 5. The composite index

Our query filters on owner_id, continues after id and sorts by id. That's why we create an index over (owner_id, id). The ordering groups tasks by owner and organizes their IDs. The engine can seek to an owner's range and continue from the cursor boundary.

An index containing only owner_id could still locate that owner's tasks, but its effectiveness depends on table structure and the query plan. Don't add indexes simply because a column appears in WHERE. Examine real queries, data distribution and the write cost of maintaining each index.

The example uses EXPLAIN QUERY PLAN. With this dataset, SQLite chooses tasks_owner_id to search on owner_id and id. Exact plan text may vary with engine versions and statistics. It's a diagnostic tool, not a stable format intended for application parsing.

To measure performance meaningfully, repeat the experiment with ten thousand and one hundred thousand records. Compare queries near the beginning and end, run them repeatedly and distinguish warm-cache from cold-cache results. A one-hundred-row database tells you little about the latency of a million-row production workload.

## 6. Integrate the contract into an API

An HTTP endpoint could accept GET /tasks?cursor=9&limit=5. Read the parameters with URLSearchParams, apply defaults when they are absent and validate the converted limit as an integer. Call page using the owner resolved from the authenticated session, never an owner_id supplied by the client. Return items and nextCursor as JSON. The first request omits the cursor; subsequent requests send the returned value.

A numeric cursor is not a credential. Even if a consumer changes it, the owner filter remains mandatory. For varying sort orders, design opaque cursors that encode the ordering and filters; sign them to detect changes when your contract requires preserving those values. Don't interpolate client-controlled column expressions or sort directions without an allowlist.

## 7. Limitations and common mistakes

- Never use a non-unique cursor field without a unique tiebreaker.
- Cursor pagination isn't snapshot isolation. Updates, inserts and deletes can still change the dataset.
- Don't hold a database transaction open while someone browses pages for minutes. Consistent exports need an explicit snapshot or version strategy.
- Page-number interfaces and small datasets can still be appropriate uses for OFFSET.
- SQLite queries can be fast, but synchronous operations block Node.js's event loop. Test realistic load and choose another approach when necessary.

## Conclusion

Pagination is part of the data contract, not a frontend decoration. A stable ordering key, a validated page limit and a matching index let clients advance without depending on shifting positions. Before adding a complicated solution, decide what browsing experience and consistency guarantees your application actually needs.

## References

- [SQLite Query Planning](https://sqlite.org/queryplanner.html)
- [SQLite EXPLAIN QUERY PLAN](https://sqlite.org/eqp.html)
- [Node.js SQLite](https://nodejs.org/api/sqlite.html)
