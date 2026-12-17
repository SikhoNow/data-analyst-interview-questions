# Statistics interview questions for data analysts

10 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. Your A/B test shows a 0.6 percentage point lift with p = 0.04. Would you ship it?

<details>
<summary>Show answer</summary>

Probably, if the test was planned (fixed sample size, one primary metric), the split ratio is as expected, guardrail metrics are healthy and even the low end of the confidence interval is worth it to the business. I would also check that the effect is not driven by one segment or one day, and weigh the cost of the change.

</details>

Topic: **A/B test**. Concept explained with an example: [sikhonow.in/glossary/ab-test](https://sikhonow.in/glossary/ab-test)

## 2. How would you build a monthly retention cohort table from an orders table?

<details>
<summary>Show answer</summary>

Find each customer's first order month (the cohort). For each order, compute months since the cohort month. Count distinct customers per cohort and month number, then divide by the cohort's month-0 count. Pivot cohorts into rows and month numbers into columns.

</details>

Topic: **Cohort analysis**. Concept explained with an example: [sikhonow.in/glossary/cohort-analysis](https://sikhonow.in/glossary/cohort-analysis)

## 3. Users who use feature X retain better. Should we push everyone to use X?

<details>
<summary>Show answer</summary>

Not yet. Users who adopt X may already be more engaged (selection bias). Check whether the pattern holds after controlling for prior activity, and ideally run an A/B test that nudges a random group towards X and compares their retention with a control group.

</details>

Topic: **Correlation vs causation**. Concept explained with an example: [sikhonow.in/glossary/correlation-vs-causation](https://sikhonow.in/glossary/correlation-vs-causation)

## 4. Checkout-to-payment conversion fell from 70% to 60% yesterday. How would you investigate?

<details>
<summary>Show answer</summary>

First confirm it is real: check tracking changes, app releases and data completeness. Then segment the drop by platform, app version, payment method, UPI app, city and new versus returning users to localise it. Check payment gateway error rates and any price or fee changes. Then estimate the revenue impact and share the findings with the owning team.

</details>

Topic: **Funnel analysis**. Concept explained with an example: [sikhonow.in/glossary/funnel-analysis](https://sikhonow.in/glossary/funnel-analysis)

## 5. When would you use the median instead of the mean?

<details>
<summary>Show answer</summary>

When the data is skewed or has outliers, such as income, order value, delivery time or session length, because the median is robust to extreme values. Use the mean when you need a number that ties to totals, or when the data is roughly symmetric.

</details>

Topic: **Mean, median and mode**. Concept explained with an example: [sikhonow.in/glossary/mean-median-mode](https://sikhonow.in/glossary/mean-median-mode)

## 6. How would you detect and treat outliers in order value data?

<details>
<summary>Show answer</summary>

Plot it (box plot or histogram), flag candidates with the IQR rule or business thresholds, then inspect the rows. Fix or drop confirmed errors, analyse genuine extreme customers separately or use robust statistics (median, percentiles, capping), and report the effect on the results.

</details>

Topic: **Outlier**. Concept explained with an example: [sikhonow.in/glossary/outlier](https://sikhonow.in/glossary/outlier)

## 7. Explain a p-value to a non-technical manager.

<details>
<summary>Show answer</summary>

If the change really did nothing, how often would we see a difference this big just by luck? A p-value of 0.02 means about 2 times in 100. Low means luck is an unlikely explanation, but it does not tell us how big or valuable the improvement is; the confidence interval does that.

</details>

Topic: **p-value**. Concept explained with an example: [sikhonow.in/glossary/p-value](https://sikhonow.in/glossary/p-value)

## 8. Why would you report P90 delivery time rather than the average?

<details>
<summary>Show answer</summary>

The average is dominated by the bulk of quick deliveries and hides the slow tail. P90 shows the experience of the worst-served 10% of orders, which drives complaints and churn, and it is far less distorted by a few extreme cases than the maximum.

</details>

Topic: **Percentile**. Concept explained with an example: [sikhonow.in/glossary/percentile](https://sikhonow.in/glossary/percentile)

## 9. What is the difference between retention rate and churn rate?

<details>
<summary>Show answer</summary>

Retention is the share of a starting group still active after a period; churn is the share that stopped. For the same group, period and definition of active, churn = 1 − retention. In products without subscriptions, churn needs an inactivity rule, such as no order in 60 days.

</details>

Topic: **Retention rate**. Concept explained with an example: [sikhonow.in/glossary/retention-rate](https://sikhonow.in/glossary/retention-rate)

## 10. What is the difference between variance and standard deviation?

<details>
<summary>Show answer</summary>

Variance is the average squared deviation from the mean, so it is in squared units (minutes squared). Standard deviation is its square root, back in the original units, which makes it easier to interpret and compare with the mean.

</details>

Topic: **Standard deviation**. Concept explained with an example: [sikhonow.in/glossary/standard-deviation](https://sikhonow.in/glossary/standard-deviation)
