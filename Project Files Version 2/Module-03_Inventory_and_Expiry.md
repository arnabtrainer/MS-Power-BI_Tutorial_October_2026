# Module 03 · Inventory and expiry

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Find stock that needs an expiry review

Inventory is a balance. If the same 100 units remain at two month ends, adding the snapshots would show 200. Use one snapshot and evaluate expiry against that historical date so your result remains reproducible.

<img width="100%" alt="One snapshot per closing balance" src="https://github.com/user-attachments/assets/dd580077-bab1-4de9-a7b1-b3e96d1d1b79" />

**📊 Infographic 03.01 — One snapshot per closing balance**

*Follow the three month-end balances. Which figure answers how much stock remained on 31 March?*

## ⏱️ Session 3 · 30 minutes

- 5 min · Select the balance date and classify rows
- 10 min · Build stock and risk measures
- 8 min · Build the warehouse view and review list
- 7 min · Run both expiry measures

**Class activity** · Use the supplied DAX blocks. Prioritise Stock Units, Stock INR and Expiry Risk Value. Complete additional cards and the batch investigation during team practice.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Classify each inventory row

Create a blank **Inventory** page. Check that the Production fiscal year filter has stayed on Production. Right-click `FactInventorySnapshot` and choose **New column** for each block. Create Snapshot Date first, then Expiry Band. Both values belong to individual rows.

```DAX
Snapshot Date = RELATED(DimDate[Date])
```

```DAX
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

**Check in Table view.** Inspect a few rows. If `RELATED` fails, check that you chose **New column** and that the active links lead to DimDate through SnapshotDateKey and DimBatch through BatchKey.

## 2. Protect the totals

Create three separate **measures** in `FactInventorySnapshot`. The date check leaves the totals blank if multiple closing dates are in scope.

```DAX
Stock Units =
IF(
    HASONEVALUE(FactInventorySnapshot[Snapshot Date]),
    SUM(FactInventorySnapshot[QtyOnHandUnits])
)
```

```DAX
Stock INR =
IF(
    HASONEVALUE(FactInventorySnapshot[Snapshot Date]),
    SUM(FactInventorySnapshot[InventoryValueINR])
)
```

```DAX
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
```

```DAX
Expired Value =
CALCULATE([Stock INR], KEEPFILTERS(FactInventorySnapshot[Expiry Band] = "Expired"))
```

```DAX
Expiry Risk % =
DIVIDE([Expiry Risk Value], CALCULATE([Stock INR], REMOVEFILTERS(FactInventorySnapshot[Expiry Band])))
```

Treat the result as inventory exposure. Actual losses depend on subsequent use, returns and recovery.

<img width="100%" alt="Expiry bands and inventory value at risk" src="https://github.com/user-attachments/assets/f78fd6bc-eb78-46aa-b8ef-c010dc79e5c9" />

**📊 Infographic 03.02 — Expiry bands and inventory value at risk**

*Trace batch NPKAL24110091 from the snapshot date to expiry. Which band should contain its units?*

<a id="inventory-layout"></a>

### 🖼️ Suggested inventory layout

![Illustrative inventory dashboard with slicers, KPI cards and comparison visuals](assets/inventory.webp)

*Layout reference only. Use the validation figures below.* Use one snapshot and compare warehouses. Use the workbook’s Expired, Due within 90 days and Later groups. The extra shelf-life bands in the sketch are illustrative.

## 3. Build the page

### 3.1 Select one balance

1. Insert a **Slicer** and add `FactInventorySnapshot[Snapshot Date]`. In the field menu, choose **Snapshot Date** rather than Date hierarchy.
2. In **Format visual → Slicer settings**, choose **Dropdown** and enable **Single select**. Choose **31 March 2026**.
3. Add a separate `DimPlant[PlantName]` slicer. Leave it clear. Add a Stock Units card first. Check for **2,883,108** before adding other visuals.

### 3.2 Separate the full balance from the review list

| Visual | Fields |
|---|---|
| Additional cards | Stock INR, Due Soon Units, Expiry Risk Value, Expired Value |
| Stacked bar chart | Y-axis DimWarehouse[WarehouseName], X-axis Stock Units, legend Expiry Band, tooltips Expiry Risk % |
| Table | DimBatch[BatchNumber], DimProduct[ProductName], DimBatch[ExpiryDate] as a plain date, Expiry Band, Stock Units, Stock INR |

Select the **table**. Under **Filters on this visual**, expand Expiry Band and select only **Due within 90 days**. Sort ExpiryDate ascending. The list now shows the earliest dates first. The Stock Units card should still show the full balance.

## ✅ Check your result

For 31 March 2026 across all plants, **2,883,108 units** are worth **₹1,125,246,963.57**. Near-expiry stock is worth **₹10,328,940.79** (0.92% of value). Expired stock is worth **₹67,903,463.42**. To verify the split, temporarily put Expiry Band and Stock Units in a matrix.

| Expiry band | Units |
|---|---:|
| Expired | 222,702 |
| Due within 90 days | 54,305 |
| Later | 2,606,101 |

- **Blank cards** — Check that one snapshot is selected and the plant has records on that date.
- **Stock Units shows 54,305** — Clear any selected chart segment. Move the expiry filter from the page to the review table only.
- **Unexpected Check date rows** — Check the BatchKey relationship and missing expiry dates. Remove the temporary matrix after validation.

## 🧪 Guided lab · Compare expiry dates

Keep the snapshot slicer on 31 March 2026. Create Stock by Expiry Month in `FactInventorySnapshot` and Output by Expiry Month in `FactProduction`. Each uses an alternative expiry link from Module 1.

```DAX
Stock by Expiry Month =
CALCULATE([Stock Units], USERELATIONSHIP(DimDate[DateKey], FactInventorySnapshot[ExpiryDateKey]))
```

```DAX
Output by Expiry Month =
CALCULATE([Produced Units], USERELATIONSHIP(DimDate[DateKey], FactProduction[ExpiryDateKey]))
```

Create a temporary table with `DimDate[CalendarYearMonth]` and these measures. In **2026-04**, expect **17,671** units held at the snapshot and **462,409** units originally produced with April expiry. The produced figure includes units no longer held. Keep the snapshot slicer on the fact column so the calendar can group by expiry independently. Remove the table after checking.

## 🔎 Investigate a batch

Select the due-soon segment of one warehouse. Find the earliest expiry and record its batch number and quantity. Clear the selection and choose a previous snapshot to see whether that batch appears. Absence from the filtered list can mean its expiry was outside the window. Clear the plant and chart selections, restore 31 March 2026 and save. Keep the review table filter.

---

[Project guide](README.md) → [Quality tests and deviations](Module-04_Quality_and_Deviations.md)
