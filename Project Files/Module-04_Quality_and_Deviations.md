# Module 04 · Quality tests and deviations

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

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

<!-- INFOGRAPHIC PLACEHOLDER 04.01 | Infographics/Module04_01.png -->

**📊 Infographic 04.01 — Individual tests and all-pass batches**

![Individual tests and all-pass batches](Infographics/Module04_01.png)

*Compare the denominators. How does a single failed test affect the result for its batch?*

<!-- END INFOGRAPHIC 04.01 -->

In `FactBatchDeviation`, add these measures.

```DAX
Deviation Count = COUNTROWS(FactBatchDeviation)

Open Cases =
CALCULATE([Deviation Count], FactBatchDeviation[DeviationStatus] = "Open")
```

### Compare cases, affected batches and closures

Add these measures in `FactBatchDeviation`. Count distinct batches because a single batch can have several cases. The status condition matters because even the 55 open cases have a populated closure key.

```DAX
Batches With Deviations = DISTINCTCOUNT(FactBatchDeviation[BatchKey])

Closed Deviations =
CALCULATE(
    [Deviation Count],
    FactBatchDeviation[DeviationStatus] = "Closed",
    USERELATIONSHIP(DimDate[DateKey], FactBatchDeviation[ClosureDateKey])
)
```

Create a temporary matrix with `DimDate[FiscalYear]` as rows, Deviation Count and Closed Deviations as values. **FY2025-26** shows **140 reported** and **129 closed**. Some closures relate to earlier cases. Their difference alone cannot tell you how many cases remain open. Remove the matrix after checking.

<!-- INFOGRAPHIC PLACEHOLDER 04.02 | Infographics/Module04_02.png -->

**📊 Infographic 04.02 — Reported cases, closures and open deviations**

![Reported cases, closures and open deviations](Infographics/Module04_02.png)

*Locate the 28 closures from earlier reports. Why does subtracting closures from reports give a different result from the open count?*

<!-- END INFOGRAPHIC 04.02 -->

## 2. Build the Quality page

Create **Quality** and add a `DimPlant[PlantName]` slicer. Place the test visuals on the left and deviation visuals on the right.

| Visual | Fields |
|---|---|
| Cards | Test Count, Pass Rate %, OOS Count, Open Cases, Batches With Deviations |
| Test matrix | Rows DimQCTest[QCTestName], columns FactQualityTest[ResultStatus], values Test Count |
| Stacked bar | Y-axis DimDeviationReason[DeviationReasonName], X-axis Deviation Count, legend FactBatchDeviation[DeviationStatus] |
| Open case table | FactBatchDeviation[DeviationID] set to Don't summarize, DimBatch[BatchNumber], DimDeviationReason[Severity], DimDeviationReason[DeviationReasonName], Open Cases |

Filter only the case table to `DeviationStatus = Open`. Sort the test matrix by its OOS column. Select the matrix, choose **Format → Edit interactions** and set the interaction with the Pass Rate card to **None**. Selecting a single result status would otherwise change the denominator. Keep the plant slicer active for every visual.

## ✅ Check your result

Clear all selections. The matrix should total **7,484 tests** with **7,397 Pass**, **50 Fail** and **37 OOS**. The pass rate is **98.84%**. The deviation chart should show **405 closed** and **55 open** across **460 cases** affecting **297 distinct batches**. Across the complete dataset that is 297 of 1,500 manufactured batches (19.80%). Avoid dividing period-specific reports by production from the same month, since the batches may differ. If only 55 cases appear in the chart, move the Open filter from the page to the case table.

## 🧩 Extra practice · Did every test pass?

Add these measures in `FactQualityTest` and compare them in a temporary table with all result and test filters cleared.

```DAX
Tested Batches = DISTINCTCOUNT(FactQualityTest[BatchKey])

All Pass Batches =
COUNTROWS(
    FILTER(
        VALUES(FactQualityTest[BatchKey]),
        CALCULATE(COUNTROWS(FactQualityTest), FactQualityTest[ResultStatus] <> "Pass") = 0
    )
)

All Pass Batch % = DIVIDE([All Pass Batches], [Tested Batches])
```

The filter checks each batch for any non-passing result. **1,443 of 1,500 batches (96.20%)** passed every recorded test. Compare this with **98.84%** of individual tests. Retests are included, so this is not a first-attempt pass rate.

## 🔎 Investigate a plant

Select **Verna Oncology Facility** and confirm **1,322 tests**. Identify a test with an OOS result and a reason with an open case, if present. Explain why matching a plant is insufficient to link the two records. For a closer check, add a temporary `DimBatch[BatchNumber]` slicer and compare the two sections for one batch. Remove the temporary slicer and save.

---

[Project guide](README_v2.1.md) → [Equipment and downtime](Module-05_Equipment_and_Downtime_v2.1.md)
