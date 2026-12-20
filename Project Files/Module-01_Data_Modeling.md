# Module 01 · Build the data model

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Make one plant selection work across the report

A batch can have several production records, tests and downtime events. Connecting these events directly can multiply rows. Instead, use dimension tables to filter each set of events independently.

## 1. Import the project tables

Select **Home → Get data → Excel workbook**, open `NirvaanPharma_DW.xlsx`, select the following 17 sheets and choose **Transform Data**.

| Purpose | Sheets |
|---|---|
| Shared filters | DimDate, DimPlant, DimBatch, DimProduct |
| Product classification | DimProductForm, DimTherapeuticArea |
| Operational detail | DimWarehouse, DimQCTest, DimDeviationReason, DimEquipment, DimDowntimeReason |
| Records to analyse | FactProduction, FactProductionPlan, FactInventorySnapshot, FactQualityTest, FactBatchDeviation, FactDowntime |

Check that the first row contains field names. Use **Use First Row as Headers** only if you see Column1, Column2 and so on. Keep the exact sheet names. Set all relationship keys, unit counts and `DurationMinutes` to **Whole Number**, `InventoryValueINR` to **Fixed decimal number**, and `DimDate[Date]` and `DimBatch[ExpiryDate]` to **Date**. Keep numeric date keys as integers.

## 2. Add the missing plant to quality tests

`FactQualityTest` identifies a batch but lacks a plant. Each batch has one plant, so you can retrieve it without guessing from the product.

1. Select `FactQualityTest` and choose **Home → Merge Queries**. Use the option that updates the current query.
2. Choose `DimBatch` as the second table. Select `BatchKey` in both previews. Choose **Left Outer** to retain every test.
3. Expand the new table column. Select only `PlantKey`, clear **Use original column name as prefix** and confirm. Set the new field to Whole Number.
4. Choose **Close & Apply**. The result should still contain **7,484 tests**. If the count increases, inspect the merge key and check for duplicate batch keys in DimBatch.

## 3. Build the relationships

Open **Model view → Manage relationships**. In this new project remove any automatically detected links outside the list below. Keep matching links. Create each missing pair with **one-to-many (1 to *)**, **Single** filter direction from dimension to target and **Active** selected. Each comma-separated target represents a separate relationship.

| One side | Many side | Number |
|---|---|---:|
| DimPlant[PlantKey] | PlantKey in all six fact tables | 6 |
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

<!-- INFOGRAPHIC PLACEHOLDER 01.01 | Infographics/Module01_01.png -->

**📊 Infographic 01.01 — How plant filters reach the fact tables**

![How plant filters reach the fact tables](Infographics/Module01_01.png)

*Follow the DimPlant row across all six facts. Which fact has no direct link to DimBatch?*

<!-- END INFOGRAPHIC 01.01 -->

### Add four alternative dates

Create the next four links from `DimDate[DateKey]` with the same cardinality and direction. **Clear Make this relationship active** for each. Confirm that the four lines are dashed. A measure can use `USERELATIONSHIP` to switch the date it analyses without changing the default for other visuals.

| Many side | Default event | Alternative question |
|---|---|---|
| FactProduction[ReleaseDateKey] | Manufacture | Which batches were released? |
| FactProduction[ExpiryDateKey] | Manufacture | When do the manufactured units expire? |
| FactInventorySnapshot[ExpiryDateKey] | Snapshot | Which stock in a selected balance expires in a given month? |
| FactBatchDeviation[ClosureDateKey] | Report | Which cases closed? |

**Model check** · 11 dimensions + 6 facts, with 30 active and 4 inactive links. The plan has one row per month, plant and product. It has no batch or machine allocation. A batch filter therefore cannot narrow the plan.

<!-- INFOGRAPHIC PLACEHOLDER 01.02 | Infographics/Module01_02.png -->

**📊 Infographic 01.02 — Active and inactive date relationships**

![Active and inactive date relationships](Infographics/Module01_02.png)

*Trace deviation #1 from February to April. Which financial year counts its closure?*

<!-- END INFOGRAPHIC 01.02 -->

## 4. Prepare the calendar and test the model

1. Select DimDate and choose **Table tools → Mark as date table** using `Date`. Select `CalendarYearMonth` and choose **Column tools → Sort by column → MonthSortKey**. Repeat for `FiscalYearMonth` by `FiscalPeriodSortKey` and `MonthNameShort` by `MonthNumber`. Create a hierarchy on `FiscalYear` and add `FiscalQuarter` then `FiscalYearMonth`. April is the first fiscal month.
2. Rename the first report page **Production**. Add a slicer using `DimPlant[PlantName]` and a temporary table with `DimPlant[PlantName]`, **Sum** of `FactProduction[ProducedQtyUnits]` and **Count** of `FactQualityTest[QCResultID]`.
3. Select **Verna Oncology Facility**. Expect **3,036,362 units** and **1,322 tests**. If one figure repeats across plants, check its PlantKey link and the slicer interaction.
4. Clear the slicer, remove the temporary table and keep the slicer. In Model view, hide technical relationship keys from report view using **Hide in report view**. Keep descriptive fields, dates and equipment codes visible. Hidden keys remain available to DAX. Save the file.

---

[Project guide](README_v2.1.md) → [Production performance](Module-02_Production_Analytics_v2.1.md)
