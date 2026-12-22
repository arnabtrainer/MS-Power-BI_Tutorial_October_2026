# Project guide

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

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

Use one PBIX across both days. The six project modules occupy **five hours** including the date lab. Each session lasts 120 minutes. Demonstrate the first step of each task, let participants repeat it, then compare results before moving on.

<a id="delivery-plan"></a>

### 🗓️ Two-day delivery plan

| Day · Session | Time within session (minutes) | Participant outcome |
|---|---|---|
| 1 · 1 | 0–30 revision · 30–50 M basics · 50–70 let/in · 70–90 lists, records and tables · 90–120 custom function | Apply a reusable transformation to a practice query |
| 1 · 2 | 0–90 Module 01 · 90–120 date lab | Build 30 active and 4 inactive links. Compare two batch counts |
| 1 · 3 | 0–60 Module 02 · 60–90 Module 03 · 90–120 Module 04 | Explain a plan gap, identify at-risk stock and compare reported and closed cases |
| 2 · 4 | 0–30 Module 05 · 30–60 Module 06 · 60–105 special visuals · 105–120 troubleshooting | Rank losses and test the connected report |
| 2 · 5 | 0–60 Power BI Service · 60–120 team project | Trace refresh dependencies and start the team investigation |
| 2 · 6 | 0–60 team project · 60–80 presentations · 80–90 feedback · 90–120 assessment, support and questions | Defend one operational recommendation with checked figures |

**Total** · 720 minutes including 120 minutes of team work and 45 minutes of assessment, support and questions.

#### Project sequence · 300 minutes

```mermaid
flowchart TD
 A["01 · Model 90 min + date lab 30 min"] --> B["02 · Production 60 min"]
 B --> C["03 · Inventory 30 min"]
 C --> D["04 · Quality 30 min"]
 D --> E["05 · Downtime 30 min"]
 E --> F["06 · Consolidation 30 min"]
```

### 🧑‍🏫 Facilitation notes

- **Session 1** · Ask which side of a plant relationship must be unique. In a temporary blank query, run the M example below. Change a plant label, refresh and explain how the function handles nulls. Remove the practice query before importing the model.

```powerquery
let
    CleanLabel = (label as nullable text) as nullable text =>
        if label = null then null else Text.Proper(Text.Trim(label)),
    Sample = Table.FromRecords({[Plant = "  verna "], [Plant = null]}),
    Result = Table.AddColumn(Sample, "Clean plant", each CleanLabel([Plant]), type nullable text)
in
    Result
```

- **Sessions 2–4** · Follow each timed route first. Keep further exercises for group work or independent practice. Save trainer copies after the model, Production and the four-page report so anyone who falls behind can rejoin. Create these checkpoints in Desktop during rehearsal.
- **Special visuals** · Spend 10 minutes decomposing Lost Minutes by plant, equipment and reason. Use 10 minutes to explore associations with test failures using Key Influencers and test type. Allow 10 minutes for a waterfall of AOP Variance by plant or a ribbon chart of plant ranks by month. Use 15 minutes for a tooltip, drill-through and a reset bookmark. Ask which visual changes the next operational decision.
- **Service** · Allow 10 minutes for workspace roles, 15 for a demonstration of publishing the report and locating the semantic model, 15 for access and sharing, and 20 for source credentials, gateway mapping for local Excel, scheduled refresh and refresh history. Use an authorised training workspace. If access is limited, demonstrate from the trainer account and have groups map the refresh steps.
- **Team project** · Form five groups of five. Assign one question per group — output gap, expiry exposure, closure delays, equipment losses or cross-page filter consistency. Spend 10 minutes assigning roles and 50 building evidence. In Session 6 spend 35 minutes refining visuals, 15 checking another team's result and 10 preparing the recommendation.
- **Review** · Give each team four minutes to present its question, filter context, evidence and action. During feedback check the date used, the denominator and the business conclusion. Select five [assessment questions](MCQs_and_Assessment.md) for class and leave the remainder for revision.

### 🖼️ Visual placement guide

| Location | How to use the visual |
|---|---|
| This roadmap | Revised project sequence replaces the cropped phase graphic with older timings |
| [Module 01](Module-01_Data_Modeling.md#cardinality) | Pharma cardinality diagram replaces the banking example |
| [Module 02](Module-02_Production_Analytics.md#production-layout) | Production layout before page construction |
| [Module 03](Module-03_Inventory_and_Expiry.md#inventory-layout) | Inventory layout before page construction |

Keep the `assets` folder beside the Markdown files. The two supplied screenshots contain a blue overlay near the bottom. Use them for layout only. The twelve original infographics rely on their existing GitHub URLs and require online access. GitHub renders the two new Mermaid diagrams.

## 📂 Source workbook and model scope

The supplied `NirvaanPharma_DW.xlsx` contains **28 worksheets: 16 dimensions, 7 facts and 5 documentation sheets**. The six-module tutorial deliberately imports only 17 data sheets. Keep the remaining sheets in the source workbook for optional extensions; do not load them merely to match the workbook count.

| No. | Category | Source | Imported | Not imported |
|---:|---|---:|---:|---:|
| 1 | Dimensions | 16 | 11 | 5 |
| 2 | Facts | 7 | 6 | 1 |
| 3 | Data tables | 23 | 17 | 6 |
| 4 | Documentation | 5 | 0 | 5 |
| * | **All worksheets** | **28** | **17** | **11** |

Module 06 creates the disconnected `Production Metric` helper table inside Power BI, not in Excel. The final model therefore has 18 tables and 34 relationships if no other tables are added.

Counts below exclude headers and include any Not Applicable members. Descriptions follow the workbook's `01_TableOverview`; keys are worksheet identifier fields, not a certification of uniqueness.

### Dimension catalogue

| No. | Worksheet | Rows | Columns | Lookup key | Purpose and workbook notes | Analytical modules / status |
|---:|---|---:|---:|---|---|---|
| 1 | `DimDate` | 2,557 | 23 | DateKey | Calendar + Indian fiscal calendar (Apr-Mar), 01-Apr-2022 to 31-Mar-2029. Mark as the date table. Extends to 2029 so batch expiry dates are covered. | 02–05 |
| 2 | `DimTherapeuticArea` | 7 | 4 | TherapeuticAreaKey | Top level of the snowflaked product branch. | 02 |
| 3 | `DimProductForm` | 11 | 5 | ProductFormKey | Middle level of the product snowflake. Flatten into DimProduct as an exercise. | 02 |
| 4 | `DimProduct` | 45 | 17 | ProductKey | SKU master. 45 rows including the -1 Not Applicable member. | 02–04, 06 |
| 5 | `DimBatch` | 1,501 | 13 | BatchKey | Batch / lot master. Degenerate-style dimension carrying three date keys - the basis of the role-playing date exercise. | 02–05 |
| 6 | `DimPlant` | 5 | 9 | PlantKey | Four manufacturing sites. | 02–06 |
| 7 | `DimEquipment` | 102 | 8 | EquipmentKey | PARENT-CHILD hierarchy: Plant > Block > Line > Machine via ParentEquipmentKey. | 05; production model |
| 8 | `DimWarehouse` | 17 | 8 | WarehouseKey | Storage locations by plant, storage type and stock status (Released / Quarantine / Rejected). | 03 |
| 9 | `DimShift` | 4 | 6 | ShiftKey | Three shifts per day. | Not used — Shift-wise productivity and downtime |
| 10 | `DimOperator` | 90 | 9 | OperatorKey | Second PARENT-CHILD hierarchy: Plant Head > Department Manager > Operator via ParentOperatorKey. | Not used — Workforce and analyst analysis; parent-child hierarchy |
| 11 | `DimSupplier` | 30 | 12 | SupplierKey | SLOWLY CHANGING DIMENSION TYPE 2. SupplierID is the natural key, SupplierKey the surrogate. Use RowStartDate / RowEndDate / IsCurrentRow. | Not used — Supplier risk and SCD Type 2 |
| 12 | `DimMaterial` | 21 | 9 | MaterialKey | Raw and packaging material master. Links to DimSupplier on the natural key SupplierID. | Not used — Raw/packaging material cost and procurement |
| 13 | `DimCustomer` | 17 | 10 | CustomerKey | Dispatch destinations: hospitals, distributors, government tenders, export accounts. | Not used — Dispatch destination analysis |
| 14 | `DimQCTest` | 9 | 8 | QCTestKey | QC test master with specification limits. | 04 |
| 15 | `DimDeviationReason` | 11 | 6 | DeviationReasonKey | Reason codes for the deviation BRIDGE table. | 04 |
| 16 | `DimDowntimeReason` | 11 | 6 | DowntimeReasonKey | Downtime reason codes classified for OEE analysis. | 05 |

### Fact catalogue

| No. | Worksheet | Rows | Columns | Business grain / type | Purpose and workbook notes | Analytical modules / status |
|---:|---|---:|---:|---|---|---|
| 1 | `FactProduction` | 2,506 | 17 | Production record (batch, line, shift) | TRANSACTIONAL fact. Grain: one batch on one line in one shift. Carries three date keys (Manufacture / Release / Expiry) for the role-playing exercise. | 02, 03 guided lab, 06 |
| 2 | `FactProductionPlan` | 1,112 | 6 | Month × plant × product | Monthly plan at product x plant grain - COARSER than FactProduction. Use for plan-vs-actual across mismatched granularity. | 02, 06 |
| 3 | `FactInventorySnapshot` | 15,213 | 9 | Month-end inventory record | PERIODIC SNAPSHOT fact, month-end. QtyOnHandUnits and InventoryValueINR are SEMI-ADDITIVE: additive across product / plant / warehouse, NOT across time. | 03, 06 |
| 4 | `FactInventoryMovement` | 18,175 | 13 | Inventory movement transaction | TRANSACTIONAL inventory fact. Signed quantities (In positive, Out negative). Cumulative movements reconcile exactly to the snapshot. | Not used — Receipts, issues, dispatches and snapshot reconciliation |
| 5 | `FactQualityTest` | 7,484 | 10 | Individual QC result | QC results by batch and test. ResultValue is blank for pass/fail-only tests. | 04, 06 |
| 6 | `FactDowntime` | 4,661 | 8 | Downtime event | Event-level downtime in minutes, by equipment, shift and reason. | 05, 06 |
| 7 | `FactBatchDeviation` | 460 | 10 | Deviation case / bridge record | BRIDGE / many-to-many: one batch can raise several deviations, one reason spans many batches. | 04 |

### Supporting documentation worksheets

| No. | Worksheet | Rows | Purpose |
|---:|---|---:|---|
| 1 | `00_Readme` | 13 | Dataset instructions |
| 2 | `01_TableOverview` | 23 | Table catalogue and counts |
| 3 | `02_ModelGuide` | 39 | Original suggested relationships |
| 4 | `03_LabExercises` | 20 | Optional lab exercises |
| 5 | `04_DataDictionary` | 226 | Column descriptions and suggested data types |

### Optional extensions (outside the six-module session)

| No. | Unused table | Why excluded | Future exercise |
|---:|---|---|---|
| 1 | `DimShift` | No shift-level reporting | Shift-wise productivity and downtime |
| 2 | `DimOperator` | No employee-level reporting | Workforce and analyst analysis; parent-child hierarchy |
| 3 | `DimSupplier` | No supplier analytics | Supplier risk and SCD Type 2 |
| 4 | `DimMaterial` | No procurement analytics | Raw/packaging material cost and procurement |
| 5 | `DimCustomer` | No customer-level reporting | Dispatch destination analysis |
| 6 | `FactInventoryMovement` | Module 03 uses periodic balances, not movement transactions | Receipts, issues, dispatches and snapshot reconciliation |

The workbook describes cumulative movements as reconciling to snapshots; validate this in a separate exercise before relying on it. SupplierID is a natural key with historical versions, so do not assume it is unique in DimSupplier.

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
| 32 | DimDate[DateKey] | FactProduction[ExpiryDateKey] | Output by expiry month | Manufacture date is default | 03 guided lab |
| 33 | DimDate[DateKey] | FactInventorySnapshot[ExpiryDateKey] | Stock by expiry month | Snapshot date is default | 03 guided lab |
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

### Workbook Model Guide versus the tutorial

| Relationship status | Excel `02_ModelGuide` | Module 01 |
|---|---:|---:|
| Active | 34 | 30 |
| Inactive | 5 | 4 |
| Total | 39 | 34 |

Follow Module 01, not the original Excel guide, when building the six-module model. The comparison below is based on exact source and target columns.

| Change | Source | Target | Rationale |
|---|---|---|---|
| Added | `DimBatch[BatchKey]` | `FactDowntime[BatchKey]` | Shared batch or product analysis |
| Added | `DimPlant[PlantKey]` | `FactBatchDeviation[PlantKey]` | Shared plant filtering (quality requires the Module 01 merge) |
| Added | `DimPlant[PlantKey]` | `FactDowntime[PlantKey]` | Shared plant filtering (quality requires the Module 01 merge) |
| Added | `DimPlant[PlantKey]` | `FactQualityTest[PlantKey]` | Shared plant filtering (quality requires the Module 01 merge) |
| Added | `DimProduct[ProductKey]` | `FactBatchDeviation[ProductKey]` | Shared batch or product analysis |
| Omitted (active) | `DimBatch[BatchKey]` | `FactInventoryMovement[BatchKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimCustomer[CustomerKey]` | `FactInventoryMovement[CustomerKey]` | Outside selected worksheet scope |
| Omitted (inactive) | `DimDate[DateKey]` | `FactInventoryMovement[ExpiryDateKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimDate[DateKey]` | `FactInventoryMovement[MovementDateKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimOperator[OperatorKey]` | `FactProduction[OperatorKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimOperator[OperatorKey]` | `FactQualityTest[AnalystOperatorKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimProduct[ProductKey]` | `FactInventoryMovement[ProductKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimShift[ShiftKey]` | `FactDowntime[ShiftKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimShift[ShiftKey]` | `FactProduction[ShiftKey]` | Outside selected worksheet scope |
| Omitted (active) | `DimWarehouse[WarehouseKey]` | `FactInventoryMovement[WarehouseKey]` | Outside selected worksheet scope |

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
