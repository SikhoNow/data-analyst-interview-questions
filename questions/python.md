# Python interview questions for data analysts

8 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. Why is df.apply(func, axis=1) slow, and what would you use instead?

<details>
<summary>Show answer</summary>

It calls a Python function once per row, so you lose pandas' optimised NumPy operations. Use vectorised column operations, np.where or np.select for conditions, the .str and .dt accessors, and map or merge for lookups.

</details>

Topic: **apply**. Concept explained with an example: [sikhonow.in/glossary/pandas-apply](https://sikhonow.in/glossary/pandas-apply)

## 2. What is the difference between a Series and a DataFrame?

<details>
<summary>Show answer</summary>

A Series is one-dimensional: a single column of values with an index. A DataFrame is two-dimensional: a collection of Series sharing the same index, one per column. df["amount"] returns a Series; df[["amount"]] returns a one-column DataFrame.

</details>

Topic: **DataFrame**. Concept explained with an example: [sikhonow.in/glossary/dataframe](https://sikhonow.in/glossary/dataframe)

## 3. How would you remove duplicates in SQL, keeping the latest row per key?

<details>
<summary>Show answer</summary>

Number rows per key with ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY received_at DESC) in a CTE, then keep rows where the number is 1. In pandas: sort by received_at and call drop_duplicates(subset="txn_id", keep="last").

</details>

Topic: **drop_duplicates**. Concept explained with an example: [sikhonow.in/glossary/drop-duplicates](https://sikhonow.in/glossary/drop-duplicates)

## 4. What is the difference between agg, transform and apply after a groupby?

<details>
<summary>Show answer</summary>

agg reduces each group to one row of summary values. transform returns a same-length result aligned to the original rows, which is useful for group shares or group-wise filling. apply runs any function on each group's sub-DataFrame; it is the most flexible but the slowest, so prefer agg or transform when they fit.

</details>

Topic: **groupby**. Concept explained with an example: [sikhonow.in/glossary/pandas-groupby](https://sikhonow.in/glossary/pandas-groupby)

## 5. On a default index, how many rows do df.loc[0:2] and df.iloc[0:2] return?

<details>
<summary>Show answer</summary>

df.loc[0:2] returns 3 rows (labels 0, 1 and 2, end inclusive). df.iloc[0:2] returns 2 rows (positions 0 and 1, end exclusive).

</details>

Topic: **loc vs iloc**. Concept explained with an example: [sikhonow.in/glossary/loc-vs-iloc](https://sikhonow.in/glossary/loc-vs-iloc)

## 6. How do you find rows in DataFrame A that are not in DataFrame B?

<details>
<summary>Show answer</summary>

Left-merge A with B using indicator=True and keep rows where _merge == "left_only". For a single key column, A[~A["key"].isin(B["key"])] also works.

</details>

Topic: **merge**. Concept explained with an example: [sikhonow.in/glossary/pandas-merge](https://sikhonow.in/glossary/pandas-merge)

## 7. How do you check for and handle missing values in a DataFrame?

<details>
<summary>Show answer</summary>

Check with df.isna().sum() for counts or df.isna().mean() for shares. Then decide per column: drop with dropna if the rows are few and random; fill with fillna using a value that matches the meaning (0, 'Unknown', the median, or ffill for time series); or add an indicator column. Document the choice and its impact.

</details>

Topic: **NaN (missing values)**. Concept explained with an example: [sikhonow.in/glossary/nan-handling](https://sikhonow.in/glossary/nan-handling)

## 8. What is the difference between pivot and pivot_table in pandas?

<details>
<summary>Show answer</summary>

pivot only reshapes: each index and column pair must be unique, or it raises a ValueError. pivot_table aggregates duplicates with aggfunc (default mean) and supports fill_value and margins. Use pivot_table for summaries.

</details>

Topic: **pivot_table**. Concept explained with an example: [sikhonow.in/glossary/pandas-pivot-table](https://sikhonow.in/glossary/pandas-pivot-table)
