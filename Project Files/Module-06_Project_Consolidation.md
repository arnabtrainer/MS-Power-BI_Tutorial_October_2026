# Module 06 · Connect and test the report

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Turn four pages into one report

Make plant comparisons consistent, add a path from production to quality and verify that a plant-specific role filters every page.

## 🧩 Switch metrics on the Production page

1. Choose **Modeling → New parameter → Fields**. Name it `Production Metric` and add the explicit measures Produced Units, Good Units, Rejected Units and AOP Units. Select **Add slicer to this page** and create the parameter.
2. In the existing production matrix, replace the two fixed unit measures (AOP Units and Produced Units) with the new field parameter in **Values**. Keep the product rows, variance, yield and released batches. Set the parameter slicer to single selection.
3. Select **Rejected Units**, then **Good Units**. Confirm that the matrix heading and values change while the plan comparison chart remains fixed. Restore Produced Units. The generated parameter table needs no relationship.

## 1. Connect the pages

1. On **Production**, select the PlantName slicer. Open **View → Sync slicers**. Enable **Sync** and **Visible** on all four pages. If duplicate plant slicers appear, keep the synced copy on each page. Leave the snapshot and therapeutic area slicers local to their pages.
2. Choose **Insert → Buttons → Navigator → Page navigator**. Place the navigator above your visuals and copy it to each remaining page. Use **Ctrl+click** in Desktop to test the buttons.
3. Select **Verna Oncology Facility**. Visit each page and check that the same plant is selected. Keep the Inventory snapshot on **31 March 2026**. Clear the plant selection before continuing.

## 2. Drill through from a product to quality

1. On **Quality**, drag `DimProduct[ProductName]` into the **Drill-through** field well. Turn **Keep all filters** off so a production month does not accidentally restrict test dates. Keep the synced plant slicer. Check that the Back button is present, or insert one using **Insert → Buttons → Back**.
2. On **Production**, right-click a product name in the matrix, such as **Gemtaxa 1 g**, and choose **Drill through → Quality**. Confirm the product in the drill-through filter and check the test count.
3. Use **Ctrl+click** on Back. Reopen Quality and clear any remaining product filter before reviewing all products. If the drill-through choice was missing, confirm both pages use the same DimProduct field.

<!-- INFOGRAPHIC PLACEHOLDER 06.01 | Infographics/Module06_01.png -->

**📊 Infographic 06.01 — From a production metric to quality results**

![From a production metric to quality results](Infographics/Module06_01.png)

*Follow Gemtaxa 1 g from the production matrix to the Quality page. Which field carries the product selection?*

<!-- END INFOGRAPHIC 06.01 -->

## 3. Test a plant role in Desktop

A slicer lets you choose what to view. A row-level security role limits which rows are returned when the role applies.

1. Clear plant and product filters. Keep the three-year Production page filter and the March 2026 snapshot. Select **Modeling → Manage roles → New**. Name the role `Verna_Review`. Select **DimPlant**, switch to the DAX editor if needed and enter this rule.

```DAX
[PlantKey] = 3
```

2. Save and select **Modeling → View as → Verna_Review**. Confirm that only Verna is available in the plant slicer. Compare the results below with your pages.
3. Choose **Stop viewing**. Verify that the full totals return. The role restricts related fact rows. Other lookup lists can still display names from other plants because relationships filter in one direction.

| Page | Verna check | All plants |
|---|---:|---:|
| Production · three plan years | 3,036,362 | 17,921,682 |
| Inventory · stock units on 31 March 2026 | 442,289 | 2,883,108 |
| Quality · test count | 1,322 | 7,484 |
| Downtime · stop events | 782 | 4,661 |

<!-- INFOGRAPHIC PLACEHOLDER 06.02 | Infographics/Module06_02.png -->

**📊 Infographic 06.02 — Verna role checks across four pages**

![Verna role checks across four pages](Infographics/Module06_02.png)

*Compare all four totals before and after applying Verna_Review. Which plant remains available in the slicer?*

<!-- END INFOGRAPHIC 06.02 -->

## ✅ Finish your report

- Clear temporary filters, keep the snapshot selected, check navigation and save `Nirvaan_Operations_v2.pbix`.
- Write one finding per page. Include a number, the selection you used and a follow-up question. For example, “Product Changeover accounts for 10,576 lost minutes across all plants. Which equipment contributed most?”
- **Optional publishing practice** with an authorised workspace only. Choose **Home → Publish**, select the practice workspace and open the report there. In the semantic model's **Security** settings, assign approved viewers to the role and test it before sharing. Desktop role testing alone does not assign users. Keep the exercise local if you do not have a suitable workspace.

---

[Project guide](README_v2.1.md) → [Self-assessment](MCQs_and_Assessment_v2.1.md)
