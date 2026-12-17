# Power BI interview questions for data analysts

9 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. In a matrix by store, what does CALCULATE([Total Sales], REMOVEFILTERS(Store)) return?

<details>
<summary>Show answer</summary>

Total sales across all stores, repeated on every row, because the store filter coming from the matrix row is removed. Dividing [Total Sales] by it gives each store's share of the total.

</details>

Topic: **CALCULATE**. Concept explained with an example: [sikhonow.in/glossary/calculate-function](https://sikhonow.in/glossary/calculate-function)

## 2. What is the difference between filter context and row context?

<details>
<summary>Show answer</summary>

Filter context is the set of filters applied to the model when a measure is evaluated: slicers, visual axes, the filter pane and CALCULATE arguments. Row context is the current row during iteration, in a calculated column or an iterator like SUMX. Row context does not filter related tables by itself; CALCULATE turns it into a filter context (context transition).

</details>

Topic: **DAX**. Concept explained with an example: [sikhonow.in/glossary/dax](https://sikhonow.in/glossary/dax)

## 3. Is 'price' a fact or a dimension attribute?

<details>
<summary>Show answer</summary>

It depends on meaning. The price actually charged on a sale is a fact: it belongs on the sale row and gets aggregated. The current list price of a product is a dimension attribute. Many models store both.

</details>

Topic: **Fact table vs dimension table**. Concept explained with an example: [sikhonow.in/glossary/fact-vs-dimension-table](https://sikhonow.in/glossary/fact-vs-dimension-table)

## 4. Why does the total row of a matrix not equal the sum of the rows?

<details>
<summary>Show answer</summary>

The total is evaluated in its own filter context, without the row filter, so the measure is recalculated over all the data. For additive measures like SUM it matches; for averages, distinct counts and ratios it usually does not. If the business wants the sum of row values, iterate with SUMX over VALUES of the row column.

</details>

Topic: **Filter context**. Concept explained with an example: [sikhonow.in/glossary/filter-context](https://sikhonow.in/glossary/filter-context)

## 5. When would you choose a calculated column over a measure?

<details>
<summary>Show answer</summary>

When the value is a per-row attribute you need to slice, filter, sort or group by, or use in a relationship, such as an age band or a category label. For aggregated numbers that should respond to filters, use a measure. If the column can be computed in Power Query or the source, that is usually better still.

</details>

Topic: **Measure vs calculated column**. Concept explained with an example: [sikhonow.in/glossary/measure-vs-calculated-column](https://sikhonow.in/glossary/measure-vs-calculated-column)

## 6. How do you handle a many-to-many relationship in Power BI?

<details>
<summary>Show answer</summary>

Preferably with a bridge table of unique key pairs, related one-to-many to each side, so filters pass through predictable paths. Power BI's native many-to-many cardinality works but needs care with filter direction and totals. Also check whether a shared dimension removes the need entirely.

</details>

Topic: **Relationship cardinality**. Concept explained with an example: [sikhonow.in/glossary/relationship-cardinality](https://sikhonow.in/glossary/relationship-cardinality)

## 7. What is the difference between static and dynamic RLS?

<details>
<summary>Show answer</summary>

Static RLS hard-codes the filter per role (Region = "West"), so you need one role per slice of data. Dynamic RLS uses one role whose filter depends on the signed-in user, via USERPRINCIPALNAME() and a user-to-data mapping table, so access is managed by updating data rather than roles.

</details>

Topic: **Row-level security (RLS)**. Concept explained with an example: [sikhonow.in/glossary/row-level-security](https://sikhonow.in/glossary/row-level-security)

## 8. What is the difference between a star schema and a snowflake schema?

<details>
<summary>Show answer</summary>

In a star schema each dimension is a single denormalized table connected directly to the fact table. In a snowflake schema dimensions are normalized into several related tables (Product → Subcategory → Category). Star schemas are simpler and usually faster in Power BI; snowflakes save some storage and appear in some warehouse designs.

</details>

Topic: **Star schema**. Concept explained with an example: [sikhonow.in/glossary/star-schema](https://sikhonow.in/glossary/star-schema)

## 9. How would you calculate year-over-year growth in Power BI?

<details>
<summary>Show answer</summary>

With a marked date table related to the fact table: Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])), then YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY]). DIVIDE returns blank instead of an error when last year has no sales.

</details>

Topic: **Time intelligence**. Concept explained with an example: [sikhonow.in/glossary/time-intelligence](https://sikhonow.in/glossary/time-intelligence)
