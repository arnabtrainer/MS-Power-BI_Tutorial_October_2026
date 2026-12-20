# Module 03 · Inventory and expiry

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Find stock that needs an expiry review

Inventory is a balance. If the same 100 units remain at two month ends, adding the snapshots would show 200. Use one snapshot and evaluate expiry against that historical date so your result remains reproducible.

<!-- INFOGRAPHIC PLACEHOLDER 03.01 | Infographics/Module03_01.png -->

**📊 Infographic 03.01 — One snapshot per closing balance**

<img width="3200" height="1800" alt="Module03_01" src="https://github.com/user-attachments/assets/dd580077-bab1-4de9-a7b1-b3e96d1d1b79" />

*Follow the three month-end balances. Which figure answers how much stock remained on 31 March?*

## 1. Classify each inventory row

Add a page named **Inventory**. In `FactInventorySnapshot`, choose **New column** twice, once for each expression below.

```DAX
Snapshot Date = RELATED(DimDate[Date])

Expiry Band =
VAR Cutoff = FactInventorySnapshot[Snapshot Date]
VAR Expiry = RELATED(DimBatch[ExpiryDate])
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(Cutoff) || ISBLANK(Expiry), "Check date",
        Expiry < Cutoff, "Expired",
        Expiry <= Cutoff + 90, "Due within 90 days",
        "Later"
    )
```

Set Snapshot Date to **Date**. For this exercise the due band includes the snapshot date and the 90th day after it. Earlier dates belong to Expired. These labels flag records for review.

## 2. Protect the totals

Create three separate **measures** in `FactInventorySnapshot`. The date check leaves the totals blank if multiple closing dates are in scope.

```DAX
Stock Units =
IF(
    HASONEVALUE(FactInventorySnapshot[Snapshot Date]),
    SUM(FactInventorySnapshot[QtyOnHandUnits])
)

Stock INR =
IF(
    HASONEVALUE(FactInventorySnapshot[Snapshot Date]),
    SUM(FactInventorySnapshot[InventoryValueINR])
)

Due Soon Units =
CALCULATE(
    [Stock Units],
    KEEPFILTERS(FactInventorySnapshot[Expiry Band] = "Due within 90 days")
)
```

Format Stock INR as INR currency with two decimals. KEEPFILTERS respects a selected band so that expired stock cannot appear in the due-soon total.

### Express exposure in rupees

Add these measures to the same table. The risk percentage compares near-expiry value with all stock in the selected plant or warehouse. The denominator removes only the expiry-band filter.

```DAX
Expiry Risk Value =
CALCULATE([Stock INR], KEEPFILTERS(FactInventorySnapshot[Expiry Band] = "Due within 90 days"))

Expired Value =
CALCULATE([Stock INR], KEEPFILTERS(FactInventorySnapshot[Expiry Band] = "Expired"))

Expiry Risk % =
DIVIDE([Expiry Risk Value], CALCULATE([Stock INR], REMOVEFILTERS(FactInventorySnapshot[Expiry Band])))
```

Treat the result as inventory exposure. Actual losses depend on subsequent use, returns and recovery.

<!-- INFOGRAPHIC PLACEHOLDER 03.02 | Infographics/Module03_02.png -->

**📊 Infographic 03.02 — Expiry bands and inventory value at risk**

<img width="3200" height="1800" alt="Module03_02" src="https://github.com/user-attachments/assets/f78fd6bc-eb78-46aa-b8ef-c010dc79e5c9" />

*Trace batch NPKAL24110091 from the snapshot date to expiry. Which band should contain its units?*

## 3. Build the page

1. Add a dropdown slicer using `FactInventorySnapshot[Snapshot Date]`. Choose the date field itself instead of its hierarchy. Enable **Single select** and select **31 March 2026**. Add a separate `DimPlant[PlantName]` slicer.
2. Add cards for Stock Units, Stock INR, Due Soon Units, Expiry Risk Value and Expired Value. Add Expiry Risk % to the warehouse chart tooltips.
3. Add a stacked bar chart with `DimWarehouse[WarehouseName]` on the Y-axis, Stock Units on the X-axis and Expiry Band as the legend.
4. Add a table with `DimBatch[BatchNumber]`, `DimProduct[ProductName]`, `DimBatch[ExpiryDate]` as a plain date, Expiry Band, Stock Units and Stock INR. Set a **visual-level** filter on the table for **Due within 90 days**. Sort by expiry date ascending. This creates a review list while the cards retain the full balance.

## ✅ Check your result

For 31 March 2026 across all plants, **2,883,108 units** are worth **₹1,125,246,963.57**. Near-expiry stock is worth **₹10,328,940.79** (0.92% of value). Expired stock is worth **₹67,903,463.42**. To verify the split, temporarily put Expiry Band and Stock Units in a matrix.

| Expiry band | Units |
|---|---:|
| Expired | 222,702 |
| Due within 90 days | 54,305 |
| Later | 2,606,101 |

If every card is blank, check that exactly one snapshot is selected and that the plant has records on that date.

## 🧩 Extra practice · Compare expiry dates

Keep the snapshot slicer on 31 March 2026. In the respective fact tables, create two measures. Each uses an alternative expiry link from Module 1.

```DAX
Stock by Expiry Month =
CALCULATE([Stock Units], USERELATIONSHIP(DimDate[DateKey], FactInventorySnapshot[ExpiryDateKey]))

Output by Expiry Month =
CALCULATE([Produced Units], USERELATIONSHIP(DimDate[DateKey], FactProduction[ExpiryDateKey]))
```

Create a temporary table with `DimDate[CalendarYearMonth]` and these measures. In **2026-04**, expect **17,671** units held at the snapshot and **462,409** units originally produced with April expiry. The produced figure includes units no longer held. Keep the snapshot slicer on the fact column so the calendar can group by expiry independently. Remove the table after checking.

## 🔎 Investigate a batch

Select the due-soon segment of one warehouse. Find the earliest expiry and record its batch number and quantity. Clear the selection and choose a previous snapshot to see whether that batch appears. Absence from the filtered list can mean its expiry was outside the window. Restore 31 March 2026 and save.

---

[Project guide](README_v2.1.md) → [Quality tests and deviations](Module-04_Quality_and_Deviations_v2.1.md)
