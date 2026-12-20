# Self-assessment

*Nirvaan Pharma Ltd · Power BI hands-on project*

Choose one answer per question. Open **Answer & Explanation** after making your choice. Award yourself one point for each correct response.

### 🔴 Q1. Which field should filter all four pages by site?

A. FactProduction[PlantKey] <br>
B. DimPlant[PlantName] <br>
C. DimEquipment[EquipmentName] <br>
D. DimWarehouse[WarehouseName] <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. DimPlant[PlantName]**

DimPlant has an active relationship to each of the five fact tables.

</details>

### 🔴 Q2. Why merge DimBatch into FactQualityTest?

A. To replace test dates <br>
B. To remove retests <br>
C. To retrieve the plant for each batch <br>
D. To calculate inventory value <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. To retrieve the plant for each batch**

The test record has a BatchKey. The matching batch supplies the missing PlantKey.

</details>

### 🔴 Q3. What should you check if the merge increases the number of test rows?

A. The batch lookup key may occur more than once <br>
B. The card uses display units <br>
C. The slicer is a dropdown <br>
D. The role name is too long <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. The batch lookup key may occur more than once**

Multiple lookup matches can duplicate a test when you expand the merged column.

</details>

### 🔴 Q4. Which date key drives the production trend in this model?

A. ReleaseDateKey <br>
B. ExpiryDateKey <br>
C. SnapshotDateKey <br>
D. ManufactureDateKey <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. ManufactureDateKey**

The active date relationship groups output by when the batch was manufactured.

</details>

### 🔴 Q5. Which calculation gives overall production yield?

A. Good units divided by produced units <br>
B. Produced units divided by planned units <br>
C. Rejected units divided by good units <br>
D. The average of product yields without weights <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. Good units divided by produced units**

Dividing the two totals gives every produced unit equal weight.

</details>

### 🔴 Q6. A product has 1,000 planned units and 940 produced units. What is its Plan Gap?

A. 60 <br>
B. 940 <br>
C. −60 <br>
D. 1,940 <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. −60**

Subtract the plan from actual output. A negative value indicates a shortfall.

</details>

### 🔴 Q7. What does plan attainment of 98.90% mean?

A. 98.90% of tests passed <br>
B. Output reached 98.90% of planned units <br>
C. 98.90% of stock was released <br>
D. Rejects were 98.90% of output <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. Output reached 98.90% of planned units**

Plan attainment compares produced units with planned units.

</details>

### 🔴 Q8. Why select one inventory snapshot?

A. To hide invalid products <br>
B. To remove all expired batches <br>
C. To convert units to currency <br>
D. To avoid counting continuing stock repeatedly <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. To avoid counting continuing stock repeatedly**

Each snapshot records a closing balance that may include units seen in earlier snapshots.

</details>

### 🔴 Q9. Which date determines the expiry band for a historical snapshot?

A. The date you open the report <br>
B. The batch release date <br>
C. The selected snapshot date <br>
D. The earliest production date <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. The selected snapshot date**

Comparing expiry against the historical balance date makes the classification reproducible.

</details>

### 🔴 Q10. A batch expires exactly on the snapshot date. Which band applies in this exercise?

A. Due within 90 days <br>
B. Expired <br>
C. Later <br>
D. Check date <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. Due within 90 days**

The exercise includes the snapshot date in the due band. Only earlier expiry dates count as expired.

</details>

### 🔴 Q11. How can the batch table show only due-soon stock while cards retain the full balance?

A. Filter the entire report <br>
B. Filter only the batch table visual <br>
C. Delete other rows in Power Query <br>
D. Filter the entire page <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. Filter only the batch table visual**

A visual-level filter changes only the target visual.

</details>

### 🔴 Q12. Which quality test outcomes appear in the workbook?

A. Open and Closed <br>
B. Good and Rejected <br>
C. Planned and Actual <br>
D. Pass, Fail and OOS <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. Pass, Fail and OOS**

The workbook keeps Fail and out-of-specification results as distinct categories.

</details>

### 🔴 Q13. What does Test Count measure?

A. Distinct manufactured batches <br>
B. Open deviations <br>
C. Recorded test rows including retests <br>
D. Number of test types <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. Recorded test rows including retests**

COUNTROWS counts each result record even when a batch has several tests.

</details>

### 🔴 Q14. Which field identifies unresolved deviation cases?

A. FactBatchDeviation[DeviationStatus] <br>
B. FactQualityTest[ResultStatus] <br>
C. DimBatch[BatchStatus] <br>
D. DimProduct[ProductStatus] <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. FactBatchDeviation[DeviationStatus]**

Open is a case status. A test outcome alone cannot establish whether a case remains open.

</details>

### 🔴 Q15. Which visual helps identify the largest total equipment loss by reason?

A. A card showing total events <br>
B. A bar chart sorted by Lost Minutes descending for each reason <br>
C. A matrix of product yields <br>
D. A slicer of shift names <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. A bar chart sorted by Lost Minutes descending for each reason**

Ranking reasons by summed event losses places the largest contributor first.

</details>

### 🔴 Q16. Two reasons have the same total loss. Which measure reveals which one occurs more often?

A. Stock Units <br>
B. Yield % <br>
C. Plan Gap <br>
D. Stop Events <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. Stop Events**

The event count separates frequent smaller stops from less frequent larger ones.

</details>

### 🔴 Q17. Which feature keeps the same plant selected across pages?

A. Conditional formatting <br>
B. A date hierarchy <br>
C. Sync slicers <br>
D. Sort by column <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. Sync slicers**

Syncing the shared plant slicer carries the chosen site across the report.

</details>

### 🔴 Q18. Which field must be present in the source matrix and the Quality drill-through setup?

A. DimProduct[ProductName] <br>
B. FactProduction[ProductionID] <br>
C. DimDate[DateKey] <br>
D. DimEquipment[EquipmentCode] <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. DimProduct[ProductName]**

Using the same product field passes the selected product to the target page.

</details>

### 🔴 Q19. Why turn off Keep all filters for the product drill-through?

A. To remove all relationships <br>
B. To avoid passing unrelated production filters to the quality page <br>
C. To disable the product filter <br>
D. To delete the source page <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. To avoid passing unrelated production filters to the quality page**

The target should receive the chosen product without automatically inheriting a manufacture-month restriction.

</details>

### 🔴 Q20. How can you verify the Verna role in Power BI Desktop?

A. Select Verna in an ordinary slicer <br>
B. Hide the other plant names <br>
C. Sort the plant list <br>
D. Use View as and compare totals on all four pages <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. Use View as and compare totals on all four pages**

Viewing as the role tests whether the plant rule reaches every related fact table.

</details>

## 📌 Review your results

Revisit the relevant exercise for each missed question.

- Q1–4 · [Build the data model](Module-01_Data_Modeling.md)
- Q5–7 · [Production performance](Module-02_Production_Analytics.md)
- Q8–11 · [Inventory and expiry](Module-03_Inventory_and_Expiry.md)
- Q12–14 · [Quality tests and deviations](Module-04_Quality_and_Deviations.md)
- Q15–16 · [Equipment and downtime](Module-05_Equipment_and_Downtime.md)
- Q17–20 · [Connect and test the report](Module-06_Project_Consolidation.md)

---

[Project guide](README.md)
