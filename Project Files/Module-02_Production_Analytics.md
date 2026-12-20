# Module 02 · Production performance

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.1*

## 🎯 Compare production with the Annual Operating Plan

Use the **Production** page from Module 1. AOP means Annual Operating Plan. Compare output with the monthly target at plant or product level. The planned quantity on each production record describes execution planning and can differ from AOP.

## 1. Measure production and quality

Create each expression separately using **New measure** in `FactProduction`. Keep these measures together for the field parameter in Module 6.

```DAX
Produced Units = SUM(FactProduction[ProducedQtyUnits])

Good Units = SUM(FactProduction[GoodQtyUnits])

Rejected Units = SUM(FactProduction[RejectedQtyUnits])

Yield % = DIVIDE([Good Units], [Produced Units])

Rejection % = DIVIDE([Rejected Units], [Produced Units])

Total Batches = DISTINCTCOUNT(FactProduction[BatchKey])
```

Divide totals to give each unit equal weight. A batch can appear on several lines or dates. Its distinct count across months can be smaller than the sum of monthly counts.

**Check before applying dates** · 2,506 production rows represent **1,500 batches**. Good units (17,379,981) plus rejected units (545,102) equal **17,925,083** produced. Yield is **96.96%** and rejection is **3.04%**.

## 2. Compare like periods

Create these measures in `FactProductionPlan`.

```DAX
AOP Units = SUM(FactProductionPlan[PlannedProductionUnits])

AOP Variance = [Produced Units] - [AOP Units]

AOP Achievement % = DIVIDE([Produced Units], [AOP Units])
```

Add `DimDate[FiscalYear]` to **Filters on this page**. Select **FY2023-24, FY2024-25 and FY2025-26**. Keep that filter in place. The plan ends in March 2026. The extra 3,401 units on 1 April 2026 belong outside this comparison. Use fields from the shared dimensions for all comparisons. A daily view would place the monthly plan on the first day.

<!-- INFOGRAPHIC PLACEHOLDER 02.01 | Infographics/Module02_01.png -->

**📊 Infographic 02.01 — Annual Operating Plan versus actual output**

![Annual Operating Plan versus actual output](Infographics/Module02_01.png)

*Compare the three annual variances. Which financial year accounts for the largest shortfall?*

<!-- END INFOGRAPHIC 02.01 -->

## 3. Compare years and release dates

In `FactProduction`, add the following measures. The fiscal calculation uses the selected year's first day through the last visible date. Evaluate it for one financial year at a time.

```DAX
Previous Year Production =
CALCULATE([Produced Units], SAMEPERIODLASTYEAR(DimDate[Date]))

Production YoY % =
VAR Prior = [Previous Year Production]
RETURN DIVIDE([Produced Units] - Prior, Prior)

Production FYTD =
VAR LastDay = MAX(DimDate[Date])
VAR FirstDay = DATE(YEAR(LastDay) - IF(MONTH(LastDay) < 4, 1, 0), 4, 1)
RETURN
    IF(
        HASONEVALUE(DimDate[FiscalYear]),
        CALCULATE([Produced Units], FILTER(ALL(DimDate), DimDate[Date] >= FirstDay && DimDate[Date] <= LastDay))
    )

Released Batches =
CALCULATE(
    [Total Batches],
    USERELATIONSHIP(DimDate[DateKey], FactProduction[ReleaseDateKey]),
    FactProduction[ReleaseDateKey] > 0
)
```

A release key of −1 indicates no valid release date. The release measure follows release dates while Produced Units follows manufacture dates. The same period can cover different batches.

<!-- INFOGRAPHIC PLACEHOLDER 02.02 | Infographics/Module02_02.png -->

**📊 Infographic 02.02 — Monthly growth and fiscal year-to-date output**

![Monthly growth and fiscal year-to-date output](Infographics/Module02_02.png)

*Compare March with the full financial year. Why can March improve while annual output falls?*

<!-- END INFOGRAPHIC 02.02 -->

## 4. Build the page

| Visual | Setup |
|---|---|
| Slicers | Keep DimPlant[PlantName]. Add DimDate[FiscalYear] and DimTherapeuticArea[TherapeuticAreaName]. |
| Cards | Produced Units, AOP Achievement %, Yield %, Rejection % |
| Line chart | X-axis DimDate[FiscalYearMonth] ascending. Y-axis AOP Units and Produced Units. |
| Matrix | Rows DimProduct[ProductName]. Values AOP Units, Produced Units, AOP Variance, Yield % and Released Batches. Sort variance ascending and apply red font to negatives. |

## ✅ Validate and interpret

Create a temporary table by `DimDate[FiscalYearMonth]` with the time measures. Use the corresponding month row for the last check.

| Selection | Expected result |
|---|---|
| All three plan years | 17,921,682 produced against 18,080,277 planned. Variance −158,595. Achievement 99.12%. |
| FY2025-26 | 5,510,080 produced versus 6,366,879 a year earlier. Growth −13.46%. |
| March 2026 (FY2025-26 M12) | 675,800 produced, 703,037 planned, FYTD 5,510,080, YoY +17.49%, 54 batches released. |

A strong March can coexist with a decline for the full year. Select **Oncology**, identify the largest product shortfall and compare its yield with the portfolio yield. Clear the slicers, remove the temporary table and save. Keep the three-year page filter.

---

[Project guide](README_v2.1.md) → [Inventory and expiry](Module-03_Inventory_and_Expiry_v2.1.md)
