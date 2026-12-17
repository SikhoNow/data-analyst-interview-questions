# Project interview questions

Interviewers dig into your portfolio projects. These questions come from 8 real-style projects, with answers that show how to explain your choices.

[Back to all topics](../README.md)

## Excel Project for Data Analysts: Kirana Sales MIS Report

Project guide: [sikhonow.in/projects/excel-kirana-sales-mis-report](https://sikhonow.in/projects/excel-kirana-sales-mis-report)

### Why did you build the report with SUMIFS when a pivot table gives the same numbers?

<details>
<summary>Show answer</summary>

A pivot is great for exploring, but a monthly MIS has a fixed layout that people read the same way every month. SUMIFS keeps that layout stable, lets me add calculated rows like month-on-month growth in exactly the place I want, and makes every cell traceable to a formula. I used the pivot as an independent check: both methods had to give the same grand total.

</details>

### How did you handle the dates in three different formats?

<details>
<summary>Show answer</summary>

I imported the column as text so Excel could not mis-convert it using my laptop’s locale, then parsed each pattern explicitly: DD/MM/YYYY when there is a slash, YYYY-MM-DD when the fifth character is a hyphen, and D-Mon-YYYY otherwise, using MATCH on a month-name list. DATE builds the real date. Then I checked MIN and MAX fell inside the financial year and that COUNT equalled ROWS, which proves no row was left as text.

</details>

### How do you know your cleaning did not lose or double-count data?

<details>
<summary>Show answer</summary>

I reconciled. I wrote down the row count and totals before and after each step: 2,540 rows minus 40 exact duplicates gave 2,500, and net sales, gross sales, discount and units matched the reference totals exactly. I also checked there were no repeated invoice IDs after deduplication.

</details>

### What is the difference between VLOOKUP, INDEX-MATCH and XLOOKUP?

<details>
<summary>Show answer</summary>

VLOOKUP looks up in the first column of a range and returns a column by number, so it breaks if columns are inserted and cannot look left. INDEX-MATCH separates the lookup column from the return column, so it can look in any direction and survives inserted columns. XLOOKUP, in newer Excel, does the same in one function, defaults to exact match, and has a built-in value for not found. I default to XLOOKUP when available and INDEX-MATCH when the file must work in older versions.

</details>

### If the store owner wants this report every month, how would you automate it?

<details>
<summary>Show answer</summary>

I would move the cleaning steps into Power Query so they are recorded once and replayed on each new export: change types, trim and proper-case text, replace blanks, remove duplicates, and parse dates with a locale. The MIS and dashboard already read from a table, so after dropping in the new file and clicking Refresh All, everything updates. I would keep the reconciliation checks on the sheet so a bad export is caught immediately.

</details>

## SQL Project for Resume: Food Delivery Analysis (8 Questions)

Project guide: [sikhonow.in/projects/sql-food-delivery-analysis](https://sikhonow.in/projects/sql-food-delivery-analysis)

### What is the difference between WHERE and HAVING?

<details>
<summary>Show answer</summary>

WHERE filters rows before grouping, so it cannot use aggregates. HAVING filters groups after GROUP BY, so it can, for example HAVING COUNT(*) >= 20. If a condition does not need an aggregate, put it in WHERE: it is clearer and lets the database discard rows earlier.

</details>

### Why did you use a CTE for the top-three-per-city query instead of filtering on DENSE_RANK directly?

<details>
<summary>Show answer</summary>

Window functions are evaluated after WHERE, GROUP BY and HAVING, so you cannot reference one in the same query’s WHERE. I compute the rank in a CTE (or subquery) and filter rnk <= 3 in the outer query. The CTE also makes the logic readable: first revenue per restaurant, then rank, then filter.

</details>

### Explain RANK, DENSE_RANK and ROW_NUMBER.

<details>
<summary>Show answer</summary>

All three number rows within a partition by an order. ROW_NUMBER gives unique numbers and breaks ties arbitrarily. RANK gives tied rows the same rank and skips the next numbers (1, 1, 3). DENSE_RANK gives ties the same rank without gaps (1, 1, 2). For “top three restaurants”, I chose DENSE_RANK so tied restaurants are not dropped arbitrarily.

</details>

### Your average rating could be wrong in SQLite. Why, and how did you fix it?

<details>
<summary>Show answer</summary>

SQLite’s CSV import stores blank cells as empty strings, not NULL. AVG ignores NULLs but would treat empty strings as 0, pulling the average down. I converted empty strings to NULL with UPDATE statements right after import and checked COUNT(rating) against expectations. It is a good example of why I run data checks before analysis.

</details>

### The June cohort shows 0% returning customers. Is retention collapsing?

<details>
<summary>Show answer</summary>

No. June customers have had no later month in the data to return in, while January customers had five. The metric is biased by the observation window. To compare cohorts fairly I would use a fixed window such as “ordered again within 30 days of the first order” and only include cohorts that have had at least 30 days of data.

</details>

## Power BI Project: HR Attrition Dashboard (DAX + Dataset)

Project guide: [sikhonow.in/projects/power-bi-hr-attrition-dashboard](https://sikhonow.in/projects/power-bi-hr-attrition-dashboard)

### How did you calculate the attrition rate, and why not just leavers divided by total employees?

<details>
<summary>Show answer</summary>

Attrition is a rate over a period: leavers in the period divided by average headcount in the period, where average headcount is the mean of headcount at the start and end. Dividing by everyone in the file mixes people who joined after the period or left before it, and it cannot be compared across months or years. My measure works for any period the user selects.

</details>

### Why are both date relationships inactive?

<details>
<summary>Show answer</summary>

An employee has a hire date and an exit date, and only one relationship between two tables can be active. If hire_date were active, a date filter would restrict employees to those hired in the period, which breaks headcount. So the Date table filters nothing by default; Hires and Leavers switch on the relevant relationship with USERELATIONSHIP, and Headcount reads the period’s last date with MAX and filters Employees itself.

</details>

### What does CALCULATE do?

<details>
<summary>Show answer</summary>

CALCULATE evaluates an expression in a modified filter context. Its filter arguments can add filters, such as attrition = "Yes", replace filters on the same column, or remove them with ALL or REMOVEFILTERS, and modifiers like USERELATIONSHIP change how tables relate for that calculation. It also performs context transition, turning the current row into a filter when used inside an iterator.

</details>

### When do you use a calculated column versus a measure?

<details>
<summary>Show answer</summary>

A calculated column is computed once per row at refresh and stored, so it suits attributes you slice by, like age band or tenure band; I created those in Power Query, which is even better for row-level work. A measure is computed at query time in the current filter context, so anything that aggregates, such as headcount or attrition rate, must be a measure.

</details>

### Your dashboard shows overtime workers leave more. Can you tell the business that overtime causes attrition?

<details>
<summary>Show answer</summary>

Not from this data alone. It is an association, and it is confounded: overtime is concentrated in Customer Support, which also has high attrition for other reasons. I would compare overtime versus no overtime within each department, check sample sizes, and suggest the business test a change, for example capping overtime in one team, before treating it as a cause.

</details>

## Power BI Project for Beginners: Sales Dashboard with Dataset

Project guide: [sikhonow.in/projects/power-bi-sales-dashboard-kirana](https://sikhonow.in/projects/power-bi-sales-dashboard-kirana)

### Why use SUMX for Net Sales instead of SUM?

<details>
<summary>Show answer</summary>

Net sales needs qty × unit_price − discount computed on each row before adding up. SUM can only add an existing column; SUMX iterates the table, evaluates the expression per row, then sums the results. It avoids creating a stored calculated column and keeps the logic in one measure.

</details>

### Why do you need a separate date table?

<details>
<summary>Show answer</summary>

Time-intelligence functions such as DATEADD and TOTALYTD need a continuous calendar with one row per day and no gaps, marked as a date table. Sales dates have gaps, such as days with no sales. A date table also gives me financial-year, quarter, month and weekday columns in one place, and every fact table can share it.

</details>

### What is the difference between filter context and row context?

<details>
<summary>Show answer</summary>

Row context exists when DAX is iterating rows, in a calculated column or inside SUMX, so it knows the current row’s values. Filter context is the set of filters from slicers, visuals and CALCULATE that decide which rows a measure sees. A measure on a bar for Pune is evaluated with a filter context of city = Pune. CALCULATE can turn a row context into a filter context through context transition.

</details>

### How does your FYTD measure handle the Indian financial year?

<details>
<summary>Show answer</summary>

TOTALYTD takes an optional year-end date as text; I passed “3/31”, so the running total starts on 1 April and resets each April instead of in January. The same idea works with DATESYTD inside CALCULATE.

</details>

### A stakeholder says your total does not match their Excel. What do you do?

<details>
<summary>Show answer</summary>

I would first agree on definitions: gross or net, whether discounts are included, and the date range. Then compare at a lower grain, month by month and store by store, to find where the difference starts, and check for duplicates, blanks or type issues in either source. I keep a reconciliation table in the report for exactly this reason.

</details>

## Python EDA Project: UPI Transactions Analysis with Pandas

Project guide: [sikhonow.in/projects/python-upi-transactions-eda](https://sikhonow.in/projects/python-upi-transactions-eda)

### How did you decide how to handle the missing merchant categories?

<details>
<summary>Show answer</summary>

I separated structural blanks from errors. P2P payments have no merchant by design, which I confirmed by checking that every P2P row was blank, so I labelled them “Not a merchant (P2P)”. The 27 P2M rows with no category are data errors, so I labelled them “Unknown” rather than imputing the most common category, which would have quietly inflated Grocery. I reported how many there were.

</details>

### Why did you report the median transaction amount instead of the mean?

<details>
<summary>Show answer</summary>

The amounts are highly skewed: most payments are a few hundred rupees but a few are tens of thousands. The mean, around ₹1,300, is pulled up by those few, while the median, around ₹330, describes a typical payment. I reported both and explained why they differ, and used buckets to show the shape.

</details>

### What is the difference between groupby().agg() and pivot_table()?

<details>
<summary>Show answer</summary>

Both aggregate by groups. groupby().agg() returns a long table with the group keys as the index and is flexible with named aggregations. pivot_table() reshapes into a wide grid with one key on rows and another on columns, like an Excel pivot, and can add margins. I use groupby for analysis and pivot_table or unstack when I want a cross-tab for presentation.

</details>

### One bank’s failure rate is twice the others. Is that bank unreliable?

<details>
<summary>Show answer</summary>

It is a signal, not a conclusion. The overall dataset has fewer than 100 failures, so segment rates move a lot with a few events. I would check the count behind the rate, look at the failure reasons for that bank (server-side reasons point to the bank, PIN errors point to users), check whether it persists month by month, and ideally test it statistically or gather more data before telling anyone the bank is unreliable.

</details>

### How do you make sure your notebook is reproducible?

<details>
<summary>Show answer</summary>

I restart the kernel and run all cells from top to bottom before sharing, read the input with explicit parsing options such as the date format, avoid hard-coded intermediate values, keep a requirements list, and save outputs like the clean CSV and charts from code rather than by hand.

</details>

## SQL + Excel Project: E-commerce Returns Root-Cause Analysis

Project guide: [sikhonow.in/projects/ecommerce-returns-root-cause-sql-excel](https://sikhonow.in/projects/ecommerce-returns-root-cause-sql-excel)

### Why LEFT JOIN orders to returns rather than an INNER JOIN?

<details>
<summary>Show answer</summary>

The return rate needs every order in the denominator. An INNER JOIN keeps only orders that were returned, so every rate would be 100%. With a LEFT JOIN, unreturned orders stay with NULLs on the returns side, and COUNT(r.return_id) counts only the matches because COUNT on a column ignores NULLs.

</details>

### How did you make sure the join did not double-count?

<details>
<summary>Show answer</summary>

I checked that the number of returns equals the number of distinct order IDs in the returns table, so no order has two returns, and that there are no returns whose order ID is missing from orders. If an order could have multiple returns, I would aggregate returns to one row per order before joining.

</details>

### Why did you use HAVING COUNT(*) >= 50 for sellers?

<details>
<summary>Show answer</summary>

Small groups produce extreme rates by chance: a seller with three orders and two returns shows 67%. A minimum volume keeps the ranking about real problems. I chose the threshold by looking at the distribution of orders per seller, and I show the order count next to every rate.

</details>

### What is a Pareto analysis and why did you use it?

<details>
<summary>Show answer</summary>

It sorts causes from largest to smallest by impact and adds a cumulative percentage, based on the observation that a few causes often explain most of the effect. It helps a business decide where to act first. Here, a handful of specific causes explain a large share of refund value, so fixing them first gives the best return on effort.

</details>

### COD orders have more “changed mind” returns. Should the store stop offering COD?

<details>
<summary>Show answer</summary>

Not on this evidence alone. COD may bring customers who would not buy otherwise, especially in Tier 2 and 3 cities, so removing it could cost more in lost orders than it saves in returns. I would suggest tests instead, such as a small COD fee, a prepaid discount, or confirming COD orders by call or message before dispatch, and measure both conversion and returns.

</details>

## Python + AI Project: Automated Weekly Report with an LLM

Project guide: [sikhonow.in/projects/python-ai-automated-weekly-report](https://sikhonow.in/projects/python-ai-automated-weekly-report)

### Why not just upload the CSV to an AI tool and ask it for a weekly report?

<details>
<summary>Show answer</summary>

Because LLMs are unreliable at arithmetic and can produce confident numbers that are wrong, and uploading raw rows may send customer-level data to a third party. In my design, pandas computes every number deterministically, the model only sees aggregates, and code verifies that every number in the text exists in those aggregates. The AI saves writing time; it is never the source of a number.

</details>

### What does your verification step catch, and what does it miss?

<details>
<summary>Show answer</summary>

It catches any number in the summary that is not in the facts, such as an invented percentage or a miscalculated total. It does not catch a real number attached to the wrong label, for example quoting last week’s orders as this week’s, or a misleading interpretation. That is why the tables come straight from code and a human still skims the summary before it goes out.

</details>

### How would you handle the API being down on Monday morning?

<details>
<summary>Show answer</summary>

Catch the error, log it, and produce the report without the AI summary, with the tables and a note that the summary was unavailable. The numbers are the essential part. I would add retries with backoff for temporary errors like rate limits, and an alert if it fails several weeks in a row.

</details>

### How do you stop the model from inventing causes, like “orders rose because of a festival”?

<details>
<summary>Show answer</summary>

The prompt tells it to use only the given data and to label any suggested cause as a “possible reason” with a way to check it. A low temperature reduces creativity. I also reviewed outputs over several weeks and tightened the prompt when it overreached. If causes matter, I would add real context to the facts, such as a list of campaigns that ran that week, instead of letting the model guess.

</details>

### Why did you report on the last complete week instead of the most recent seven days?

<details>
<summary>Show answer</summary>

Business weeks are usually Monday to Sunday, and comparing a partial week with a full one makes every metric look like it dropped. Picking the last complete week, and comparing it with the complete week before, keeps the comparison like-for-like and makes reports consistent from week to week.

</details>

## Data Analyst Capstone: SQL, Python and Power BI End to End

Project guide: [sikhonow.in/projects/data-analyst-capstone-sql-python-power-bi](https://sikhonow.in/projects/data-analyst-capstone-sql-python-power-bi)

### Walk me through your capstone in two minutes.

<details>
<summary>Show answer</summary>

The question was what drives campus placement offers at a college. I loaded students and offers into SQL, validated integrity, and built a view with one row per registered student. While doing that I caught a join that double-counted students with two offers and fixed it by aggregating offers first. In Python I compared offer rates across factors, including within CGPA bands, and found CGPA, aptitude and internships most strongly associated with offers. I presented it in a two-page Power BI report with a summary for the placement officer, stating clearly that these are associations in synthetic data.

</details>

### What is a join fan-out and how do you prevent it?

<details>
<summary>Show answer</summary>

When you join a table to another that has several matching rows per key, each row on the first side is repeated once per match, so counts and sums on that side are inflated. I prevent it by knowing the grain of each table, aggregating the many side to the key before joining, using COUNT(DISTINCT) where appropriate, and asserting uniqueness of the key after the join.

</details>

### Your data shows internships are associated with offers. Can the college say internships cause placements?

<details>
<summary>Show answer</summary>

No. Students who do internships may differ in motivation, skills or networks, which also affect offers. I reduced one confounder by comparing within CGPA bands, but there are others I cannot see. To estimate the effect properly you would need something closer to an experiment, or at least more controls. The recommendation is still reasonable as a hypothesis to act on and monitor.

</details>

### Why did you use the median for CTC?

<details>
<summary>Show answer</summary>

CTC is right-skewed: a few product-company offers are much higher than the rest, which pulls the mean up. The median shows what a typical offer looks like. In a report I show the median, with the range or the maximum as context.

</details>

### Why do SQL, Python and Power BI all in one project instead of one tool?

<details>
<summary>Show answer</summary>

Real analysis moves between tools. SQL is best for storing, joining and shaping data at the right grain; Python for flexible analysis, controlled comparisons and checks; Power BI for interactive presentation to non-technical users. Doing all three on one dataset shows I can hand data cleanly from one stage to the next and keep definitions consistent, which is where many real-world errors happen.

</details>
