# Module 06 · Connect and test the report

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Turn four pages into one report

Make plant comparisons consistent, add a path from production to quality and verify that a plant-specific role filters every page.

## ⏱️ Session 4 · 30 minutes

- 8 min · Add the metric selector
- 7 min · Sync plant and add navigation
- 7 min · Test drill-through and return
- 8 min · Test Verna access and save

**Class activity** · Work in pairs. One participant changes a filter and the other predicts which visuals should change. Reserve publishing for Session 5.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Switch measures and connect the pages

### 1.1 Change one matrix without changing the chart

1. Open **Production**. Clear the slicers and keep the three-year page filter.
2. Choose **Modeling → New parameter → Fields**. Name it `Production Metric`. Add Produced Units, Good Units, Rejected Units and AOP Units. Choose the measures with calculator icons.
3. Select **Add slicer to this page** and create the parameter. Enable single selection on the new slicer.
4. Select the product matrix. Remove AOP Units and Produced Units from **Values** only. Add the new Production Metric field in their place. Keep variance, yield and released batches. Leave the line chart unchanged.
5. Switch from **Rejected Units** to **Good Units**. The matrix heading and numbers should change. The plan and output lines should remain visible. Restore **Produced Units**.

**If the matrix shows names instead of values**, check that you used a Fields parameter in Values. Leave the generated parameter table disconnected.

### 1.2 Share the plant selection

1. Clear all plant slicers. Keep the one on Production. Remove only the separate PlantName slicer visuals on Inventory, Quality and Downtime to avoid duplicates.
2. Select the Production plant slicer. Open **View → Sync slicers** and enable **Sync** and **Visible** for all four pages. Leave the snapshot, product portfolio and equipment slicers local.
3. Choose **Insert → Buttons → Navigator → Page navigator**. Position it above the visuals. Copy it to the other three pages and test with **Ctrl+click** in Desktop.
4. Select **Verna Oncology Facility** and visit each page. Verify the same plant appears. Inventory should retain **31 March 2026**. Clear the plant on one page and confirm it clears everywhere.

## 2. Drill through from Production to Quality

1. On **Quality**, click a blank area. Drag `DimProduct[ProductName]` into the page’s **Drill-through** field well. Turn **Keep all filters** off so production dates do not restrict test dates.
2. Check for a Back button. If absent, choose **Insert → Buttons → Back**.
3. On **Production**, select **Rejected Units**. Locate **Gemtaxa 1 g** in the matrix. With all plants selected, expect **9,959** rejected units across the three plan years.
4. Right-click the product name and choose **Drill through → Quality**. Check the product filter. Expect **166 tests**, all passing. Production units and test results measure different events.
5. Use **Ctrl+click** on Back. Restore Produced Units. Return to Quality and clear the product in the drill-through filter without removing the field. Confirm that Test Count returns to **7,484**.

**If Drill through is missing**, use the same DimProduct field on both pages and right-click a product row instead of the total.

<img width="100%" alt="From a production metric to quality results" src="https://github.com/user-attachments/assets/ae20317f-7680-4b95-b653-a516a9e2219b" />

**📊 Infographic 06.01 — From a production metric to quality results**

*Follow Gemtaxa 1 g from the production matrix to the Quality page. Which field carries the product selection?*

## 3. Test a plant role in Desktop

A slicer lets you choose what to view. A row-level security role limits which rows are returned when the role applies.

1. Clear plant, product and equipment selections. Keep the Production plan years and the 31 March 2026 inventory snapshot. Compare each page with the **All plants** column below.
2. Choose **Modeling → Manage roles → New**. Name the role `Verna_Review`.
3. Select **DimPlant**. In the DAX editor enter only this rule.

```DAX
[PlantKey] = 3
```

4. Save and select **Modeling → View as → Verna_Review**. Confirm that only Verna is available in the plant slicer. Compare the results below with your pages.
5. Choose **Stop viewing**. Verify that the full totals return. The role restricts related fact rows. Other lookup lists can still display names from other plants because relationships filter in one direction.

| Page | Verna check | All plants |
|---|---:|---:|
| Production · three plan years | 3,036,362 | 17,921,682 |
| Inventory · stock units on 31 March 2026 | 442,289 | 2,883,108 |
| Quality · test count | 1,322 | 7,484 |
| Downtime · stop events | 782 | 4,661 |

<img width="100%" alt="Verna role checks across four pages" src="https://github.com/user-attachments/assets/5a6fa768-f63d-4ba4-9a50-fccd703c3686" />

**📊 Infographic 06.02 — Verna role checks across four pages**

*Compare all four totals before and after applying Verna_Review. Which plant remains available in the slicer?*

**If a page stays at the all-plant total**, check its PlantKey relationship. If totals remain low after **Stop viewing**, clear synced slicers and the Quality drill-through selection. A successful Desktop test does not assign anyone access in the Power BI service.

## ✅ Finish your report

**Team handoff** · Save a copy before group work. Record the selected plant, date basis, one KPI and the expected result. Have a second participant reproduce it after clearing all filters.

- Clear temporary filters, keep the snapshot selected, check navigation and save `Nirvaan_Operations_v2.pbix`.
- Write one finding per page. Include a number, the selection you used and a follow-up question. For example, “Product Changeover accounts for 10,576 lost minutes across all plants. Which equipment contributed most?”
- **Optional publishing practice** with an authorised workspace only. Choose **Home → Publish**, select the practice workspace and open the report there. In the semantic model's **Security** settings, assign approved viewers to the role and test it before sharing. Desktop role testing alone does not assign users. Keep the exercise local if you do not have a suitable workspace.

---

[Project guide](README.md) → [Self-assessment](MCQs_and_Assessment.md)
