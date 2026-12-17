# SQL follow-up questions for practice

These are the follow-ups interviewers ask after you solve a SQL problem. Solve the base problem first (linked), then try each variation.

[Back to all topics](../README.md)

## Top 3 Costliest Kirana Orders (Easy)

Base problem: [sikhonow.in/sql-practice/top-3-costliest-kirana-orders](https://sikhonow.in/sql-practice/top-3-costliest-kirana-orders)

- Return the top 3 customers by total spend instead of the top 3 single orders.
- How would you include every order tied with the 3rd-highest amount, even if that makes 4 rows?
- In PostgreSQL NULLs sort the other way. How do NULLS FIRST / NULLS LAST change this query?

## Clean List of Restaurant Cities (Easy)

Base problem: [sikhonow.in/sql-practice/clean-distinct-restaurant-cities](https://sikhonow.in/sql-practice/clean-distinct-restaurant-cities)

- Count restaurants per cleaned city. Which function goes in GROUP BY?
- How would you permanently fix the data with an UPDATE statement?
- What if some rows say 'Bangalore' and others 'Bengaluru'? How would a mapping table help?

## UPI Payments That Did Not Succeed (Easy)

Base problem: [sikhonow.in/sql-practice/upi-payments-not-successful](https://sikhonow.in/sql-practice/upi-payments-not-successful)

- Show the total amount stuck in each non-success status, with NULL shown as 'NO CALLBACK'.
- What does `WHERE status NOT IN ('SUCCESS')` return here, and why?
- How would you find payers whose latest payment did not succeed?

## CSE and ECE Students With 60 to 75 in DBMS (Easy)

Base problem: [sikhonow.in/sql-practice/dbms-marks-and-or-precedence](https://sikhonow.in/sql-practice/dbms-marks-and-or-precedence)

- Count how many students in each branch fall in this band.
- List students who were absent (NULL marks) in any subject.
- Return students who scored 60 to 75 in DBMS but above 75 in OS (hint: self-join or conditional aggregation).

## Find Diwali Coupon Codes With LIKE (Easy)

Base problem: [sikhonow.in/sql-practice/diwali-coupon-codes-like-escape](https://sikhonow.in/sql-practice/diwali-coupon-codes-like-escape)

- Total discount given per Diwali code, highest first.
- In SQLite, LIKE is case-insensitive for English letters. How would you match case-sensitively? (Look up GLOB.)
- Find codes that contain DIWALI anywhere but do not start with it.

## Kirana Revenue by Category (Easy)

Base problem: [sikhonow.in/sql-practice/kirana-revenue-by-category](https://sikhonow.in/sql-practice/kirana-revenue-by-category)

- Add the number of distinct orders that included each category.
- Show each category's share of total revenue as a percentage.
- Which single item earned the most revenue?

## Rated Rides per City: COUNT(*) vs COUNT(column) (Easy)

Base problem: [sikhonow.in/sql-practice/ride-ratings-count-star-vs-count-column](https://sikhonow.in/sql-practice/ride-ratings-count-star-vs-count-column)

- Add rating_rate: the percentage of rides that received a rating.
- Show only cities where at least 3 rides were rated.
- If the business wants to treat a skipped rating as 3 stars, how would you write that? (COALESCE.)

## Slow Restaurants: WHERE vs HAVING (Medium)

Base problem: [sikhonow.in/sql-practice/restaurants-having-delivered-orders](https://sikhonow.in/sql-practice/restaurants-having-delivered-orders)

- Show each restaurant's cancellation rate alongside the average delivery time.
- Can you write the same filter using only HAVING and conditional aggregation (SUM(CASE ...))?
- Why does `WHERE AVG(delivery_minutes) > 35` give an error?

## UPI Success Rate by Bank (Medium)

Base problem: [sikhonow.in/sql-practice/upi-success-rate-by-bank](https://sikhonow.in/sql-practice/upi-success-rate-by-bank)

- Compute the success rate by value: successful amount ÷ total amount.
- Show only banks with at least 3 transactions.
- Pivot the result: one column each for SUCCESS, FAILED and PENDING counts.

## IPL Season Strike Rate (Ratio of Sums) (Medium)

Base problem: [sikhonow.in/sql-practice/ipl-strike-rate-ratio-of-sums](https://sikhonow.in/sql-practice/ipl-strike-rate-ratio-of-sums)

- Add a batting average: runs ÷ number of dismissals (you would need an is_out column).
- Use NULLIF(SUM(balls), 0) to make the query safe for batters with zero balls.
- Rank batters by strike rate within each season using a window function.

## Duplicate Customer Sign-ups by Phone (Easy)

Base problem: [sikhonow.in/sql-practice/duplicate-customer-signups-by-phone](https://sikhonow.in/sql-practice/duplicate-customer-signups-by-phone)

- List the duplicate accounts themselves (not just the phone numbers), excluding the first one.
- Write a DELETE that keeps only the smallest customer_id per phone.
- Phones are sometimes stored with +91 or spaces. How would you normalise them before grouping?

## Every Order With Its Customer (LEFT JOIN) (Easy)

Base problem: [sikhonow.in/sql-practice/orders-with-unknown-customers-left-join](https://sikhonow.in/sql-practice/orders-with-unknown-customers-left-join)

- Count how many orders and how much revenue are linked to unknown customers.
- List orders whose customer_id is not NULL but has no match (orphan rows).
- Show total spend per city, putting unmatched orders under 'Unknown city'.

## Customers Who Never Ordered (NOT IN Trap) (Medium)

Base problem: [sikhonow.in/sql-practice/customers-who-never-ordered-not-in-null](https://sikhonow.in/sql-practice/customers-who-never-ordered-not-in-null)

- Find customers who ordered from Dosa Plaza but never from Rolls Mania.
- Rewrite the query with NOT EXISTS and with EXCEPT.
- Find restaurants in the orders table that have no orders from registered customers.

## Headcount per Department, Including Empty Ones (Medium)

Base problem: [sikhonow.in/sql-practice/department-headcount-including-empty](https://sikhonow.in/sql-practice/department-headcount-including-empty)

- Add a row for employees with no department, labelled 'Unassigned'.
- Show the average salary per department, with NULL for empty ones.
- List departments whose total salary is above the company average department total.

## November Returns per Product: ON vs WHERE (Medium)

Base problem: [sikhonow.in/sql-practice/monthly-returns-left-join-where-vs-on](https://sikhonow.in/sql-practice/monthly-returns-left-join-where-vs-on)

- Show the return rate per product if you also had an orders table.
- Count November returns by reason, including reasons with zero returns this month.
- Rewrite the query with a subquery that pre-filters November returns.

## Employees Who Earn More Than Their Manager (Medium)

Base problem: [sikhonow.in/sql-practice/employees-earning-more-than-manager](https://sikhonow.in/sql-practice/employees-earning-more-than-manager)

- List every employee with their manager's name, showing 'No manager' where needed.
- Find managers with more than two direct reports.
- Find employees whose manager_id points to someone who is not in the table.

## Driver Fares and Tips Without Double Counting (Hard)

Base problem: [sikhonow.in/sql-practice/driver-earnings-join-fanout](https://sikhonow.in/sql-practice/driver-earnings-join-fanout)

- Write the same thing with correlated subqueries in the SELECT list instead of CTEs.
- Add the number of rides and tip rate (tips ÷ fares × 100) per driver.
- How would you detect fan-out in a query you did not write? (Compare COUNT(*) before and after the join.)

## Deliveries Slower Than Their City Average (Medium)

Base problem: [sikhonow.in/sql-practice/slower-than-city-average-correlated-subquery](https://sikhonow.in/sql-practice/slower-than-city-average-correlated-subquery)

- Show each order's city average and the difference in minutes next to it.
- Rewrite it with a window function instead of a subquery.
- Find restaurants where more than half their orders are slower than the city average.

## Second Highest Salary (With Ties) (Medium)

Base problem: [sikhonow.in/sql-practice/second-highest-salary-with-ties](https://sikhonow.in/sql-practice/second-highest-salary-with-ties)

- Find the second-highest salary in each department.
- Generalise to the Nth highest salary. What should the query return if N is larger than the number of distinct salaries?
- Return NULL (one row) instead of no rows when there is no second-highest salary.

## Customers Who Bought Every Staple Item (Hard)

Base problem: [sikhonow.in/sql-practice/customers-who-bought-every-staple](https://sikhonow.in/sql-practice/customers-who-bought-every-staple)

- Write the double NOT EXISTS version and confirm it gives the same answer.
- For each customer, list the staples they have NOT bought yet.
- Find customers who bought exactly the staples and nothing else.

## Full Reporting Chain With a Recursive CTE (Hard)

Base problem: [sikhonow.in/sql-practice/reporting-chain-recursive-cte](https://sikhonow.in/sql-practice/reporting-chain-recursive-cte)

- Add a path column like 'Priya Raman > Harini Subramaniam > Sana Mirza'.
- Count the total team size under every manager in the company.
- How would you protect the query from an infinite loop if the data had a cycle by mistake?

## Top 2 CGPAs per Branch (Ties Included) (Medium)

Base problem: [sikhonow.in/sql-practice/top-2-cgpa-per-branch-dense-rank](https://sikhonow.in/sql-practice/top-2-cgpa-per-branch-dense-rank)

- What changes if the rule is 'top 2 students' using RANK instead of DENSE_RANK?
- Show each student's gap to the branch topper using MAX() OVER (PARTITION BY branch).
- Find the branch with the highest average CGPA among its top 2 levels.

## Running Total of UPI Spend per User (Medium)

Base problem: [sikhonow.in/sql-practice/running-total-upi-spend-per-user](https://sikhonow.in/sql-practice/running-total-upi-spend-per-user)

- Flag the first transaction where each user's running total crosses ₹1,000.
- Show each transaction's share of that user's total monthly spend.
- Rewrite the window with an explicit frame: ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW.

## Month-over-Month GMV Growth With Missing Months (Hard)

Base problem: [sikhonow.in/sql-practice/monthly-gmv-mom-growth-with-gaps](https://sikhonow.in/sql-practice/monthly-gmv-mom-growth-with-gaps)

- Add a 3-month moving average of GMV.
- Compute year-over-year growth with LAG(gmv, 12) on two years of data.
- Generate the month list without recursion if your database has generate_series (PostgreSQL).

## 7-Day Moving Average With Missing Days (Hard)

Base problem: [sikhonow.in/sql-practice/seven-day-moving-average-rides](https://sikhonow.in/sql-practice/seven-day-moving-average-rides)

- Return avg_7d only when at least 5 of the 7 days have data, otherwise NULL.
- Alternatively, build a calendar spine and treat missing days as 0 rides. When is that the right choice?
- Compute the 7-day moving average per city when the table holds several cities.

## Longest Daily Practice Streak (Gaps and Islands) (Hard)

Base problem: [sikhonow.in/sql-practice/longest-practice-streak-gaps-and-islands](https://sikhonow.in/sql-practice/longest-practice-streak-gaps-and-islands)

- Show each student's current streak as of 2026-11-12 (it must end on that date or the day before).
- List every streak of 3 or more days, not just the longest.
- Solve the same problem with LAG: flag a new streak when the previous date is not exactly one day earlier, then use a running SUM of the flags.

## Latest Status of Each Order (Deduplicate History) (Medium)

Base problem: [sikhonow.in/sql-practice/latest-order-status-row-number](https://sikhonow.in/sql-practice/latest-order-status-row-number)

- How long did each delivered order take from PLACED to DELIVERED?
- Find orders whose latest status is SHIPPED and that were last updated more than 3 days ago.
- Write the same query with a correlated subquery on MAX(updated_at). What happens if two rows have the same timestamp?

## Orders and Revenue per Month (Easy)

Base problem: [sikhonow.in/sql-practice/orders-per-month-strftime](https://sikhonow.in/sql-practice/orders-per-month-strftime)

- Show months with no orders as 0 (between 2025-11 and 2026-11).
- Revenue by day of the week using strftime('%w').
- Average order value per month, rounded to 2 decimals.

## Average Delivery Time in Minutes (Medium)

Base problem: [sikhonow.in/sql-practice/average-delivery-time-minutes-julianday](https://sikhonow.in/sql-practice/average-delivery-time-minutes-julianday)

- What share of each restaurant's orders took longer than 40 minutes?
- Average delivery time by hour of the day the order was placed.
- Show the slowest single order per restaurant with its order_id.

## Monthly Cohort Retention (Next-Month Repeat Rate) (Hard)

Base problem: [sikhonow.in/sql-practice/monthly-cohort-retention](https://sikhonow.in/sql-practice/monthly-cohort-retention)

- Extend it to month 1, month 2 and month 3 retention in separate columns.
- Define retention as 'ordered again within 30 days of the first order' instead of the next calendar month.
- Compute the average number of orders per customer in each cohort's first 60 days.
