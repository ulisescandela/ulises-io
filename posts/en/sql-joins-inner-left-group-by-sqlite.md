---
title: "SQL JOINs from Scratch: INNER JOIN, LEFT JOIN and GROUP BY with SQLite"
category: "Programming"
date: "2026-12-01"
excerpt: "Learn SQL joins, GROUP BY and aggregates by building a SQLite and Python sales report that prevents double-counted revenue."
published: true
tags: ["SQL", "SQLite", "Python", "Backend", "Tutorial"]
sourceSlug: "joins-sql-inner-left-group-by-sqlite"
---

A customer-and-order API needs more than CRUD operations. If you want to answer how many purchases each customer has made, how much revenue they generated, or who has not bought anything, you need to relate tables. SQL lets you do that in a single query instead of downloading every record and rebuilding the relationships with loops in an application.

We'll build a sales report using SQLite and Python. The goal is to understand **INNER JOIN, LEFT JOIN, GROUP BY, COUNT and SUM** from first principles, using a small dataset we can check by hand. By the end, we'll have a runnable program with no external dependencies that detects a particularly dangerous billing mistake: counting the same order amount more than once.

If you've already built the [persistent REST API with SQLite](/en/nodejs-sqlite-rest-api-complete-tutorial), this exercise expands on the querying side. You don't need that API to follow along.

## 1. A table represents an entity

Imagine a shop that stores buyers in a table called customers. Each customer has a unique identifier. An order belongs to a customer, but a customer may place multiple orders or none. Storing the buyer's name in every order would duplicate data and make name changes harder to handle. Instead, we store the customer's key.

| customer_id | name |
| --- | --- |
| 1 | Ana |
| 2 | Luis |
| 3 | Eva |
| 4 | Mia |

| order_id | customer_id | status | total in cents |
| --- | --- | --- | --- |
| 101 | 1 | paid | 12000 |
| 102 | 1 | paid | 8000 |
| 103 | 2 | pending | 5000 |
| 104 | 4 | paid | 12000 |

The id column in customers is a primary key. The customer_id field in orders is a foreign key: it refers to a particular row in customers. This is a one-to-many relationship because the same customer may appear in orders several times. The tables describe different entities; we don't need to repeat names to determine ownership.

We represent monetary amounts as integer minor units (cents), not binary floating-point numbers. For example, 12000 cents equals 120 units of currency. A real application must also store or establish the currency, respect its precision rules, and avoid adding different currencies as though they were interchangeable.

## 2. Set up the environment

You need Python 3.10 or later with its sqlite3 module available. Check both:

```bash
python --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
mkdir sql-joins
cd sql-joins
```

On systems where the executable is called python3, substitute python3 for python. There is no database server to install and no need for pip. The program creates an in-memory database, inserts four customers and four orders, runs the queries and verifies the results. Every invocation starts from scratch, so no existing database will be modified.

The project consists of one file:

```text
sql-joins/
  report.py
```

## 3. INNER JOIN: find matching rows

The program's INNER query combines customers with orders by matching the primary key to the foreign key. The aliases c and o are short names that distinguish columns from each table. The ON condition defines when a pair of rows belongs in the result.

For each order, the database finds its customer. Ana appears twice because she has two orders. Luis and Mia each appear once. Eva is absent because no order has customer_id 3. Nothing is wrong with persistence; the query simply requires a matching row on both sides.

Think of the output as one row per order rather than one row per customer. Before aggregating data, establish exactly what one output row represents. That habit catches errors a syntactically valid query cannot flag.

Use INNER JOIN when you need entities that actually have a corresponding relationship, such as every order together with its buyer's details.

## 4. LEFT JOIN: include what is missing

A customer report needs to include Eva even though she has no orders. LEFT JOIN preserves every row from the table on the left and adds matching values from the right. When a match does not exist, the columns on the right contain NULL.

Our report is concerned with paid purchases. The criterion o.status = ? belongs inside ON. This matters because WHERE filters the rows produced by the join; requiring o.status to be paid in WHERE would remove the NULL-extended rows and therefore customers without paid orders.

| customer | paid orders | revenue in cents |
| --- | ---: | ---: |
| Ana | 2 | 20000 |
| Luis | 0 | 0 |
| Eva | 0 | 0 |
| Mia | 1 | 12000 |

Luis has an order, but it is not paid. Eva has no order at all. Both remain in the report because the customer is still the central entity. Python supplies the ? parameter using a tuple; we never construct SQL text by concatenating values that might come from a user.

## 5. GROUP BY and aggregate functions

After the LEFT JOIN, Ana has two rows. To produce a single row per customer, group by c.id and c.name. The identifier is especially important: two people may share a name, but their transactions must not be accidentally merged.

COUNT(o.id) counts non-null order identifiers, so Luis and Eva get zero. COUNT(*) would also count the NULL-extended row created by LEFT JOIN and incorrectly report one order for each of them. SUM adds non-null amounts; a group with no amounts produces NULL. COALESCE converts that null result to zero without changing stored records.

For portable code, include selected non-aggregate columns in GROUP BY as we do here. SQLite permits certain ungrouped columns, but relying on them can produce ambiguous results and make a future migration harder.

## 6. The complete program

Create report.py with the following code. We also introduce order_items to demonstrate why joining three tables together can produce incorrect financial totals.


```python
import sqlite3
from contextlib import closing

SCHEMA = """
PRAGMA foreign_keys = ON;
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(id),
    status TEXT NOT NULL CHECK (status IN ('paid', 'pending')),
    total_cents INTEGER NOT NULL CHECK (total_cents >= 0)
);
CREATE INDEX orders_customer_status ON orders(customer_id, status);
CREATE TABLE order_items (
    id INTEGER PRIMARY KEY,
    order_id INTEGER NOT NULL REFERENCES orders(id),
    product TEXT NOT NULL
);
"""

def seed(db):
    db.executescript(SCHEMA)
    with db:
        db.executemany("INSERT INTO customers VALUES (?, ?)",
                       [(1, "Ana"), (2, "Luis"), (3, "Eva"), (4, "Mia")])
        db.executemany("INSERT INTO orders VALUES (?, ?, ?, ?)", [
            (101, 1, "paid", 12000),
            (102, 1, "paid", 8000),
            (103, 2, "pending", 5000),
            (104, 4, "paid", 12000),
        ])
        db.executemany("INSERT INTO order_items VALUES (?, ?, ?)", [
            (1, 101, "Keyboard"), (2, 101, "Cable"),
            (3, 102, "Mouse"), (4, 103, "Hub"), (5, 104, "Monitor"),
        ])

INNER = """
SELECT c.name, o.id, o.status
FROM customers AS c
INNER JOIN orders AS o ON o.customer_id = c.id
ORDER BY c.id, o.id;
"""

REPORT = """
SELECT c.id, c.name,
       COUNT(o.id) AS paid_orders,
       COALESCE(SUM(o.total_cents), 0) AS revenue_cents
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id AND o.status = ?
GROUP BY c.id, c.name
ORDER BY c.id;
"""

WRONG = """
SELECT SUM(o.total_cents)
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id
WHERE o.status = 'paid';
"""

FIXED = """
WITH item_counts AS (
    SELECT order_id, COUNT(*) AS items
    FROM order_items
    GROUP BY order_id
)
SELECT SUM(o.total_cents), SUM(COALESCE(i.items, 0))
FROM orders AS o
LEFT JOIN item_counts AS i ON i.order_id = o.id
WHERE o.status = 'paid';
"""

def main():
    with closing(sqlite3.connect(":memory:")) as db:
        seed(db)
        print("INNER JOIN:", db.execute(INNER).fetchall())
        rows = db.execute(REPORT, ("paid",)).fetchall()
        print("REPORT:", rows)
        wrong = db.execute(WRONG).fetchone()[0]
        fixed = db.execute(FIXED).fetchone()
        print("WRONG:", wrong)
        print("FIXED:", fixed)
        assert rows == [(1, "Ana", 2, 20000), (2, "Luis", 0, 0),
                        (3, "Eva", 0, 0), (4, "Mia", 1, 12000)]
        assert wrong == 44000
        assert fixed == (32000, 4)
        assert db.execute("PRAGMA foreign_key_check").fetchall() == []
        print("All checks passed.")

if __name__ == "__main__":
    main()
```


The seed function creates all three tables, enables foreign-key enforcement for the connection and inserts the sample data inside a transaction. CHECK constraints prevent unknown statuses and negative monetary amounts in this simplified model. This is not a complete e-commerce schema: refunds, taxes and discounts are outside its scope.

The orders_customer_status index gives the database a potentially useful structure for looking up orders by customer and status. It does not force the optimizer to use that index; SQLite decides based on the query and its statistics. For a tiny table, scanning the whole thing may be cheaper. Investigate the decision with EXPLAIN QUERY PLAN and the [pagination and indexing tutorial](/en/cursor-pagination-sqlite-nodejs).

The main function runs all four queries and uses assert to compare exact outputs. The closing context manager closes the connection at the end. The :memory: database writes no file and needs no credentials.

## 7. Run the report and verify the output

```bash
python report.py
```

Expected output:

```text
INNER JOIN: [('Ana', 101, 'paid'), ('Ana', 102, 'paid'), ('Luis', 103, 'pending'), ('Mia', 104, 'paid')]
REPORT: [(1, 'Ana', 2, 20000), (2, 'Luis', 0, 0), (3, 'Eva', 0, 0), (4, 'Mia', 1, 12000)]
WRONG: 44000
FIXED: (32000, 4)
All checks passed.
```

The three paid orders add up to 32000 cents, yet WRONG returns 44000. The next section explains exactly where the difference comes from. Don't run Python with the -O option for this exercise because that option removes assert checks. In larger applications, use unittest or a testing framework that reports failures explicitly.

## 8. The danger of duplicated amounts

Order 101 contains two items: a keyboard and a cable. Joining orders and items produces two rows for order 101. Selecting the entire order amount in both rows repeats 12000. Orders 102 and 104 each produce one row. The incorrect calculation becomes 12000 + 12000 + 8000 + 12000 = 44000.

Don't fix this using SUM(DISTINCT o.total_cents). Different orders may have the same price, as 101 and 104 do. Removing repeated amounts would discard legitimate revenue too.

The FIXED query uses a common table expression (CTE) named item_counts. It first counts items by order_id, turning the item table into a relation with at most one row per order. It then LEFT JOINs that relation to orders. Each paid order's amount appears exactly once, and we can calculate the number of items at the same time. COALESCE treats missing item counts as zero.

The result is 32000 cents and four paid items. If you need a report with no paid orders to return zero rather than NULL, apply COALESCE to both outer sums as well. If you only need revenue, querying orders directly is enough; don't add joins unnecessarily.

## 9. Common errors and how to investigate them

| Symptom | Possible cause | What to check |
| --- | --- | --- |
| Customers without orders vanish | INNER JOIN or WHERE filter | Preserve the left table and place the appropriate condition in ON |
| A nonexistent order is counted | COUNT(*) after LEFT JOIN | Count the order identifier |
| Revenue is too high | Join with multiple child rows | Aggregate at order level first |
| Two customers are merged | GROUP BY name | Group by the unique identifier |
| Slow queries over large datasets | Missing useful indexes or large intermediate results | Measure, inspect the plan and reduce unnecessary joins |

Foreign keys do not prevent an order from having multiple items; that multiplicity is intentional. The issue occurs when output with multiple rows per order is interpreted as one row per order. A good test fixture includes an entity with no children, an entity with several children and two records sharing a name or amount.

If a query receives an identifier from an API, bind parameters and verify that the requester is authorized to see the requested rows. Mathematical correctness does not guarantee tenant isolation in SaaS. Your access predicates and data model must account for the relevant tenant too.

## Conclusion

Learning joins is about reasoning through data granularity. INNER JOIN requires matches; LEFT JOIN preserves the primary entity; GROUP BY summarizes rows. Aggregates produce meaningful numbers only when we understand what each row being counted or summed represents.

The exercise leaves you with a working, verifiable report. Add another customer, an order without items or a new status and update the assertions to check that your query still expresses the business rules. To learn how to keep those records consistent when they change, continue with the [SQLite transactions tutorial](/en/sqlite-transactions-nodejs-inventory).

## Official references

- [SQLite: SELECT and JOIN processing](https://www.sqlite.org/lang_select.html)
- [SQLite: aggregate functions](https://www.sqlite.org/lang_aggfunc.html)
- [Python: sqlite3 module](https://docs.python.org/3/library/sqlite3.html)
