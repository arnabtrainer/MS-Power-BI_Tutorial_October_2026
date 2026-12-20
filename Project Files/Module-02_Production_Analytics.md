# Module 02 · Production performance

*Nirvaan Pharma Ltd · Power BI hands-on project*

## 🎯 Separate output from yield

A plant may produce close to its target and still reject many units. Compare actual output with the plan recorded on each production row, then calculate how much output was good.

## 1. Create the measures

In `FactProduction`, use **New measure** for each expression.

```DAX
Planned Units = SUM(FactProduction[PlannedQtyUnits])

Produced Units = SUM(FactProduction[ProducedQtyUnits])

Good Units = SUM(FactProduction[GoodQtyUnits])

Rejected Units = SUM(FactProduction[RejectedQtyUnits])

Plan Gap = [Produced Units] - [Planned Units]

Plan Attainment % = DIVIDE([Produced Units], [Planned Units])

Yield % = DIVIDE([Good Units], [Produced Units])
```

Under **Measure tools**, format the last two as Percentage with two decimals. Use thousands separators for unit counts. Dividing totals gives larger runs their correct weight. A negative gap means output fell short. Use the plan on these rows consistently because a separately versioned monthly plan answers a different question.

## 2. Build the Production page

Keep the plant slicer from Module 1. Add the following visuals.

| Visual | Fields and placement | Question |
|---|---|---|
| Three cards | Produced Units, Plan Attainment %, Yield % | How much did we make and how much was good? |
| Line chart | X-axis DimDate[CalendarYearMonth], Y-axis Planned Units and Produced Units | When did the two lines diverge? |
| Matrix | Rows DimProduct[ProductName], values Planned Units, Produced Units, Plan Gap, Rejected Units, Yield % | Which products explain the shortfall? |
| Slicer | DimTherapeuticArea[TherapeuticAreaName] | Which product portfolio are we reviewing? |

Sort the line chart by month ascending. In the matrix, sort Plan Gap ascending to bring the largest shortfall to the top. Apply red font to negative gaps using conditional formatting.

## ✅ Check your result

With all filters cleared, expect **18,125,004 planned**, **17,925,083 produced**, **17,379,981 good** and **545,102 rejected**. The gap is **−199,921**, attainment is **98.90%** and yield is **96.96%**. Add good and rejected units to reconcile production. If the percentages are 100 times too large, remove any multiplication by 100 from the DAX.

## 🔎 Investigate oncology

Select **Oncology** in the therapeutic area slicer. Find the product with the lowest gap and record its yield. Then select **Verna Oncology Facility** as well. Explain how the plant selection narrows the product analysis. A facility name alone does not define the product portfolio. Clear both slicers and save.

---

[Project guide](README.md) → [Inventory and expiry](Module-03_Inventory_and_Expiry.md)
