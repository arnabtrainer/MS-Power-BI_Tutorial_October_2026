# Module 05 · Equipment and downtime

*Nirvaan Pharma Ltd · Power BI hands-on project*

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

## 2. Build the Downtime page

1. Create **Downtime**. Add slicers for `DimPlant[PlantName]` and `DimEquipment[EquipmentType]`.
2. Add cards for Stop Events, Lost Minutes and Average Minutes per Event.
3. Create a clustered bar chart. Put `DimDowntimeReason[DowntimeReasonName]` on the Y-axis and Lost Minutes on the X-axis. Add Stop Events and Average Minutes per Event to Tooltips. Sort descending by Lost Minutes.
4. Add a matrix with `DimEquipment[EquipmentCode]` and `DimEquipment[EquipmentName]` as nested rows. Add the three measures as values. Expand the rows and sort by Lost Minutes. The code helps distinguish machines with similar names.
5. Select the reason chart and use **Format → Edit interactions** to set the matrix to **Filter**. Select a reason and check which machines contributed to that loss.

## ✅ Check your result

Clear all selections. Expect **4,661 events**, **94,850 lost minutes** and **20.35 minutes per event**. **Product Changeover** leads with **10,576** lost minutes, followed by **Line Speed Loss** with **10,405**. If the same total appears on every bar, check the relationship using DowntimeReasonKey.

## 🔎 Compare two explanations

Select Product Changeover and record the top equipment code, event count and average loss. Repeat for Line Speed Loss. Which loss appears more closely associated with repeated stops? Use both count and average to support your answer. Clear the selections and save.

---

[Project guide](README.md) → [Connect and test the report](Module-06_Project_Consolidation.md)
