# Module 05 · Equipment and downtime

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Identify where equipment losses accumulate

Frequent short stops and a few long stops can produce similar total losses. Compare the event count with total loss and average loss before you decide what to investigate.

## 1. Create the measures

In `FactDowntime`, create each measure separately.

```DAX
Stop Events = COUNTROWS(FactDowntime)

Lost Minutes = SUM(FactDowntime[DurationMinutes])

Average Minutes per Event = DIVIDE([Lost Minutes], [Stop Events])
```

Format the average to two decimals. Use the event log throughout this page. Adding the production table's downtime field would combine two different records of losses.

### Separate planned and unplanned losses

Create these measures in `FactDowntime`. For the contribution calculation, remove only the reason name. Plant and equipment selections should still affect the denominator.

```DAX
Unplanned Minutes =
CALCULATE([Lost Minutes], DimDowntimeReason[DowntimeCategory] = "Unplanned")

Unplanned % = DIVIDE([Unplanned Minutes], [Lost Minutes])

Reason Share % =
DIVIDE([Lost Minutes], CALCULATE([Lost Minutes], REMOVEFILTERS(DimDowntimeReason[DowntimeReasonName])))
```

<!-- INFOGRAPHIC PLACEHOLDER 05.01 | Infographics/Module05_01.png -->

**📊 Infographic 05.01 — Planned and unplanned downtime**

![Planned and unplanned downtime](Infographics/Module05_01.png)

*Compare the orange segments across FY2025-26. Which month had the most unplanned downtime?*

<!-- END INFOGRAPHIC 05.01 -->

## 2. Build the Downtime page

1. Create **Downtime**. Add slicers for `DimPlant[PlantName]` and `DimEquipment[EquipmentType]`.
2. Add cards for Stop Events, Lost Minutes and Average Minutes per Event.
3. Create a clustered bar chart. Put `DimDowntimeReason[DowntimeReasonName]` on the Y-axis and Lost Minutes on the X-axis. Add Stop Events, Average Minutes per Event and Reason Share % to Tooltips. Sort descending by Lost Minutes.
4. Add a matrix with `DimEquipment[EquipmentCode]` and `DimEquipment[EquipmentName]` as nested rows. Add the three measures as values. Expand the rows and sort by Lost Minutes. The code helps distinguish machines with similar names.
5. Select the reason chart and use **Format → Edit interactions** to set the matrix to **Filter**. Select a reason and check which machines contributed to that loss.

6. Add a stacked column chart with `DimDate[CalendarYearMonth]` on the X-axis, Lost Minutes on the Y-axis and `DimDowntimeReason[DowntimeCategory]` as legend. Sort by month ascending. Add an Unplanned % card and disable the chart interaction with this card so a category selection cannot distort the overall ratio.

## ✅ Check your result

Clear all selections. Expect **4,661 events**, **94,850 lost minutes** and **20.35 minutes per event**. **Product Changeover** leads with **10,576** lost minutes, followed by **Line Speed Loss** with **10,405**. Product Changeover contributes **11.15%** of the total. To check the split, place category and Lost Minutes in a temporary table. Expect **28,716 planned** and **66,134 unplanned** minutes (**69.72%** unplanned). If the same total appears on every bar, check the relationship using DowntimeReasonKey.

<!-- INFOGRAPHIC PLACEHOLDER 05.02 | Infographics/Module05_02.png -->

**📊 Infographic 05.02 — Frequency and duration of equipment losses**

![Frequency and duration of equipment losses](Infographics/Module05_02.png)

*Compare Product Changeover with Line Speed Loss. Which reason caused fewer events but more lost minutes?*

<!-- END INFOGRAPHIC 05.02 -->

## 🔎 Compare two explanations

Select Product Changeover and record the top equipment code, event count and average loss. Repeat for Line Speed Loss. Which loss appears more closely associated with repeated stops? Use both count and average to support your answer. Clear the selections and save.

---

[Project guide](README_v2.1.md) → [Connect and test the report](Module-06_Project_Consolidation_v2.1.md)
