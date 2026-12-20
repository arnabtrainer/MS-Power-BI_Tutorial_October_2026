# Module 01 · Build the data model

*Nirvaan Pharma Ltd · Power BI hands-on project*

## 🎯 Make one plant selection work across the report

A batch can have several production records, tests and downtime events. Connecting these events directly can multiply rows. Instead, use dimension tables to filter each set of events independently.

## 1. Import the project tables

Select **Home → Get data → Excel workbook**, open `NirvaanPharma_DW.xlsx`, select the following 15 sheets and choose **Transform Data**.

| Purpose | Sheets |
|---|---|
| Shared filters | DimDate, DimPlant, DimBatch, DimProduct |
| Product classification | DimProductForm, DimTherapeuticArea |
| Operational detail | DimWarehouse, DimQCTest, DimDeviationReason, DimEquipment, DimDowntimeReason |
| Records to analyse | FactProduction, FactInventorySnapshot, FactQualityTest, FactBatchDeviation, FactDowntime |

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
| DimPlant[PlantKey] | PlantKey in all five fact tables | 5 |
| DimBatch[BatchKey] | BatchKey in all five fact tables | 5 |
| DimProduct[ProductKey] | ProductKey in FactProduction, FactInventorySnapshot, FactQualityTest, FactBatchDeviation | 4 |
| DimDate[DateKey] | FactProduction[ManufactureDateKey], FactInventorySnapshot[SnapshotDateKey], FactQualityTest[TestDateKey], FactBatchDeviation[ReportedDateKey], FactDowntime[DateKey] | 5 |
| DimTherapeuticArea[TherapeuticAreaKey] | DimProductForm[TherapeuticAreaKey] | 1 |
| DimProductForm[ProductFormKey] | DimProduct[ProductFormKey] | 1 |
| DimWarehouse[WarehouseKey] | FactInventorySnapshot[WarehouseKey] | 1 |
| DimQCTest[QCTestKey] | FactQualityTest[QCTestKey] | 1 |
| DimDeviationReason[DeviationReasonKey] | FactBatchDeviation[DeviationReasonKey] | 1 |
| DimEquipment[EquipmentKey] | FactDowntime[EquipmentKey] | 1 |
| DimDowntimeReason[DowntimeReasonKey] | FactDowntime[DowntimeReasonKey] | 1 |

You should have **26 active relationships**. Leave PlantKey on DimBatch, DimEquipment and DimWarehouse unrelated to DimPlant. Extra routes can make filter paths ambiguous. Product filters do not reach downtime in this model.

## 4. Prepare the calendar and test the model

1. Select DimDate and choose **Table tools → Mark as date table** using `Date`. Select `CalendarYearMonth` and choose **Column tools → Sort by column → MonthSortKey**.
2. Rename the first report page **Production**. Add a slicer using `DimPlant[PlantName]` and a temporary table with `DimPlant[PlantName]`, **Sum** of `FactProduction[ProducedQtyUnits]` and **Count** of `FactQualityTest[QCResultID]`.
3. Select **Verna Oncology Facility**. Expect **3,036,362 units** and **1,322 tests**. If one figure repeats across plants, check its PlantKey link and the slicer interaction.
4. Clear the slicer, remove the temporary table and keep the slicer. Save the file.

---

[Project guide](README.md) → [Production performance](Module-02_Production_Analytics.md)
