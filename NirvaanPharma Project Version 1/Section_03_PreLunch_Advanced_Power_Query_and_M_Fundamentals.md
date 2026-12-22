# Section 03 — Advanced Power Query and M Fundamentals

*Nirvaan Pharma Ltd · Power BI learner workbook · Fictional case study*

## 🎯 What you will learn

Combine regional data, match products to discounts, reshape monthly figures and summarise transactions. Then inspect the M code that Power Query generates and change a filter yourself.

## 🗂️ Practice resources

| File or folder | What to use |
|---|---|
| `Classwork Files/ClassWork-2 (Power Query).pbix` | Existing Power Query exercises |
| `Classwork Files/ClassWork-5 (M Language).pbix` | M language examples |
| `PracticeData.xlsx` | `South1`, `West1`, `East1`, `North1` and `North1 (NULL)` |
| `JoinAppendTables.xlsx` | `Product`, `ProductDiscount`, `TableSheet1`, `TableSheet2` and `TableSheet3` |
| `DataSources/IrisData/` | Files for folder consolidation |
| `NirvaanPharma_DW.xlsx` | Later practice with plant, inventory, production and quality extracts |

Work on a copy of the PBIX. Open **Home → Transform data** to enter Power Query Editor. Click any **Applied Step** to inspect its result. If the practice files are unavailable, you can still complete the examples in Sections 6, 7 and 12.

## 🧭 Learning path

| No. | Topic | Practice source |
| --- | --- | --- |
| 1 | Append Queries | Regional sheets in PracticeData.xlsx |
| 2 | Append with schema issue | North1 (NULL) |
| 3 | Merge Queries | Product + ProductDiscount |
| 4 | Join types | JoinAppendTables.xlsx |
| 5 | Pivot / Unpivot | Regional/sales-style tables |
| 6 | Group By | Existing practice queries |
| 7 | Folder consolidation | DataSources/IrisData/ |
| 8 | Parameters | Reusable source/path concept |
| 9 | Query Dependencies | Existing Power Query queries |
| 10 | M fundamentals | ClassWork-5 (M Language).pbix |
| 11 | Advanced Editor | Simple M query |

## 📚 1. Append or merge?

| Operation | What happens | When to use it |
|---|---|---|
| **Append** | Stacks rows and aligns columns by name | Combine files from different months, regions or plants |
| **Merge** | Matches rows by key and lets you expand related fields | Add a discount to each matching product |

**Quick decision** · If the next file contains more transactions, append it. If it describes existing transactions, look for a key and merge.

## 💻 2. Append regional queries

1. In Power BI Desktop, choose **Home → Get data → Excel workbook**. Open `PracticeData.xlsx`.
2. Select `South1`, `West1`, `East1` and `North1`. Choose **Transform Data**.
3. Check the headers, data types and meaning of each row. Keep transaction rows separate from summary totals.
4. In Power Query Editor, select a regional query. Choose **Home → Append Queries → Append Queries as New**.
5. Select **Three or more tables**. Include each regional query exactly once and select **OK**.
6. Rename the result `AllRegions`.

**✅ Check** · The row count should equal the sum of the four input counts. If two columns contain the same kind of data, compare their names and spelling.

## 🔍 3. Investigate missing values

1. Import `North1 (NULL)` from the same workbook. Compare its headers and values with `North1`.
2. Create a separate test append using the first three regions and `North1 (NULL)` in place of `North1`. Leave `AllRegions` unchanged.
3. Check whether an entire field is missing from one source or just a few cells are blank.

**Why it matters** · If one query lacks a column, Power Query fills that column with `null` for its rows. An unknown quantity may differ from a confirmed zero. Replace missing values only when a business rule supports the change.

## 💻 4. Merge products and discounts

1. Import `Product` and `ProductDiscount` from `JoinAppendTables.xlsx`.
2. Identify the product key in each query. Make sure both keys use compatible data types and comparable values.
3. Select `Product` and choose **Home → Merge Queries → Merge Queries as New**.
4. Choose `ProductDiscount` as the second table. Select the matching key in both previews.
5. Choose **Left Outer** and select **OK**. Expand the new table column and select the discount fields you need.
6. Rename the result `ProductsWithDiscount`.

**✅ Check** · Every original product should remain. If the number of rows increases after expansion, check whether the discount table contains multiple matches per product. An unmatched product will have a null discount.

## 📚 5. Compare six join types

**Figure S03-01 · Which keys survive a merge?**

Suppose the first table contains keys **A, B, C** and the second contains **B, C, D**. Each key appears once per table.

| Join | Rows retained | Keys represented |
|---|---|---|
| Left Outer | All first-table rows with available matches | A, B, C |
| Right Outer | All second-table rows with available matches | B, C, D |
| Full Outer | Matched and unmatched rows from both tables | A, B, C, D |
| Inner | Matches only | B, C |
| Left Anti | First-table rows without a match | A |
| Right Anti | Second-table rows without a match | D |

**Try it** · Repeat the product merge as a new query with **Left Anti**. Each result identifies a product without a matching discount record.

## 💻 6. Pivot and unpivot

**Figure S03-02 · Convert monthly columns into rows**

Use a wide practice table or create this example with **Home → Enter data**. Name the query `MonthlySales`.

| Product | Jan | Feb |
|---|---:|---:|
| A | 10 | 15 |
| B | 20 | 25 |

1. Select **Product** as the identifier that must stay in place.
2. Choose **Transform → Unpivot Columns → Unpivot Other Columns**.
3. Rename `Attribute` to `Month` and `Value` to `Units`.
4. Set Month to **Text** and Units to **Whole Number**.

| Product | Month | Units |
|---|---|---:|
| A | Jan | 10 |
| A | Feb | 15 |
| B | Jan | 20 |
| B | Feb | 25 |

**✅ Check** · The result contains four rows and 70 units. You can now filter by month using one field.

**Reverse the exercise** · Duplicate the unpivoted query. In the duplicate, select **Month → Transform → Pivot Column**. Choose **Units** as the values column and **Sum** as the aggregation. Confirm that Jan and Feb return as columns.

## 💻 7. Group By and aggregation

Group By changes what one row represents. In the example above, each row describes a product in a month. After grouping, each row describes one product across both months.

1. Right-click the unpivoted `MonthlySales` query and select **Reference**. Rename the reference `ProductSummary`.
2. Select **Transform → Group By**. Use **Basic** for one grouping field and a single calculation. Choose **Advanced** for this exercise.
3. Group by **Product**. Add the following aggregations and select **OK**.

| New column | Operation | Source column |
|---|---|---|
| Monthly rows | Count Rows | No column needed |
| Total units | Sum | Units |
| Average units | Average | Units |
| Lowest units | Minimum | Units |
| Highest units | Maximum | Units |

**✅ Check your result**

| Product | Monthly rows | Total units | Average units | Lowest units | Highest units |
|---|---:|---:|---:|---:|---:|
| A | 2 | 25 | 12.5 | 10 | 15 |
| B | 2 | 45 | 22.5 | 20 | 25 |

Repeat with a reference to `AllRegions`. Choose a category and a numeric field. Verify that grouping preserves the overall sum.

## 📂 8. Consolidate files from a folder

1. In Power BI Desktop, choose **Home → Get data → Folder**. Browse to `DataSources/IrisData/`.
2. Inspect the file list. Use **Combine & Transform Data** if all files belong together. Otherwise choose **Transform Data**, filter out unrelated files and use **Combine Files** on the Content column.
3. Select a representative sample file and check the preview. Confirm the correct file structure and headers.
4. Inspect the sample-file query and generated helper function. Power Query applies the sample transformations to each included file.
5. In the combined result, check source filenames, column types and errors.

**✅ Check** · Confirm that rows from each expected file appear. A new compatible file should contribute rows on refresh. Check for extra files and repeated header rows if totals are too high.

## ⚙️ 9. Use a folder parameter

A parameter lets you change a folder path once when the files move.

1. In Power Query Editor, select **Home → Manage Parameters → New Parameter**.
2. Enter `DataFolderPath` as the name. Set the type to **Text** and the current value to the full path of your IrisData folder.
3. Select the combined query’s **Source** step. Turn on **View → Formula Bar**. If the step uses `Folder.Files`, replace only the quoted folder path with the parameter name. The formula bar should read as follows.

```powerquery
= Folder.Files(DataFolderPath)
```

4. Refresh the preview. Confirm that the same files appear. If the path is invalid, check the parameter’s current value and folder permissions.

You can also use parameters for filter thresholds and environment-specific settings.

## 🔗 10. Trace query dependencies

1. Open **View → Query Dependencies** in Power Query Editor.
2. Find `MonthlySales` and its reference `ProductSummary`. Predict what happens if you rename Units in the source.
3. Follow the regional queries into `AllRegions`. Locate the folder helper queries and the combined result.

**✅ Check** · Identify a downstream query that could fail if you remove a required column. Check dependencies before deleting or renaming a source.

## 📚 11. Read a Power Query M expression

Power Query generates M as you apply transformations. Select a step to see its expression in the **Formula Bar**. Open **Home → Advanced Editor** to see the complete query.

```powerquery
let
    Step1 = 10,
    Step2 = Step1 + 5,
    Step3 = Step2 * 2
in
    Step3
```

The result is **30**. Change only the expression after `in` to `Step2` and the result becomes **15**.

| Element | Meaning |
|---|---|
| `let` | Introduces named expressions |
| Step names | Refer to intermediate results |
| Comma | Separates steps. Omit it after the final definition |
| `in` | Selects the expression to return |
| `each` | Defines a shorthand function, often used for a row condition |
| `#"Changed Type"` | Quotes a step name containing a space |

## 💻 12. Run an M query in Advanced Editor

Open `Classwork Files/ClassWork-5 (M Language).pbix` or use a blank Power BI Desktop file.

1. Open Power Query Editor. Choose **Home → New Source → Blank Query**.
2. Rename the query `PositiveQuantity`. Open **Home → Advanced Editor**.
3. Replace the existing query with the complete block below and select **Done**.

**Figure S03-03 · M query from source to filtered result**

```powerquery
let
    Source = #table(
        {"Product", "Qty"},
        {
            {"Product A", 10},
            {"Product B", 20},
            {"Product C", 0}
        }
    ),
    #"Changed Type" =
        Table.TransformColumnTypes(
            Source,
            {{"Product", type text}, {"Qty", Int64.Type}}
        ),
    #"Filtered Rows" =
        Table.SelectRows(
            #"Changed Type",
            each [Qty] > 0
        )
in
    #"Filtered Rows"
```

| Step | What to look for |
|---|---|
| `Source` | `#table` creates three product rows |
| `#"Changed Type"` | `Table.TransformColumnTypes` sets Product to text and Qty to a whole number |
| `#"Filtered Rows"` | `Table.SelectRows` keeps rows where `each [Qty] > 0` is true |
| `in` | Returns the filtered table |

**✅ Expected result**

| Product | Qty |
|---|---:|
| Product A | 10 |
| Product B | 20 |

**Try it** · Change `> 0` to `>= 0`. Product C should appear with quantity zero. Restore the original condition and confirm that two rows remain.

## 💡 13. Edit M with confidence

1. Apply a standard transformation using the Power Query menus.
2. Read the generated step in the Formula Bar. Use meaningful step names.
3. Change one expression at a time in Advanced Editor. Check the result before continuing.
4. If the query fails, inspect the first failing step. Check commas, spelling, letter case and references to renamed columns or steps.

## 🧩 Hands-on challenge

- [ ] Append South1, West1, East1, and North1.
- [ ] Rename the result AllRegions.
- [ ] Merge Product with ProductDiscount.
- [ ] Use a Left Outer join.
- [ ] Perform one Unpivot operation.
- [ ] Apply Group By using one suitable categorical field and at least two aggregations.
- [ ] Review Query Dependencies.
- [ ] Open the Formula Bar and identify one generated M step.
- [ ] Open Advanced Editor and locate the let and in keywords.
- [ ] Run the simple M example.
- [ ] Close & Apply.

## 🔁 Recap

Append combines rows. Merge connects matching records. Pivot and Unpivot change the shape of a table. Group By changes its level of detail. Folder queries and parameters make repeated imports easier to maintain. Query Dependencies and M help you trace and troubleshoot each transformation.

## 📝 Knowledge check — 12 MCQs

Choose one answer before expanding each explanation.

### 🔴 Q1. What is the main purpose of Append Queries?

A. To add rows from similar tables <br>
B. To create report pages <br>
C. To create DAX measures <br>
D. To publish a report <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. To add rows from similar tables**

Append stacks rows and aligns fields by column name.

</details>

### 🔴 Q2. What is the main purpose of Merge Queries?

A. To add report pages <br>
B. To combine tables using matching columns <br>
C. To delete all duplicates <br>
D. To publish data to Power BI Service <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. To combine tables using matching columns**

Merge uses matching key values to connect related records.

</details>

### 🔴 Q3. Which join keeps all rows from the first table and matching rows from the second?

A. Inner <br>
B. Left Outer <br>
C. Left Anti <br>
D. Right Anti <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. Left Outer**

A left outer join retains every row from the first table, even without a match.

</details>

### 🔴 Q4. Which join is useful for finding records in the first table that have no match in the second?

A. Full Outer <br>
B. Inner <br>
C. Left Anti <br>
D. Right Outer <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. Left Anti**

A left anti join isolates unmatched rows from the first table.

</details>

### 🔴 Q5. What does Unpivot usually do?

A. Converts repeated columns into attribute-value rows <br>
B. Converts every row into a report page <br>
C. Deletes all text fields <br>
D. Creates a database relationship <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. Converts repeated columns into attribute-value rows**

Unpivot turns headings such as Jan and Feb into values in an attribute column.

</details>

### 🔴 Q6. When is the Folder connector particularly useful?

A. When repeatedly combining similarly structured files <br>
B. When creating a DAX measure <br>
C. When designing a dashboard background <br>
D. When defining row-level security <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. When repeatedly combining similarly structured files**

The sample transformation can be applied to each compatible file in the folder.

</details>

### 🔴 Q7. What is an important requirement before merging two columns?

A. They should have compatible data types and comparable values <br>
B. They must use different names <br>
C. They must contain only images <br>
D. They must be hidden from Power BI <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. They should have compatible data types and comparable values**

Compatible types and consistently formatted keys help equivalent values match.

</details>

### 🔴 Q8. What is the main purpose of Group By in Power Query?

A. To summarize rows using selected grouping fields and aggregations <br>
B. To create report-page navigation <br>
C. To publish data to Power BI Service <br>
D. To create relationships between semantic-model tables <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. To summarize rows using selected grouping fields and aggregations**

Group By returns a summary for each combination of grouping values.

</details>

### 🔴 Q9. What does Query Dependencies help users understand?

A. How queries depend on and reference one another <br>
B. The color of each report page <br>
C. The user's Power BI license <br>
D. The size of the Windows taskbar <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. How queries depend on and reference one another**

The diagram shows which queries supply data to other queries.

</details>

### 🔴 Q10. Which keyword starts a standard M expression block?

A. begin <br>
B. let <br>
C. select <br>
D. start <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. let**

The `let` keyword introduces named expressions that later steps can use.

</details>

### 🔴 Q11. What does the `in` keyword do in a typical M query?

A. Returns the final expression or step <br>
B. Deletes the source <br>
C. Creates a Power BI workspace <br>
D. Opens the Navigator window <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. Returns the final expression or step**

The expression after `in` determines the returned result. It can refer to an earlier step.

</details>

### 🔴 Q12. What is the recommended approach for beginners working with M?

A. Write every transformation manually in M from the start <br>
B. Use the UI first and inspect the generated M code <br>
C. Avoid Power Query transformations completely <br>
D. Replace all source data with Enter Data <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. Use the UI first and inspect the generated M code**

Inspecting generated M connects familiar actions with the code that performs them.

</details>

---

## ➡️ Next session

**Section 04 — Data Modeling and Star Schema Design**

Use your prepared tables to explore facts, dimensions, relationships, cardinality, filter direction and date tables.
