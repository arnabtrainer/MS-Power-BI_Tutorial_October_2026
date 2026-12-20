# Module 04 · Quality tests and deviations

*Nirvaan Pharma Ltd · Power BI hands-on project*

## 🎯 Distinguish test results from deviation cases

A batch can have several tests and a separate deviation record. Count each in its own table. A failed test alone does not establish that a deviation was opened for that result.

## 1. Create the measures

In `FactQualityTest`, create each measure separately. OOS means out of specification. The workbook records Fail and OOS as separate labels.

```DAX
Test Count = COUNTROWS(FactQualityTest)

Pass Count =
CALCULATE([Test Count], FactQualityTest[ResultStatus] = "Pass")

Pass Rate % = DIVIDE([Pass Count], [Test Count])

OOS Count =
CALCULATE([Test Count], FactQualityTest[ResultStatus] = "OOS")
```

Format Pass Rate % as a percentage with two decimals. Every recorded test, including a retest, contributes one row. Use the rate on a card with all result statuses in scope.

In `FactBatchDeviation`, add these measures.

```DAX
Deviation Count = COUNTROWS(FactBatchDeviation)

Open Cases =
CALCULATE([Deviation Count], FactBatchDeviation[DeviationStatus] = "Open")
```

## 2. Build the Quality page

Create **Quality** and add a `DimPlant[PlantName]` slicer. Place the test visuals on the left and deviation visuals on the right.

| Visual | Fields |
|---|---|
| Cards | Test Count, Pass Rate %, OOS Count, Open Cases |
| Test matrix | Rows DimQCTest[QCTestName], columns FactQualityTest[ResultStatus], values Test Count |
| Stacked bar | Y-axis DimDeviationReason[DeviationReasonName], X-axis Deviation Count, legend FactBatchDeviation[DeviationStatus] |
| Open case table | FactBatchDeviation[DeviationID] set to Don't summarize, DimBatch[BatchNumber], DimDeviationReason[Severity], DimDeviationReason[DeviationReasonName], Open Cases |

Filter only the case table to `DeviationStatus = Open`. Sort the test matrix by its OOS column. Select the matrix, choose **Format → Edit interactions** and set the interaction with the Pass Rate card to **None**. Selecting a single result status would otherwise change the denominator. Keep the plant slicer active for every visual.

## ✅ Check your result

Clear all selections. The matrix should total **7,484 tests** with **7,397 Pass**, **50 Fail** and **37 OOS**. The pass rate is **98.84%**. The deviation chart should show **405 closed** and **55 open** across **460 cases**. If only 55 cases appear in the chart, move the Open filter from the page to the case table.

## 🔎 Investigate a plant

Select **Verna Oncology Facility** and confirm **1,322 tests**. Identify a test with an OOS result and a reason with an open case, if present. Explain why matching a plant is insufficient to link the two records. For a closer check, add a temporary `DimBatch[BatchNumber]` slicer and compare the two sections for one batch. Remove the temporary slicer and save.

---

[Project guide](README.md) → [Equipment and downtime](Module-05_Equipment_and_Downtime.md)
