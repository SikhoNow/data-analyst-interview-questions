# Business metrics interview questions for data analysts

8 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. AOV rose 12% but revenue is flat. What happened?

<details>
<summary>Show answer</summary>

Orders must have fallen by roughly 11%, since revenue = orders × AOV and 1.12 × 0.89 ≈ 1. Possible causes: a higher free-delivery threshold or minimum order putting off small-basket customers, fewer new customers (who often have smaller baskets), or a shift in the mix. Check orders, conversion and AOV by segment.

</details>

Topic: **AOV (average order value)**. Concept explained with an example: [sikhonow.in/glossary/aov](https://sikhonow.in/glossary/aov)

## 2. CAC went up 30% this quarter. What could explain it?

<details>
<summary>Show answer</summary>

Rising ad prices (for example during festive-season auctions), budget shifting to more expensive channels, falling conversion on landing pages or checkout, fewer organic or referral customers in the mix, a change in definition or attribution window, or lost tracking. I would split CAC by channel and by funnel step to find which.

</details>

Topic: **CAC (customer acquisition cost)**. Concept explained with an example: [sikhonow.in/glossary/cac](https://sikhonow.in/glossary/cac)

## 3. If monthly churn is 5%, what is the average customer lifetime, and what is annual churn?

<details>
<summary>Show answer</summary>

Roughly 1 ÷ 0.05 = 20 months, assuming churn stays constant. The share retained after a year is 0.95¹² ≈ 54%, so annual churn is about 46%, not 60%.

</details>

Topic: **Churn rate**. Concept explained with an example: [sikhonow.in/glossary/churn-rate](https://sikhonow.in/glossary/churn-rate)

## 4. Overall conversion dropped from 4% to 3.5%, but every segment's conversion is unchanged. How?

<details>
<summary>Show answer</summary>

A mix shift (an example of Simpson's paradox): a larger share of traffic now comes from a segment that converts less, such as new users from a paid campaign. Each segment converts as before, but the weighted average falls.

</details>

Topic: **Conversion rate**. Concept explained with an example: [sikhonow.in/glossary/conversion-rate](https://sikhonow.in/glossary/conversion-rate)

## 5. What is the difference between GMV and revenue for a marketplace?

<details>
<summary>Show answer</summary>

GMV is the total value of orders transacted on the platform. Revenue is what the platform earns from them: commission (take rate × GMV), fees and ads. A marketplace with ₹100 crore of GMV and a 15% take rate has about ₹15 crore of revenue.

</details>

Topic: **GMV (gross merchandise value)**. Concept explained with an example: [sikhonow.in/glossary/gmv](https://sikhonow.in/glossary/gmv)

## 6. Which KPIs would you track for a food delivery business?

<details>
<summary>Show answer</summary>

Orders and GMV for growth; conversion from app open to order for the funnel; average order value; on-time delivery rate and cancellation rate for quality; CAC and repeat or retention rate for efficiency and loyalty; and contribution margin per order for unit economics. I would pick a few per audience and define each one precisely.

</details>

Topic: **KPI (key performance indicator)**. Concept explained with an example: [sikhonow.in/glossary/kpi](https://sikhonow.in/glossary/kpi)

## 7. How would you estimate LTV for a food delivery app with no subscription?

<details>
<summary>Show answer</summary>

Use cohorts: for customers acquired in a given month, sum the actual contribution margin per customer by months since first order and track the cumulative curve. Extend it using observed retention for later months, cap it at 12 to 24 months, and segment by channel and city. Then compare each segment with its CAC.

</details>

Topic: **LTV (customer lifetime value)**. Concept explained with an example: [sikhonow.in/glossary/ltv](https://sikhonow.in/glossary/ltv)

## 8. Revenue grew 10% month over month for three months in a row. What is the total growth?

<details>
<summary>Show answer</summary>

1.1 × 1.1 × 1.1 − 1 ≈ 33.1%, not 30%, because growth compounds.

</details>

Topic: **MoM and YoY growth**. Concept explained with an example: [sikhonow.in/glossary/mom-yoy-growth](https://sikhonow.in/glossary/mom-yoy-growth)
