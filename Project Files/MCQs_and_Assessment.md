# Self-assessment

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

Choose one answer per question. Open **Answer & Explanation** after making your choice. Award yourself one point for each correct response.

### 🔴 Q1. Which field should filter all four pages by site?

A. FactProduction[PlantKey] <br>
B. DimPlant[PlantName] <br>
C. DimEquipment[EquipmentName] <br>
D. DimWarehouse[WarehouseName] <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. DimPlant[PlantName]**

DimPlant has an active relationship to each of the six fact tables.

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

### 🔴 Q3. How many relationships should be active after Module 1?

A. 30 active with 4 inactive <br>
B. 34 active with 4 inactive <br>
C. 17 active with 6 inactive <br>
D. 26 active with 8 inactive <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. 30 active with 4 inactive**

The model has 34 links. Four alternative date paths stay inactive until needed.

</details>

### 🔴 Q4. Which DAX function applies the release-date relationship for one calculation?

A. COUNTROWS <br>
B. DIVIDE <br>
C. REMOVEFILTERS <br>
D. USERELATIONSHIP <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. USERELATIONSHIP**

Inside CALCULATE this function activates the existing release-date path for the measure.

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

### 🔴 Q6. Which breakdown matches the Annual Operating Plan?

A. Daily by machine <br>
B. By individual batch <br>
C. Monthly by product and plant <br>
D. By test result <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. Monthly by product and plant**

The monthly target has no allocation to individual machines, batches or days.

</details>

### 🔴 Q7. Which month begins FY2025-26 in the project?

A. January 2025 <br>
B. April 2025 <br>
C. March 2026 <br>
D. April 2026 <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. April 2025**

The April to March calendar restarts the fiscal cumulative total in April.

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

### 🔴 Q11. How do you calculate near-expiry exposure as a share of stock value for one plant?

A. Divide by all plants combined <br>
B. Remove only the expiry-band filter from the denominator <br>
C. Divide by unit count <br>
D. Sum every monthly snapshot <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**B. Remove only the expiry-band filter from the denominator**

Keeping plant and snapshot filters makes the comparison meaningful for the selected balance.

</details>

### 🔴 Q12. Why can 460 deviations affect only 297 batches?

A. Every batch has a single case <br>
B. Cases are test rows <br>
C. Each batch is a plant <br>
D. Several cases can refer to one batch <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. Several cases can refer to one batch**

DISTINCTCOUNT of BatchKey counts each affected batch once.

</details>

### 🔴 Q13. Why is the all-tests-passed batch percentage lower than the test pass rate here?

A. All retests were deleted <br>
B. Test rows and batches are identical <br>
C. One non-passing result disqualifies a batch from the all-pass count <br>
D. AOP excludes failed tests <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. One non-passing result disqualifies a batch from the all-pass count**

A batch can have many passes and one OOS result. It still fails the all-pass condition.

</details>

### 🔴 Q14. How do you count closures in a selected month?

A. Use closure date and require Closed status <br>
B. Count every populated closure key <br>
C. Use only the reported month <br>
D. Sum closure age <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**A. Use closure date and require Closed status**

All 55 open cases have populated closure keys. The status check prevents false closures.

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

### 🔴 Q16. Which measure gives the share of loss caused by unplanned stops?

A. Stop Events divided by Lost Minutes <br>
B. Planned minutes divided by event count <br>
C. Total events divided by planned events <br>
D. Unplanned minutes divided by total lost minutes <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**D. Unplanned minutes divided by total lost minutes**

Using the same unit for both amounts gives a 69.72% share across all events.

</details>

### 🔴 Q17. How can a learner switch a matrix between good and rejected units?

A. Change plant security <br>
B. Create an inactive date relationship <br>
C. Use a field parameter with both measures <br>
D. Turn on automatic date hierarchies <br>

<details>
<summary><b>Answer & Explanation</b></summary>

**C. Use a field parameter with both measures**

A field parameter lets the slicer select the measure displayed in the matrix.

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

For each missed answer, open the matching module below. Repeat the relevant check with the stated filters, then explain the result in your own words.

- Q1–4 · [Build the data model](Module-01_Data_Modeling.md)
- Q5–7 · [Production performance](Module-02_Production_Analytics.md)
- Q8–11 · [Inventory and expiry](Module-03_Inventory_and_Expiry.md)
- Q12–14 · [Quality tests and deviations](Module-04_Quality_and_Deviations.md)
- Q15–16 · [Equipment and downtime](Module-05_Equipment_and_Downtime.md)
- Q17–20 · [Connect and test the report](Module-06_Project_Consolidation.md)

---

[Project guide](README.md)
