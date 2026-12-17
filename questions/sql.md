# SQL interview questions for data analysts

15 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. How would you turn payment modes into columns using plain SQL?

<details>
<summary>Show answer</summary>

Conditional aggregation: GROUP BY the row dimension and write one SUM(CASE WHEN payment_mode = 'UPI' THEN amount ELSE 0 END) AS upi column per mode. It works in every database, unlike vendor-specific PIVOT syntax.

</details>

Topic: **CASE WHEN**. Concept explained with an example: [sikhonow.in/glossary/case-when](https://sikhonow.in/glossary/case-when)

## 2. When would you use a CTE instead of a subquery?

<details>
<summary>Show answer</summary>

When the logic has several steps, when you need to reference the same derived result more than once, or when you need recursion. For a simple case a CTE and a subquery usually give the same result and plan; the CTE is easier to read, test step by step and review.

</details>

Topic: **CTE (Common Table Expression)**. Concept explained with an example: [sikhonow.in/glossary/cte](https://sikhonow.in/glossary/cte)

## 3. Can a foreign key reference a column that is not a primary key?

<details>
<summary>Show answer</summary>

Yes. It can reference any column, or set of columns, that has a PRIMARY KEY or UNIQUE constraint. In practice it almost always references the primary key.

</details>

Topic: **Foreign key**. Concept explained with an example: [sikhonow.in/glossary/foreign-key](https://sikhonow.in/glossary/foreign-key)

## 4. Can you use a column alias from SELECT in GROUP BY?

<details>
<summary>Show answer</summary>

It depends on the database. PostgreSQL, MySQL and SQLite allow GROUP BY alias (and GROUP BY 1 for the first column). SQL Server does not, because GROUP BY is evaluated before SELECT, so you repeat the expression. In an interview, say that and write the portable version.

</details>

Topic: **GROUP BY**. Concept explained with an example: [sikhonow.in/glossary/group-by](https://sikhonow.in/glossary/group-by)

## 5. Write a query to find duplicate email addresses in a users table.

<details>
<summary>Show answer</summary>

SELECT email, COUNT(*) AS n FROM users GROUP BY email HAVING COUNT(*) > 1; To catch near-duplicates that differ only in case or spaces, group by LOWER(TRIM(email)) instead.

</details>

Topic: **HAVING**. Concept explained with an example: [sikhonow.in/glossary/having-clause](https://sikhonow.in/glossary/having-clause)

## 6. Why not create an index on every column?

<details>
<summary>Show answer</summary>

Each index costs storage and slows every insert, update and delete, because all indexes must be kept in sync with the table. The planner may not use most of them anyway. Index the columns used most in WHERE, JOIN and ORDER BY on large tables, and confirm with EXPLAIN.

</details>

Topic: **Index**. Concept explained with an example: [sikhonow.in/glossary/sql-index](https://sikhonow.in/glossary/sql-index)

## 7. Table A has 10 rows and table B has 5 rows. How many rows can A INNER JOIN B return?

<details>
<summary>Show answer</summary>

Anywhere from 0 to 50. Zero if no keys match; up to 10 × 5 = 50 if every row matches every row (for example, all rows share one key value). If the join key is unique in B, each A row matches at most once, so the maximum is 10.

</details>

Topic: **INNER JOIN**. Concept explained with an example: [sikhonow.in/glossary/inner-join](https://sikhonow.in/glossary/inner-join)

## 8. How do you find customers who have never placed an order?

<details>
<summary>Show answer</summary>

LEFT JOIN customers to orders on customer_id and keep rows WHERE o.order_id IS NULL. NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id) also works and is safe with NULLs. Avoid NOT IN if orders.customer_id can be NULL: one NULL makes NOT IN return no rows.

</details>

Topic: **LEFT JOIN**. Concept explained with an example: [sikhonow.in/glossary/left-join](https://sikhonow.in/glossary/left-join)

## 9. What is the difference between normalization and denormalization, and when would you denormalize?

<details>
<summary>Show answer</summary>

Normalization splits data so each fact lives in one place, which protects integrity in transactional systems. Denormalization adds controlled redundancy (wide tables, star schemas) so reads and reports are simpler and faster. Analysts denormalize in warehouses and BI models, where data is loaded in batches and mostly read.

</details>

Topic: **Normalization**. Concept explained with an example: [sikhonow.in/glossary/normalization](https://sikhonow.in/glossary/normalization)

## 10. What do COUNT(*) and COUNT(col) return if col contains NULLs?

<details>
<summary>Show answer</summary>

COUNT(*) counts all rows. COUNT(col) counts only rows where col is not NULL. The difference between the two is the number of NULLs in that column.

</details>

Topic: **NULL**. Concept explained with an example: [sikhonow.in/glossary/null-in-sql](https://sikhonow.in/glossary/null-in-sql)

## 11. What is the difference between a primary key and a unique key?

<details>
<summary>Show answer</summary>

Both enforce uniqueness. A table has only one primary key, and its columns cannot be NULL. A table can have many UNIQUE constraints, and most databases allow NULLs in a UNIQUE column (PostgreSQL and MySQL allow several NULLs; SQL Server allows only one by default).

</details>

Topic: **Primary key**. Concept explained with an example: [sikhonow.in/glossary/primary-key](https://sikhonow.in/glossary/primary-key)

## 12. Find the second-highest salary in each department.

<details>
<summary>Show answer</summary>

WITH r AS (SELECT dept, salary, DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dr FROM employees) SELECT DISTINCT dept, salary FROM r WHERE dr = 2; DENSE_RANK treats tied top salaries as one rank, so dr = 2 is always the second distinct salary.

</details>

Topic: **ROW_NUMBER vs RANK vs DENSE_RANK**. Concept explained with an example: [sikhonow.in/glossary/rank-vs-dense-rank](https://sikhonow.in/glossary/rank-vs-dense-rank)

## 13. What is a correlated subquery?

<details>
<summary>Show answer</summary>

A subquery that references columns of the outer query, so its result depends on the current outer row (for example, comparing an order with the same customer's average). A non-correlated subquery runs once, independently. Correlated subqueries can often be rewritten with a JOIN or a window function for better performance.

</details>

Topic: **Subquery**. Concept explained with an example: [sikhonow.in/glossary/subquery](https://sikhonow.in/glossary/subquery)

## 14. Which is faster, UNION or UNION ALL, and why?

<details>
<summary>Show answer</summary>

UNION ALL, because it just appends the results. UNION must remove duplicates across the whole combined set, which needs a sort or hash step. Use UNION only when you actually need distinct rows.

</details>

Topic: **UNION vs UNION ALL**. Concept explained with an example: [sikhonow.in/glossary/union-vs-union-all](https://sikhonow.in/glossary/union-vs-union-all)

## 15. What is the difference between a window function and GROUP BY?

<details>
<summary>Show answer</summary>

GROUP BY returns one row per group. A window function returns every input row with an extra calculated column. Use GROUP BY for summaries; use window functions when you need row detail plus group context, such as running totals, rank within a group or the previous value.

</details>

Topic: **Window function**. Concept explained with an example: [sikhonow.in/glossary/window-function](https://sikhonow.in/glossary/window-function)
