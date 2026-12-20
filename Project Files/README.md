# Project guide

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Your assignment

Build one Power BI report for the operations team at Nirvaan Pharma Ltd, a fictional pharmaceutical manufacturer. A manager wants to know where output missed plan, which batches need an expiry review, how quality results vary and which equipment losses deserve investigation. Use the Verna Oncology Facility as your first example, then compare it with another site.

**Your model** uses 17 Excel sheets and 34 relationships. The field parameter in Module 6 creates a separate helper table inside Power BI. All records are synthetic.

**Reporting scope** · Compare the Annual Operating Plan (AOP) and actuals from April 2023 through March 2026. Keep other pages independent so later quality and closure records remain visible. A date on one page can represent a different business event on another.

## 📂 Get started

1. Extract the package. Keep the Markdown files together so their links work. Open them in a Markdown preview that supports HTML details, such as VS Code preview.
2. Open Power BI Desktop and create a blank report. Keep `NirvaanPharma_DW.xlsx` in a stable location so refresh can find it.
3. Follow the modules in order. Save your work as `Nirvaan_Operations_v2.pbix` and continue in that same file throughout.

| Open in order | What you will finish |
|---|---|
| 1. [Build the data model](Module-01_Data_Modeling.md) | A model that filters six fact tables |
| 2. [Production performance](Module-02_Production_Analytics.md) | A Production page comparing plan and output |
| 3. [Inventory and expiry](Module-03_Inventory_and_Expiry.md) | An Inventory page for a selected snapshot |
| 4. [Quality tests and deviations](Module-04_Quality_and_Deviations.md) | A Quality page separating test outcomes and deviations |
| 5. [Equipment and downtime](Module-05_Equipment_and_Downtime.md) | A Downtime page ranking losses |
| 6. [Connect and test the report](Module-06_Project_Consolidation.md) | A connected four-page report and a plant access test |
| 7. [Self-assessment](MCQs_and_Assessment.md) | 20 questions with expandable explanations |

## 📚 Session roadmap and learning outcomes

Complete the six modules sequentially in the same PBIX. The following is a suggested 10-hour delivery allocation, not a change to the individual tutorials.

| Module | Suggested time | Hands-on activities | Deliverable |
|---|---:|---|---|
| 01 | 2 h | Power Query, data types, merge PlantKey, 34 relationships, fiscal calendar, filter validation | Shared semantic model |
| 02 | 2 h | DAX measures, AOP variance, yield, YoY, FYTD, release dates, conditional formatting | Production page |
| 03 | 1.5 h | RELATED, expiry bands, single-snapshot measures, INR exposure, alternative expiry dates | Inventory page |
| 04 | 1.5 h | Test outcomes, deviations, closure dates, affected batches, visual interactions | Quality page |
| 05 | 1.25 h | Event frequency, lost minutes, reason share, planned/unplanned losses | Downtime page |
| 06 | 1.75 h | Field parameter, synced plant slicer, navigation, drill-through, RLS, assessment and optional publishing | Integrated report |
| **Total** | **10 h** | | |

## 📂 Source workbook and model scope

The current six-module tutorial specifies **17 imported worksheets** (11 dimensions and 6 facts). The original workbook may contain 16 dimensions and 7 facts (23 sheets), as suggested by the trainer, but the workbook itself was not available for inspection during this revision. Do not treat those source counts as verified. An earlier tutorial mentions Inventory Movement; its exact worksheet name and schema are not confirmed. The five possible additional dimensions are likewise not identified. Do not import or create relationships for them merely to match a count.

| Category | Confirmed tutorial scope | Proposed source count (unverified) |
|---|---:|---:|
| Dimensions | 11 | 16 |
| Facts | 6 | 7 |
| Total | 17 | 23 |

Module 06 creates the disconnected `Production Metric` helper table inside Power BI, not in Excel. If no other tables are added, the final model has 18 tables and still 34 relationships.

### Dimension catalogue

Dimensions describe the entities used to group and filter facts. Keys below are the relationship keys specified by Module 01, not independently audited workbook constraints.

| Worksheet | Lookup key | Purpose | Analytical modules |
|---|---|---|---|
| DimDate | DateKey | Calendar, financial year, month and alternative event dates | 02–05 |
| DimPlant | PlantKey | Manufacturing facilities; common plant filter and RLS | 02–06 |
| DimBatch | BatchKey | Batch identity, number and expiry date | 02–05 |
| DimProduct | ProductKey | Pharmaceutical product identity and product comparisons | 02–04, 06 |
| DimProductForm | ProductFormKey | Classifies products by form; intermediate classification | 02 |
| DimTherapeuticArea | TherapeuticAreaKey | Therapeutic portfolio classification via product form | 02 |
| DimWarehouse | WarehouseKey | Storage locations and stock comparison | 03 |
| DimQCTest | QCTestKey | Quality test types and outcomes by test | 04 |
| DimDeviationReason | DeviationReasonKey | Deviation causes and severity | 04 |
| DimEquipment | EquipmentKey | Machine codes, names and types | 05; production model |
| DimDowntimeReason | DowntimeReasonKey | Loss causes and planned/unplanned categories | 05 |

### Fact catalogue

Facts store measurable business records. Grain means what a row represents; the descriptions below reflect the tutorial rather than a verified uniqueness audit.

| Worksheet | Business grain | Purpose and example metrics | Modules |
|---|---|---|---|
| FactProduction | Production record; batches may span multiple rows | Produced, good and rejected units, yield, distinct batches, releases | 02, 03 extra practice, 06 |
| FactProductionPlan | Month × plant × product | AOP units, variance, achievement | 02, 06 |
| FactInventorySnapshot | Stock record at a closing snapshot | Quantity, INR value, expiry exposure | 03, 06 |
| FactQualityTest | Individual test result, including retests | Test count, pass rate, OOS | 04, 06 |
| FactBatchDeviation | Deviation case | Open/closed cases, affected batches | 04 |
| FactDowntime | Downtime event | Stop events, duration, reason share | 05, 06 |

All 17 listed worksheets are imported in Module 01. The module column identifies their principal analytical use, including indirect filter paths where applicable.

## 🔗 Relationships: purpose and design rationale

Create all 34 relationships in Module 01: 28 direct active dimension-to-fact links, 2 active classification links and 4 inactive alternative date links. All use one-to-many cardinality and single-direction filtering from the lookup side. Later modules reuse these links; no extra physical relationship is required by their instructions.

### All 30 active relationships

| No. | One-side column | Many-side column | Why the relationship exists |
|---:|---|---|---|
| 1 | `DimPlant[PlantKey]` | `FactProduction[PlantKey]` | Actual output by facility |
| 2 | `DimPlant[PlantKey]` | `FactProductionPlan[PlantKey]` | AOP by facility |
| 3 | `DimPlant[PlantKey]` | `FactInventorySnapshot[PlantKey]` | Stock by facility |
| 4 | `DimPlant[PlantKey]` | `FactQualityTest[PlantKey]` | Test outcomes by facility; key retrieved in Power Query |
| 5 | `DimPlant[PlantKey]` | `FactBatchDeviation[PlantKey]` | Cases by facility |
| 6 | `DimPlant[PlantKey]` | `FactDowntime[PlantKey]` | Equipment losses by facility |
| 7 | `DimBatch[BatchKey]` | `FactProduction[BatchKey]` | Output and batch traceability |
| 8 | `DimBatch[BatchKey]` | `FactInventorySnapshot[BatchKey]` | Stock and expiry by batch |
| 9 | `DimBatch[BatchKey]` | `FactQualityTest[BatchKey]` | Tests by batch |
| 10 | `DimBatch[BatchKey]` | `FactBatchDeviation[BatchKey]` | Cases by batch |
| 11 | `DimBatch[BatchKey]` | `FactDowntime[BatchKey]` | Stops associated with batches |
| 12 | `DimProduct[ProductKey]` | `FactProduction[ProductKey]` | Output by product |
| 13 | `DimProduct[ProductKey]` | `FactProductionPlan[ProductKey]` | AOP by product |
| 14 | `DimProduct[ProductKey]` | `FactInventorySnapshot[ProductKey]` | Stock by product |
| 15 | `DimProduct[ProductKey]` | `FactQualityTest[ProductKey]` | Test results by product; drill-through |
| 16 | `DimProduct[ProductKey]` | `FactBatchDeviation[ProductKey]` | Deviation cases by product |
| 17 | `DimDate[DateKey]` | `FactProduction[ManufactureDateKey]` | Default manufacturing period |
| 18 | `DimDate[DateKey]` | `FactInventorySnapshot[SnapshotDateKey]` | Default closing balance date |
| 19 | `DimDate[DateKey]` | `FactQualityTest[TestDateKey]` | Default testing period |
| 20 | `DimDate[DateKey]` | `FactBatchDeviation[ReportedDateKey]` | Default case reporting period |
| 21 | `DimDate[DateKey]` | `FactDowntime[DateKey]` | Default stop-event period |
| 22 | `DimDate[DateKey]` | `FactProductionPlan[PlanMonthDateKey]` | Monthly plan period |
| 23 | `DimTherapeuticArea[TherapeuticAreaKey]` | `DimProductForm[TherapeuticAreaKey]` | Therapeutic area filters product forms |
| 24 | `DimProductForm[ProductFormKey]` | `DimProduct[ProductFormKey]` | Product form filters products |
| 25 | `DimWarehouse[WarehouseKey]` | `FactInventorySnapshot[WarehouseKey]` | Warehouse stock analysis |
| 26 | `DimQCTest[QCTestKey]` | `FactQualityTest[QCTestKey]` | Test-type comparisons |
| 27 | `DimDeviationReason[DeviationReasonKey]` | `FactBatchDeviation[DeviationReasonKey]` | Case causes and severity |
| 28 | `DimEquipment[EquipmentKey]` | `FactDowntime[EquipmentKey]` | Machine-level losses |
| 29 | `DimEquipment[EquipmentKey]` | `FactProduction[EquipmentKey]` | Machine-level production |
| 30 | `DimDowntimeReason[DowntimeReasonKey]` | `FactDowntime[DowntimeReasonKey]` | Loss causes and categories |

### All four inactive relationships

| No. | One side | Many side | Business purpose | Why inactive | Tutorial use |
|---:|---|---|---|---|---|
| 31 | DimDate[DateKey] | FactProduction[ReleaseDateKey] | Released batches by period | Manufacture date is default | 02 Released Batches |
| 32 | DimDate[DateKey] | FactProduction[ExpiryDateKey] | Output by expiry month | Manufacture date is default | 03 extra practice |
| 33 | DimDate[DateKey] | FactInventorySnapshot[ExpiryDateKey] | Stock by expiry month | Snapshot date is default | 03 extra practice |
| 34 | DimDate[DateKey] | FactBatchDeviation[ClosureDateKey] | Closed cases by closure period | Reported date is default | 04 Closed Deviations |

A solid line denotes an active relationship; a dashed line denotes an inactive relationship. `USERELATIONSHIP` inside `CALCULATE` selects an existing alternative path for that calculation, without permanently changing the model.

```DAX
Closed Deviations =
CALCULATE(
    [Deviation Count],
    FactBatchDeviation[DeviationStatus] = "Closed",
    USERELATIONSHIP(DimDate[DateKey], FactBatchDeviation[ClosureDateKey])
)
```

The status condition is necessary because even open cases have populated closure keys. A case reported in February 2025 and closed in April 2025 belongs to different financial years depending on the selected date path.

### Design decisions and intentionally omitted links

| Decision | Rationale |
|---|---|
| Shared dimensions and single-direction filters | Consistent slicers and predictable filter paths |
| No direct fact-to-fact joins | Different grains can cause row multiplication and misleading totals |
| No DimPlant links to DimBatch, DimEquipment or DimWarehouse | Avoid redundant routes to facts already filtered directly by plant |
| No batch or equipment link to FactProductionPlan | AOP is monthly by plant and product, not allocated to batches or machines |
| No DimProduct link to FactDowntime | Product filtering of downtime is not supported by this model |
| Therapeutic area → product form → product | Classification filters travel through the existing snowflake chain |
| Disconnected Production Metric parameter | Changes the selected measure, not the physical model |

## 📊 Analytical reference and validation

| Module | Main calculations and techniques | Expected checkpoint |
|---|---|---|
| 01 | Merge, fiscal calendar, relationship checks | All dates: 17,925,083 units; 7,484 tests; Verna: 3,036,362 units and 1,322 tests |
| 02 | Produced/Good/Rejected Units, Yield %, Rejection %, Total Batches, AOP Units, AOP Variance, AOP Achievement %, Previous Year Production, Production YoY %, Production FYTD, Released Batches | Three plan years: 17,921,682 actual vs 18,080,277 plan; −158,595 variance; 99.12% achievement |
| 03 | Snapshot Date, Expiry Band, Stock Units, Stock INR, Due Soon Units, Expiry Risk Value, Expired Value, Expiry Risk %, alternative expiry measures | 31 March 2026: 2,883,108 units; ₹1,125,246,963.57; near-expiry 54,305 units and ₹10,328,940.79 |
| 04 | Test Count, Pass Count, Pass Rate %, OOS Count, Deviation Count, Open Cases, Batches With Deviations, Closed Deviations; optional all-pass batch measures | 7,397 Pass, 50 Fail, 37 OOS; 98.84% pass; 405 closed and 55 open cases |
| 05 | Stop Events, Lost Minutes, Average Minutes per Event, Unplanned Minutes, Unplanned %, Reason Share % | 4,661 events; 94,850 minutes; 20.35 average; 69.72% unplanned |
| 06 | Field parameter, sync slicers, page navigator, drill-through, static RLS | Gemtaxa 1 g: 9,959 rejected units, 166 tests all passing; Verna role checks below |

### Interpret the numbers correctly

- Production: compare at the monthly plan grain. The three plan years exclude 3,401 units manufactured on 1 April 2026. FYTD requires a single fiscal year. Release date −1 is not a valid release.
- Inventory: select one snapshot; do not sum balances across dates. Expiry is relative to the historical snapshot. Exposure is not realised loss. Keep the near-expiry review filter on the table only.
- Quality: a test is not a deviation case. Retests count as individual records. The 98.84% test pass rate differs from the optional 96.20% all-pass batch rate. FY2025-26 has 140 reports and 129 closures; subtracting them does not measure open cases.
- Downtime: use the event log alone, not production downtime added to it. Compare frequency and duration; protect the unplanned percentage card from category selection.
- Consolidation: sync plant only; keep page-specific dates and other slicers local. Drill through using ProductName with Keep all filters off. Clear drill-through filters after the exercise.

### Final role validation (Module 06)

Create `Verna_Review` on DimPlant with `[PlantKey] = 3`. Use View as, then Stop viewing. Keep the production page's three plan years and inventory snapshot as specified.

| Page | All plants | Verna role |
|---|---:|---:|
| Production units | 17,921,682 | 3,036,362 |
| Inventory units | 2,883,108 | 442,289 |
| Quality tests | 7,484 | 1,322 |
| Downtime events | 4,661 | 782 |

A slicer is not security. Desktop role testing does not assign service access. Other lookup lists may still display names from other plants under single-direction filtering. Publish only to an authorised practice workspace and assign approved viewers in semantic model Security before sharing.

## 📝 Assessment and completion checklist

- [ ] Complete all six modules in order and save the same PBIX after each.
- [ ] Confirm 17 imported tables and 30 active + 4 inactive relationships before creating the field parameter.
- [ ] Validate the four report pages against the specified filter contexts.
- [ ] Test metric switching, navigation, drill-through, synced plant selection and Verna RLS.
- [ ] Remove temporary visuals and filters; retain intended page and visual filters.
- [ ] Complete the [20-question self-assessment](MCQs_and_Assessment.md) and explain one finding and follow-up question per page.

## 🧭 Working conventions

- **Measures** respond to your selections. Right-click the named table, choose **New measure**, paste one formula and press Enter. Replace the entire default expression, including the name. Copy one code block at a time, in order. Select **Measure tools → Format** for percentages or currency.
- **Calculated columns** assign a value to each row. Use **New column** only where indicated. If a formula uses `RELATED`, first check that the relationship exists.
- **Checkpoints** use the supplied workbook. Clear slicers, visual selections and filters before comparing results, except for any selection specified in the check. Set card display units to **None** to see full numbers.
- **Business dates** have different meanings. A production record uses manufacture date, a test uses test date and inventory represents a single closing balance. Avoid applying a shared date selection across these pages.

## 🧭 Before you start each page

Use **+** to create a blank page. Double-click the tab to rename it. Click an empty part of the canvas before adding a new visual. To change an existing visual, select it first and drag fields into the named areas in **Build visual**.

| Page | Keep this selection for the final check | Expected result across all plants |
|---|---|---:|
| Production | FY2023-24 through FY2025-26 on this page only | 17,921,682 units |
| Inventory | One snapshot, 31 March 2026 | 2,883,108 units |
| Quality | All test dates and statuses | 7,484 tests |
| Downtime | All dates and equipment | 4,661 events |

**If a number differs**, clear selected chart marks and check the slicers. Then inspect **Filters on this visual**, **Filters on this page** and **Filters on all pages**. Leave the last area empty for this project.

**If an image does not appear**, open the Markdown with internet access and allow images from GitHub. The written steps and checkpoints work independently of the images. The workbook is supplied separately.

## 💡 Keep the report easy to read

Place slicers at the top, summary cards beneath them and a trend or comparison above the detailed table. Use the same plant field on all pages. Format ratios as percentages with two decimals. Use temporary tables for checks and remove them when finished. Save after each module.

## ✅ Final deliverable

Save four report pages named **Production**, **Inventory**, **Quality** and **Downtime**. Be ready to explain one finding from each page, the filters behind it and one question the data leaves unanswered.

---

[Build the data model](Module-01_Data_Modeling.md)
