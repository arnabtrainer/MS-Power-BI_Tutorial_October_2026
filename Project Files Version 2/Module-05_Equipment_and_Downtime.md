# Module 05 · Equipment and downtime

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Identify where equipment losses accumulate

Frequent short stops and a few long stops can produce similar total losses. Compare the event count with total loss and average loss before you decide what to investigate.

Start a blank **Downtime** page. Use all plants and dates for the main result. Infographic 05.01 uses a single financial year for a separate comparison.

## ⏱️ Session 4 · 30 minutes

- 8 min · Count stops and lost minutes
- 7 min · Calculate duration and reason share
- 10 min · Rank reasons and add tooltips
- 5 min · Verify the top two

**Class activity** · Build the ranked bar chart first. Ask which loss to investigate if the objective is fewer stops versus fewer minutes. Extend with the monthly stack during practice.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Create the measures

In `FactDowntime`, create each measure separately.

```DAX
Stop Events = COUNTROWS(FactDowntime)
```

```DAX
Lost Minutes = SUM(FactDowntime[DurationMinutes])
```

```DAX
Average Minutes per Event = DIVIDE([Lost Minutes], [Stop Events])
```

Format the average to two decimals. Use the event log throughout this page. Adding the production table's downtime field would combine two different records of losses.

**Check immediately.** Add Stop Events, Lost Minutes and Average Minutes per Event to three cards. Divide 94,850 by 4,661. Your average should read **20.35**.

### Separate planned and unplanned losses

Create these measures in `FactDowntime`. For the contribution calculation, remove only the reason name. Plant and equipment selections should still affect the denominator.

```DAX
Unplanned Minutes =
CALCULATE([Lost Minutes], DimDowntimeReason[DowntimeCategory] = "Unplanned")
```

```DAX
Unplanned % = DIVIDE([Unplanned Minutes], [Lost Minutes])
```

```DAX
Reason Share % =
DIVIDE([Lost Minutes], CALCULATE([Lost Minutes], REMOVEFILTERS(DimDowntimeReason[DowntimeReasonName])))
```

<img width="100%" alt="Planned and unplanned downtime" src="https://github.com/user-attachments/assets/87c94753-3a13-4973-a4c4-5b162572f2ba" />

**📊 Infographic 05.01 — Planned and unplanned downtime**

*Compare the orange segments across FY2025-26. Which month had the most unplanned downtime?*

## 2. Build the Downtime page

### 2.1 Find the largest loss

Keep the three cards. Add slicers for `DimPlant[PlantName]` and `DimEquipment[EquipmentType]`. Leave both clear.

| Visual | Placement |
|---|---|
| Clustered bar | Y-axis DimDowntimeReason[DowntimeReasonName], X-axis Lost Minutes |
| Bar chart tooltips | Stop Events, Average Minutes per Event, Reason Share % |
| Matrix rows | DimEquipment[EquipmentCode] followed by DimEquipment[EquipmentName] |
| Matrix values | Stop Events, Lost Minutes, Average Minutes per Event |

1. Sort the bar chart by **Lost Minutes descending**. Expand the matrix rows and sort by the same measure.
2. Select the chart and choose **Format → Edit interactions**. Above the matrix choose **Filter**, then exit interaction editing.
3. Click **Product Changeover**. Check that the matrix shows the contributing machines. Click the bar again to clear it.

### 2.2 Compare planned and unplanned losses

1. Add a **stacked column chart** with DimDate[CalendarYearMonth] on the X-axis, Lost Minutes on the Y-axis and DimDowntimeReason[DowntimeCategory] in Legend. Sort by month ascending.
2. Add an **Unplanned %** card. Select the monthly chart and choose **Format → Edit interactions → None** above this card. Exit interaction editing. This keeps the ratio stable when clicking a single category.
3. To reproduce Infographic 05.01, temporarily place `DimDate[FiscalYear]` under **Filters on this page** and choose **FY2025-26**. Hover over November 2025. Expect **2,839 unplanned minutes** and **69.10%** on the annual card.
4. Remove the temporary fiscal year filter before checking the full dataset.

## ✅ Check your result

Clear both slicers and all selected chart marks. For the category split, use a temporary table with DowntimeCategory and Lost Minutes.

| Check | Expected across all dates |
|---|---|
| Planned and unplanned | 28,716 + 66,134 = 94,850 minutes |
| Unplanned share | 69.72% |
| Largest contributor | Product Changeover, 10,576 minutes and 11.15% |
| Second largest | Line Speed Loss, 10,405 minutes |

**If the same total repeats**, check the active DowntimeReasonKey link. If the card still shows 69.10%, remove the year filter. Delete the temporary table.

<img width="100%" alt="Frequency and duration of equipment losses" src="https://github.com/user-attachments/assets/47e78cb7-d4c0-4661-9f79-9613c0ab47b4" />

**📊 Infographic 05.02 — Frequency and duration of equipment losses**

*Compare Product Changeover with Line Speed Loss. Which reason caused fewer events but more lost minutes?*

## 🔎 Pair exercise · Compare two explanations

Select Product Changeover and record the top equipment code, event count and average loss. Repeat for Line Speed Loss. Which loss appears more closely associated with repeated stops? Use both count and average to support your answer. Clear the selections and save.

---

[Project guide](README.md) → [Connect and test the report](Module-06_Project_Consolidation.md)
