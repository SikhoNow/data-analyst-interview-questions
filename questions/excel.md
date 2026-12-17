# Excel interview questions for data analysts

10 questions with model answers. Try to answer out loud before opening each answer.

[Back to all topics](../README.md)

## 1. What does $A2 mean, and when would you use it?

<details>
<summary>Show answer</summary>

Column A is fixed and the row is relative. Use it when a formula is copied across columns but should always read column A (for example a store name), while still moving down the rows.

</details>

Topic: **Absolute vs relative reference**. Concept explained with an example: [sikhonow.in/glossary/absolute-reference](https://sikhonow.in/glossary/absolute-reference)

## 2. How do you highlight duplicate values in a column?

<details>
<summary>Show answer</summary>

Home → Conditional Formatting → Highlight Cells Rules → Duplicate Values. Or use a formula rule such as =COUNTIF($A$2:$A$500, A2)>1, which you can extend to several columns with COUNTIFS.

</details>

Topic: **Conditional formatting**. Concept explained with an example: [sikhonow.in/glossary/conditional-formatting](https://sikhonow.in/glossary/conditional-formatting)

## 3. How do you count unique customers in Excel?

<details>
<summary>Show answer</summary>

In Excel 365, =COUNTA(UNIQUE(range)), wrapped in FILTER if there are blanks. In older versions, =SUMPRODUCT(1/COUNTIF(range, range)) works for a range without blanks, or use a pivot table with Distinct Count after adding the data to the Data Model.

</details>

Topic: **COUNTIFS**. Concept explained with an example: [sikhonow.in/glossary/countifs](https://sikhonow.in/glossary/countifs)

## 4. How would you make a dropdown that updates automatically when new options are added?

<details>
<summary>Show answer</summary>

Keep the options in an Excel Table column, create a named range (Formulas → Name Manager) that refers to that column, for example ModeList = Modes[Mode], and use =ModeList as the List source. Rows added to the table then appear in the dropdown.

</details>

Topic: **Data validation**. Concept explained with an example: [sikhonow.in/glossary/data-validation](https://sikhonow.in/glossary/data-validation)

## 5. Write a two-way lookup without XLOOKUP.

<details>
<summary>Show answer</summary>

=INDEX(data_grid, MATCH(row_label, row_headers, 0), MATCH(col_label, col_headers, 0)). The first MATCH gives the row position, the second gives the column position, and INDEX returns the value at their intersection.

</details>

Topic: **INDEX MATCH**. Concept explained with an example: [sikhonow.in/glossary/index-match](https://sikhonow.in/glossary/index-match)

## 6. Your pivot shows 'Count of Amount' instead of 'Sum of Amount'. Why?

<details>
<summary>Show answer</summary>

Excel defaults to Count when the column contains text or blank cells, often numbers stored as text in an export. Clean the column into real numbers, refresh, then change Value Field Settings to Sum.

</details>

Topic: **Pivot table**. Concept explained with an example: [sikhonow.in/glossary/pivot-table](https://sikhonow.in/glossary/pivot-table)

## 7. What is the difference between Merge and Append in Power Query?

<details>
<summary>Show answer</summary>

Merge joins two tables side by side on matching key columns, like a SQL JOIN, with join kinds such as left outer, inner and left anti. Append stacks tables with the same columns on top of each other, like UNION ALL.

</details>

Topic: **Power Query**. Concept explained with an example: [sikhonow.in/glossary/power-query](https://sikhonow.in/glossary/power-query)

## 8. What is the difference between SUMIF and SUMIFS?

<details>
<summary>Show answer</summary>

SUMIF takes one condition and puts the sum range last: SUMIF(range, criteria, [sum_range]). SUMIFS takes one or more conditions and puts the sum range first. Since SUMIFS also works with one condition, using it everywhere avoids mixing up the argument order.

</details>

Topic: **SUMIFS**. Concept explained with an example: [sikhonow.in/glossary/sumifs](https://sikhonow.in/glossary/sumifs)

## 9. Your VLOOKUP returns #N/A even though you can see the value in the table. Why?

<details>
<summary>Show answer</summary>

Usually a type mismatch (a number stored as text), extra spaces (fix with TRIM), the lookup value not being in the first column of the range, or a range that shifted when the formula was copied because it was not locked with $ signs.

</details>

Topic: **VLOOKUP**. Concept explained with an example: [sikhonow.in/glossary/vlookup](https://sikhonow.in/glossary/vlookup)

## 10. Why is XLOOKUP preferred over VLOOKUP?

<details>
<summary>Show answer</summary>

Exact match by default; it can return columns to the left of the lookup column; it does not break when columns are inserted, because it references the return range instead of a column number; it has a built-in if_not_found; it can search bottom-up; and it can return several columns. The downside is that Excel 2019 and earlier do not support it.

</details>

Topic: **XLOOKUP**. Concept explained with an example: [sikhonow.in/glossary/xlookup](https://sikhonow.in/glossary/xlookup)
