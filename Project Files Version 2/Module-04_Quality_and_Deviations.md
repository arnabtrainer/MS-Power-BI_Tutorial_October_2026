# Module 04 · Quality tests and deviations

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Distinguish test results from deviation cases

A batch can have several tests and a separate deviation record. Count each in its own table. A failed test alone does not establish that a deviation was opened for that result.

Create a blank page named **Quality** now. Keep all dates in scope. Put a `DimPlant[PlantName]` slicer at the top and leave it clear. Use this page for the temporary checks below.

## ⏱️ Session 3 · 30 minutes

- 8 min · Count tests and calculate pass rate
- 7 min · Count reported and closed cases
- 10 min · Build the test and date matrices
- 5 min · Interpret the difference

**Class activity** · Use one test matrix and one fiscal comparison. Leave the all-pass extension and detailed plant investigation for team work.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Create the measures

### 1.1 Count individual results

In `FactQualityTest`, create each measure separately. OOS means out of specification. The workbook records Fail and OOS as separate labels.

```DAX
Test Count = COUNTROWS(FactQualityTest)
```

```DAX
Pass Count =
CALCULATE([Test Count], FactQualityTest[ResultStatus] = "Pass")
```

```DAX
Pass Rate % = DIVIDE([Pass Count], [Test Count])
```

```DAX
OOS Count =
CALCULATE([Test Count], FactQualityTest[ResultStatus] = "OOS")
```

Format Pass Rate % as a percentage with two decimals. Every recorded test, including a retest, contributes one row. Use the rate on a card with all result statuses in scope.

<img width="100%" alt="Individual tests and all-pass batches" src="https://github.com/user-attachments/assets/f340fe47-136b-4c0e-a77c-25bfda0b8235" />

**📊 Infographic 04.01 — Individual tests and all-pass batches**

*Compare the denominators. How does a single failed test affect the result for its batch?*

### 1.2 Count deviation cases

In `FactBatchDeviation`, add these measures. Open Cases follows the recorded status, even when a closure key exists.

```DAX
Deviation Count = COUNTROWS(FactBatchDeviation)
```

```DAX
Open Cases =
CALCULATE([Deviation Count], FactBatchDeviation[DeviationStatus] = "Open")
```

### 1.3 Compare cases, affected batches and closures

Add these measures in `FactBatchDeviation`. Count distinct batches because a single batch can have several cases. The status condition matters because even the 55 open cases have a populated closure key.

```DAX
Batches With Deviations = DISTINCTCOUNT(FactBatchDeviation[BatchKey])
```

```DAX
Closed Deviations =
CALCULATE(
    [Deviation Count],
    FactBatchDeviation[DeviationStatus] = "Closed",
    USERELATIONSHIP(DimDate[DateKey], FactBatchDeviation[ClosureDateKey])
)
```

**Guided comparison** · Predict whether annual closures must equal reports. Create a temporary matrix with `DimDate[FiscalYear]` as rows, Deviation Count and Closed Deviations as values. **FY2025-26** shows **140 reported** and **129 closed**. Some closures relate to earlier cases. Their difference alone cannot tell you how many cases remain open. Remove the matrix after checking.

<img width="100%" alt="Reported cases, closures and open deviations" src="https://github.com/user-attachments/assets/3a60495d-7fe2-4130-9856-487708bb4844" />

**📊 Infographic 04.02 — Reported cases, closures and open deviations**

*Locate the 28 closures from earlier reports. Why does subtracting closures from reports give a different result from the open count?*

## 2. Build the Quality page

Keep the existing plant slicer. Place test visuals on the left and deviation visuals on the right. Add each item below as a separate visual.

| Visual | Fields |
|---|---|
| Cards | Test Count, Pass Rate %, OOS Count, Open Cases, Batches With Deviations |
| Test matrix | Rows DimQCTest[QCTestName], columns FactQualityTest[ResultStatus], values Test Count |
| Stacked bar | Y-axis DimDeviationReason[DeviationReasonName], X-axis Deviation Count, legend FactBatchDeviation[DeviationStatus] |
| Open case table | FactBatchDeviation[DeviationID] set to Don't summarize, DimBatch[BatchNumber], DimDeviationReason[Severity], DimDeviationReason[DeviationReasonName], Open Cases |

### 2.1 Keep the filters separate

1. Select the case table. Drag `FactBatchDeviation[DeviationStatus]` into **Filters on this visual** and choose **Open**. Leave both statuses visible on the bar chart.
2. In the test matrix, click the OOS column heading to sort descending. Select the matrix and open **Format → Edit interactions**.
3. Select **None** above the Pass Rate % card. Repeat above the OOS Count card to keep both figures stable when selecting a result. Exit **Edit interactions**.
4. Select a Fail cell, then clear it. The two protected cards should stay unchanged. Select a plant to check that the plant slicer can still filter both cards.

## ✅ Check your result

Clear the plant and chart selections. Keep the Open filter on the case table.

| Check | Expected result |
|---|---|
| Test matrix | 7,397 Pass + 50 Fail + 37 OOS = 7,484 tests |
| Pass Rate % | 98.84% |
| Deviation chart | 405 closed + 55 open = 460 cases |
| Affected batches | 297 of the 1,500 manufactured batches across all dates (19.80%) |

If only 55 cases appear in the chart, check the scope of the Open filter. If the test rate changes when selecting Fail, check the matrix interaction again. A batch can have several cases. Avoid comparing cases reported this month with batches manufactured this month unless they cover the same batches.

## 🧩 Extra practice · Did every test pass?

Add these measures in `FactQualityTest` and compare them in a temporary table with all result and test filters cleared.

```DAX
Tested Batches = DISTINCTCOUNT(FactQualityTest[BatchKey])
```

```DAX
All Pass Batches =
COUNTROWS(
    FILTER(
        VALUES(FactQualityTest[BatchKey]),
        CALCULATE(COUNTROWS(FactQualityTest), FactQualityTest[ResultStatus] <> "Pass") = 0
    )
)
```

```DAX
All Pass Batch % = DIVIDE([All Pass Batches], [Tested Batches])
```

The filter checks each batch for any non-passing result. **1,443 of 1,500 batches (96.20%)** passed every recorded test. Compare this with **98.84%** of individual tests. Retests are included, so this is not a first-attempt pass rate.

## 🔎 Investigate a plant

Select **Verna Oncology Facility** and confirm **1,322 tests**. Identify a test with an OOS result and a reason with an open case, if present. Explain why matching a plant is insufficient to link the two records. For a closer check, add a temporary `DimBatch[BatchNumber]` slicer and compare the two sections for one batch. Clear the plant and batch selections. Remove the temporary slicer and any practice table. Save with the Open filter on the case table only.

---

[Project guide](README.md) → [Equipment and downtime](Module-05_Equipment_and_Downtime.md)
