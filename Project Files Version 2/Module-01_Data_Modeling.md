# Module 01 · Build the data model

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Make one plant selection work across the report

A batch can have several production records, tests and downtime events. Connecting these events directly can multiply rows. Instead, use dimension tables to filter each set of events independently.

## ⏱️ Session 2 · 120 minutes

- 10 min · Identify the grain of production and plan
- 15 min · Import and merge PlantKey
- 40 min · Build the active links in groups
- 15 min · Add four inactive dates
- 10 min · Set the calendar and test Verna
- 30 min · Run the comparison lab below

**Class activity** · Ask partners to trace a plant filter to both production and quality. Check the totals before starting the lab.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Import the project tables

Select **Home → Get data → Excel workbook**, open `NirvaanPharma_DW.xlsx`, select the following 17 sheets and choose **Transform Data**.

| Purpose | Sheets |
|---|---|
| Shared filters | DimDate, DimPlant, DimBatch, DimProduct |
| Product classification | DimProductForm, DimTherapeuticArea |
| Operational detail | DimWarehouse, DimQCTest, DimDeviationReason, DimEquipment, DimDowntimeReason |
| Records to analyse | FactProduction, FactProductionPlan, FactInventorySnapshot, FactQualityTest, FactBatchDeviation, FactDowntime |

### 1.1 Understand the purpose of each Excel worksheet

The workbook contains **17 worksheets: 11 dimension tables and 6 fact tables**. Dimension tables describe the business entities used for filtering and grouping; fact tables contain the operational records and numerical values used for analysis.

| No. | Worksheet | Table type | Purpose in the pharmaceutical business | Example analytical question |
|---:|---|---|---|---|
| 1 | `DimDate` | Dimension | Provides the common calendar, including calendar and financial year periods, for analysing events over time. | How does monthly production change across the financial year? |
| 2 | `DimPlant` | Dimension | Identifies manufacturing facilities and provides a common plant filter across all six fact tables. | Which plant produces the most units? |
| 3 | `DimBatch` | Dimension | Identifies pharmaceutical batches and provides batch-level reference information, including plant and expiry date. | Which quality tests and deviations are associated with a particular batch? |
| 4 | `DimProduct` | Dimension | Identifies pharmaceutical products and connects them to their product-form classification. | Which products contribute most to production volume? |
| 5 | `DimProductForm` | Dimension | Groups products by pharmaceutical dosage form and links them to therapeutic areas. | How does production vary by product form? |
| 6 | `DimTherapeuticArea` | Dimension | Provides higher-level therapeutic classification through DimProductForm. | Which therapeutic area accounts for the largest production volume? |
| 7 | `DimWarehouse` | Dimension | Identifies warehouses used to store pharmaceutical inventory. | Which warehouse holds the highest inventory value? |
| 8 | `DimQCTest` | Dimension | Identifies the types of quality-control tests performed on pharmaceutical batches. | Which types of quality tests are performed most frequently? |
| 9 | `DimDeviationReason` | Dimension | Classifies the reasons associated with reported batch deviations. | Which deviation reasons occur most frequently? |
| 10 | `DimEquipment` | Dimension | Identifies manufacturing equipment used in production and downtime records. | Which equipment experiences the most downtime? |
| 11 | `DimDowntimeReason` | Dimension | Classifies the reasons for equipment downtime. | Which downtime reasons account for the most lost minutes? |
| 12 | `FactProduction` | Fact | Stores actual production records, including produced quantities and manufacturing, release and expiry date keys. | How many units were manufactured at each plant? |
| 13 | `FactProductionPlan` | Fact | Stores planned production targets at monthly, plant and product level. | How does actual production compare with the monthly plan? |
| 14 | `FactInventorySnapshot` | Fact | Stores inventory balances and values at snapshot dates, with warehouse and expiry information. | What is the inventory value on a selected snapshot date? |
| 15 | `FactQualityTest` | Fact | Stores individual quality-control test records associated with batches; PlantKey is added in Section 2. | How many quality tests were performed at each plant? |
| 16 | `FactBatchDeviation` | Fact | Stores batch deviation records, including reported dates, closure dates, reasons and status. | How many deviations were reported or closed during a period? |
| 17 | `FactDowntime` | Fact | Stores equipment downtime events, their reasons and duration in minutes. | How many minutes of downtime occurred at each plant? |

**Remember:** Dimensions answer questions such as *which plant, which product and when*. Facts answer questions such as *how many units, how much inventory value and how many minutes of downtime*.

### 1.2 Check headers and data types

In Power Query, check the headers. If they read Column1, Column2 and so on, select **Use First Row as Headers** once. Keep the sheet names unchanged. Select the data type icon beside each heading to apply the following types.

| Fields | Data type |
|---|---|
| Relationship keys, including numeric date keys, unit counts and DurationMinutes | Whole number |
| InventoryValueINR | Fixed decimal number |
| DimDate[Date] and DimBatch[ExpiryDate] | Date |

**Check** that a date key such as 20260331 stays numeric while its corresponding Date displays as 31 March 2026.

## 2. Add the missing plant to quality tests

`FactQualityTest` identifies a batch but lacks a plant. Each batch has one plant, so you can retrieve it without guessing from the product.

1. Select `FactQualityTest` and choose **Home → Merge Queries**. Use the option that updates the current query.
2. Choose `DimBatch` as the second table. Select `BatchKey` in both previews. Choose **Left Outer** to retain every test.
3. Expand the new table column. Select only `PlantKey`, clear **Use original column name as prefix** and confirm. Set the new field to Whole Number.
4. Choose **Close & Apply**. The result should still contain **7,484 tests**. If the count increases, inspect the merge key and check for duplicate batch keys in DimBatch.

## 3. Build the relationships

<a id="cardinality"></a>

### 🔗 Read cardinality before creating a link

```mermaid
flowchart TD
 A["DimPlant · one row per plant"] -->|"1 to many · PlantKey"| B["FactProduction · repeated plants"]
 A -->|"1 to many · PlantKey"| C["FactQualityTest · merged PlantKey"]
 D["DimBatch · one row per batch"] -->|"1 to many · BatchKey"| B
 D -->|"1 to many · BatchKey"| C
```

**Predict** · Both facts repeat BatchKey. A direct link would be many-to-many. Use DimBatch as their shared lookup. A one-to-one link would require unique keys on both sides, as in a hypothetical table holding a single profile per plant. All 34 links here use one-to-many with a single filter direction.

### 3.1 Build one link first

1. Open **Model view → Manage relationships**. Compare the detected links with both lists below. In this project, remove extra links and edit any incorrect ones. Keep correct links.
2. Start with `DimPlant[PlantKey]` and `FactProduction[PlantKey]`. Choose **New** if the link is missing. Put DimPlant first and FactProduction second.
3. Choose **One to many (1 to *)**, **Single** and **Active**. Save. The 1 belongs to the lookup table because each plant appears there once. Many production rows can share that plant.
4. Check the solid line in Model view. If the dimension is shown second, the equivalent display is many-to-one with the **1** still at DimPlant.

### 3.2 Complete the active links

Follow the same steps for each target below. Each target needs its own link. Check off the first four rows before continuing. Together they account for **22** of the **30** active links.

| One side | Many side | Number |
|---|---|---:|
| DimPlant[PlantKey] | 1. `FactProduction[PlantKey]`<br>2. `FactProductionPlan[PlantKey]`<br>3. `FactInventorySnapshot[PlantKey]`<br>4. `FactQualityTest[PlantKey]`<br>5. `FactBatchDeviation[PlantKey]`<br>6. `FactDowntime[PlantKey]` | 6 |
| DimBatch[BatchKey] | BatchKey in FactProduction, FactInventorySnapshot, FactQualityTest, FactBatchDeviation, FactDowntime | 5 |
| DimProduct[ProductKey] | ProductKey in FactProduction, FactProductionPlan, FactInventorySnapshot, FactQualityTest, FactBatchDeviation | 5 |
| DimDate[DateKey] | FactProduction[ManufactureDateKey], FactInventorySnapshot[SnapshotDateKey], FactQualityTest[TestDateKey], FactBatchDeviation[ReportedDateKey], FactDowntime[DateKey], FactProductionPlan[PlanMonthDateKey] | 6 |
| DimTherapeuticArea[TherapeuticAreaKey] | DimProductForm[TherapeuticAreaKey] | 1 |
| DimProductForm[ProductFormKey] | DimProduct[ProductFormKey] | 1 |
| DimWarehouse[WarehouseKey] | FactInventorySnapshot[WarehouseKey] | 1 |
| DimQCTest[QCTestKey] | FactQualityTest[QCTestKey] | 1 |
| DimDeviationReason[DeviationReasonKey] | FactBatchDeviation[DeviationReasonKey] | 1 |
| DimEquipment[EquipmentKey] | FactDowntime[EquipmentKey], FactProduction[EquipmentKey] | 2 |
| DimDowntimeReason[DowntimeReasonKey] | FactDowntime[DowntimeReasonKey] | 1 |

You should have **30 active relationships**. Leave PlantKey on DimBatch, DimEquipment and DimWarehouse unrelated to DimPlant. Extra routes can make filter paths ambiguous. Product filters do not reach downtime in this model.

<img width="100%" alt="How plant filters reach the fact tables" src="https://github.com/user-attachments/assets/f5e0e920-b406-4ddc-b79b-8b7378778da5" />

**📊 Infographic 01.01 — How plant filters reach the fact tables**

*Follow the DimPlant row across all six facts. Which fact has no direct link to DimBatch?*

### 3.3 Add four alternative dates

Create the next four links from `DimDate[DateKey]` with the same cardinality and direction. **Clear Make this relationship active** for each. Confirm that the four lines are dashed. A measure can use `USERELATIONSHIP` to switch the date it analyses without changing the default for other visuals.

| Many side | Default event | Alternative question |
|---|---|---|
| FactProduction[ReleaseDateKey] | Manufacture | Which batches were released? |
| FactProduction[ExpiryDateKey] | Manufacture | When do the manufactured units expire? |
| FactInventorySnapshot[ExpiryDateKey] | Snapshot | Which stock in a selected balance expires in a given month? |
| FactBatchDeviation[ClosureDateKey] | Report | Which cases closed? |

**Model check** · 11 dimensions + 6 facts, with 30 active and 4 inactive links. The plan has one row per month, plant and product. It has no batch or machine allocation. A batch filter therefore cannot narrow the plan.

<img width="100%" alt="Active and inactive date relationships" src="https://github.com/user-attachments/assets/56c88e5d-b7d3-4e91-b4f5-a1f433d617cc" />

**📊 Infographic 01.02 — Active and inactive date relationships**

*Trace deviation #1 from February to April. Which financial year counts its closure?*

## 4. Set up the calendar and check the plant filter

### 4.1 Mark the date table

In **Table view**, select **DimDate → Table tools → Mark as date table**. Choose `Date` and confirm. The calendar uses actual dates. `DateKey` remains the number used in relationships.

### 4.2 Put the months in order

Select `MonthNameShort` in DimDate. Choose **Column tools → Sort by column → MonthNumber**. Repeat for the other rows.

| Select | Sort by | Check the sequence |
|---|---|---|
| MonthNameShort | MonthNumber | Jan, Feb, Mar … Dec |
| CalendarYearMonth | MonthSortKey | 2025-12, 2026-01, 2026-02 |
| FiscalYearMonth | FiscalPeriodSortKey | M01 through M12 within each financial year |

In **Report view**, rename the first page **Production**. Add a **Table** visual with `MonthNameShort`. Sort ascending. Check that January comes first. Remove this field before the plant test.

### 4.3 Create the financial year hierarchy

1. In the Data pane, right-click `DimDate[FiscalYear]` and select **Create hierarchy**. Rename the hierarchy **Fiscal Calendar**.
2. Right-click `FiscalQuarter` and choose **Add to hierarchy → Fiscal Calendar**. Repeat for `FiscalYearMonth`.
3. Expand the hierarchy and check the order **FiscalYear → FiscalQuarter → FiscalYearMonth**. April 2025 is month 01 of FY2025-26.

### 4.4 Test the same plant in two fact tables

With all dates included, place these fields in the temporary table. Use the menu beside each field to choose the calculation.

| Field | Calculation | Why |
|---|---|---|
| DimPlant[PlantName] | Don’t summarize | Show one row per plant |
| FactProduction[ProducedQtyUnits] | Sum | Add the units in all matching rows |
| FactQualityTest[QCResultID] | Count | Count tests without adding their ID numbers |

Check the total. Click a blank area, insert a **Slicer** and add `DimPlant[PlantName]`. Select **Verna Oncology Facility**.

| Selection | Units produced | Tests |
|---|---:|---:|
| All plants | 17,925,083 | 7,484 |
| Verna Oncology Facility | 3,036,362 | 1,322 |

- **One figure repeats across plants.** Check that fact table’s active PlantKey link. For tests, also check the merge in Section 2.
- **Neither figure changes.** Select the slicer, choose **Format → Edit interactions** and select **Filter** above the table.
- **Production is 17,921,682.** Clear the fiscal year filter. That smaller total belongs to Module 02.

### 4.5 Save the starting page

Clear the slicer and confirm the full totals return. Delete only the temporary visual. Keep the plant slicer. In Model view, right-click technical keys such as PlantKey and ProductKey and choose **Hide in report view**. Keep names, dates and equipment codes visible. Hidden keys still work in DAX. Save the report.

## 🧪 5. One month, two batch counts · 30 minutes

**Predict · 5 min** · A batch manufactured on 29 September 2024 was released on 15 October 2024 (BatchKey 1). Ask which month should count it for each event.

**Build · 10 min** · In FactProduction choose **New measure** twice. Keep both measures for Module 02.

```DAX
Total Batches = DISTINCTCOUNT(FactProduction[BatchKey])
```

```DAX
Released Batches =
CALCULATE(
    [Total Batches],
    USERELATIONSHIP(DimDate[DateKey], FactProduction[ReleaseDateKey]),
    FactProduction[ReleaseDateKey] > 0
)
```

**Compare · 10 min** · Clear plant filters. Create a clustered column chart with DimDate[CalendarYearMonth] on the X-axis and both measures on the Y-axis. Filter only this chart to January–March 2026. Rename Total Batches for this visual to **Manufactured Batches**. Verify March shows **53 manufactured and 54 released**.

**Explain · 5 min** · CALCULATE uses the release path for this measure only. The dashed line stays inactive in the model. The two groups can contain different batches. Subtracting the counts cannot identify the batches carried over. If both series match unexpectedly, inspect the calendar axis and the relationship used in each measure. Remove the practice chart after review and save both measures.

---

[Project guide](README.md) → [Production performance](Module-02_Production_Analytics.md)
