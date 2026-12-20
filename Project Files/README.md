# Project guide

*Nirvaan Pharma Ltd · Integrated Pharmaceutical Manufacturing Analytics · Power BI · Version 2.0*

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
| 1. [Build the data model](Module-01_Data_Modeling_v2.0.md) | A model that filters six fact tables |
| 2. [Production performance](Module-02_Production_Analytics_v2.0.md) | A Production page comparing plan and output |
| 3. [Inventory and expiry](Module-03_Inventory_and_Expiry_v2.0.md) | An Inventory page for a selected snapshot |
| 4. [Quality tests and deviations](Module-04_Quality_and_Deviations_v2.0.md) | A Quality page separating test outcomes and deviations |
| 5. [Equipment and downtime](Module-05_Equipment_and_Downtime_v2.0.md) | A Downtime page ranking losses |
| 6. [Connect and test the report](Module-06_Project_Consolidation_v2.0.md) | A connected four-page report and a plant access test |
| 7. [Self-assessment](MCQs_and_Assessment_v2.0.md) | 20 questions with expandable explanations |

## 🧭 Working conventions

- **Measures** respond to your selections. Right-click the named table, choose **New measure**, paste one formula and press Enter. Repeat for each formula separated by a blank line.
- **Calculated columns** assign a value to each row. Use **New column** only where indicated. If a formula uses `RELATED`, first check that the relationship exists.
- **Checkpoints** use the supplied workbook. Clear slicers, visual selections and filters before comparing results, except for any selection specified in the check. Set card display units to **None** to see full numbers.
- **Business dates** have different meanings. A production record uses manufacture date, a test uses test date and inventory represents a single closing balance. Avoid applying a shared date selection across these pages.

## 💡 Keep the report easy to read

Place slicers at the top, summary cards beneath them and a trend or comparison above the detailed table. Use the same plant field on all pages. Format ratios as percentages with two decimals. Use temporary tables for checks and remove them when finished. Save after each module.

## ✅ Final deliverable

Save four report pages named **Production**, **Inventory**, **Quality** and **Downtime**. Be ready to explain one finding from each page, the filters behind it and one question the data leaves unanswered.

---

[Build the data model](Module-01_Data_Modeling_v2.0.md)
