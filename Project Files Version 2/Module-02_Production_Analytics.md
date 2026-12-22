# Module 02 · Production performance

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.2*

## 🎯 Compare production with the Annual Operating Plan

Use the **Production** page from Module 1. AOP means Annual Operating Plan. Compare output with the monthly target at plant or product level. The planned quantity on each production record describes execution planning and can differ from AOP.

**Start here.** Clear the plant slicer. Leave dates unrestricted until the first check. Use a temporary **Table** visual to check each set of measures before designing the charts.

## ⏱️ Session 3 · 60 minutes

- 15 min · Production, yield and batch counts
- 15 min · AOP and variance
- 15 min · YoY, FYTD and release dates
- 15 min · Build the trend and product matrix

**Class activity** · Build the plan comparison together. Have pairs flag one negative variance and explain its size. Save further formatting for group work.

[Return to the delivery plan](README.md#delivery-plan)

## 1. Measure production and quality

**Reuse Total Batches and Released Batches from Module 01.** Their definitions below are for reference if already created. Create each remaining expression separately using **New measure** in `FactProduction`. Keep these measures together for the field parameter in Module 6.

```DAX
Produced Units = SUM(FactProduction[ProducedQtyUnits])
```

```DAX
Good Units = SUM(FactProduction[GoodQtyUnits])
```

```DAX
Rejected Units = SUM(FactProduction[RejectedQtyUnits])
```

```DAX
Yield % = DIVIDE([Good Units], [Produced Units])
```

```DAX
Rejection % = DIVIDE([Rejected Units], [Produced Units])
```

```DAX
Total Batches = DISTINCTCOUNT(FactProduction[BatchKey])
```

Divide totals to give each unit equal weight. A batch can appear on several lines or dates. Its distinct count across months can be smaller than the sum of monthly counts.

Add all six measures to the temporary table without any row labels. Format Yield % and Rejection % as percentages with two decimals. They should add up to 100%.

**Check before applying dates** · 2,506 production rows represent **1,500 batches**. Good units (17,379,981) plus rejected units (545,102) equal **17,925,083** produced. Yield is **96.96%** and rejection is **3.04%**.

## 2. Compare like periods

Create these measures in `FactProductionPlan`.

```DAX
AOP Units = SUM(FactProductionPlan[PlannedProductionUnits])
```

```DAX
AOP Variance = [Produced Units] - [AOP Units]
```

```DAX
AOP Achievement % = DIVIDE([Produced Units], [AOP Units])
```

1. Drag the standalone `DimDate[FiscalYear]` field into **Filters on this page**. Use **Basic filtering** and select FY2023-24, FY2024-25 and FY2025-26. Keep this filter on Production only.
2. In the temporary table, keep Produced Units and add FiscalYear, AOP Units, AOP Variance and AOP Achievement %. Sort FiscalYear ascending. A negative variance means production fell short.
3. Check that output changes to **17,921,682**. The plan ends in March 2026, excluding 3,401 units produced on 1 April 2026.

The plan uses the first day of each month. Compare by month, plant or product. A daily view would assign the whole plan to one day.

<img width="100%" alt="Annual Operating Plan versus actual output" src="https://github.com/user-attachments/assets/41657072-7576-4800-9181-d1ace939e8c7" />

**📊 Infographic 02.01 — Annual Operating Plan versus actual output**

*Compare the three annual variances. Which financial year accounts for the largest shortfall?*

## 3. Compare years and release dates

In `FactProduction`, add only missing measures. The fiscal calculation uses the selected year's first day through the last visible date. Evaluate it for one financial year at a time.

```DAX
Previous Year Production =
CALCULATE([Produced Units], SAMEPERIODLASTYEAR(DimDate[Date]))
```

```DAX
Production YoY % =
VAR Prior = [Previous Year Production]
RETURN DIVIDE([Produced Units] - Prior, Prior)
```

```DAX
Production FYTD =
VAR LastDay = MAX(DimDate[Date])
VAR FirstDay = DATE(YEAR(LastDay) - IF(MONTH(LastDay) < 4, 1, 0), 4, 1)
RETURN
    IF(
        HASONEVALUE(DimDate[FiscalYear]),
        CALCULATE([Produced Units], FILTER(ALL(DimDate), DimDate[Date] >= FirstDay && DimDate[Date] <= LastDay))
    )
```

```DAX
Released Batches =
CALCULATE(
    [Total Batches],
    USERELATIONSHIP(DimDate[DateKey], FactProduction[ReleaseDateKey]),
    FactProduction[ReleaseDateKey] > 0
)
```

A release key of −1 indicates no valid release date. The release measure follows release dates while Produced Units follows manufacture dates. The same period can cover different batches.

<img width="100%" alt="Monthly growth and fiscal year-to-date output" src="https://github.com/user-attachments/assets/52933d9e-e8ae-4bc8-a2d1-923edf133497" />

**📊 Infographic 02.02 — Monthly growth and fiscal year-to-date output**

*Compare March with the full financial year. Why can March improve while annual output falls?*

<a id="production-layout"></a>

### 🖼️ Suggested production layout

![Illustrative production dashboard with slicers, KPI cards and comparison visuals](assets/production.webp)

*Layout reference only. Use the validation figures below.* Use the top row for context and the central chart for the plan comparison. Follow the line chart and matrix assignments below.

## 4. Build the page

Keep the temporary table until the final checks. Click a blank area before adding each visual. Put slicers and cards above the chart and matrix.

| Visual | Setup |
|---|---|
| Slicers | Keep DimPlant[PlantName]. Add DimDate[FiscalYear] and DimTherapeuticArea[TherapeuticAreaName]. |
| Cards | Produced Units, AOP Achievement %, Yield %, Rejection % |
| Line chart | X-axis DimDate[FiscalYearMonth] ascending. Y-axis AOP Units and Produced Units. |
| Matrix | Rows DimProduct[ProductName]. Values AOP Units, Produced Units, AOP Variance, Yield % and Released Batches. Sort variance ascending and apply red font to negatives. |

## ✅ Validate and interpret

1. Read the total on your temporary table with all three plan years selected.
2. Add Previous Year Production, Production YoY %, Production FYTD and Released Batches. Select **FY2025-26** in the slicer. Check the annual row.
3. Replace FiscalYear in the table with `DimDate[FiscalYearMonth]`. Read the **M12** row for March. Leave the slicer on FY2025-26.

| Selection | Expected result |
|---|---|
| All three plan years | 17,921,682 produced against 18,080,277 planned. Variance −158,595. Achievement 99.12%. |
| FY2025-26 | 5,510,080 produced versus 6,366,879 a year earlier. Growth −13.46%. |
| March 2026 (FY2025-26 M12) | 675,800 produced, 703,037 planned, FYTD 5,510,080, YoY +17.49%, 54 batches released. |

**If FYTD is blank**, select one financial year. A total spanning several years is intentionally blank. If AOP repeats by product, check the DimProduct link to FactProductionPlan. If releases follow manufacture dates, check the inactive ReleaseDateKey link and the Released Batches formula.

**Format the variance.** Select the matrix and open the menu for AOP Variance under Values. Choose **Conditional formatting → Font color → Rules** and colour values below zero red.

A strong March can coexist with a decline for the full year. Select **Oncology**, identify the largest product shortfall and compare its yield with the portfolio yield. Clear the slicers, remove the temporary table and save. Keep the three-year page filter.

---

[Project guide](README.md) → [Inventory and expiry](Module-03_Inventory_and_Expiry.md)
