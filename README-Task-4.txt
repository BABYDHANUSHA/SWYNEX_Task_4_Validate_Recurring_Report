# SWYNEX Task 4 – Validate Recurring Report

## Project
Operations reporting (simulated) – validation of the supplied practice dataset and creation of recurring summaries.

## Files included
- `validated-practice-data.csv` – supplied 160-row dataset with dates standardized to YYYY-MM-DD.
- `monthly-recurring-report.csv` – monthly totals for target, actual and cost, plus variance and achievement percentage.
- `team-summary-report.csv` – the same measures grouped by team.
- `completed-validation-results.csv` – completed T01–T03 validation template.
- `data-quality-evidence.csv` – checks and observed results.
- `data-dictionary.csv` – original supplied field guide.
- `practice-data.csv` – original supplied source data, kept unchanged.
- `validation-template.csv` – original supplied blank template.

## Validation results
The supplied dataset contains 160 rows and 6 columns. Checks found no missing required values, exact duplicate rows, duplicate record IDs, invalid dates, invalid ID formats, non-numeric values, or negative numeric values.

## Assumptions and decisions
1. The recurring report is grouped by calendar month because the task asks for a recurring report and the source contains dates; no reporting frequency was explicitly specified.
2. `target`, `actual`, and `cost` are summed within each month and team.
3. Variance is calculated as `actual_total - target_total`.
4. Achievement percentage is `actual_total / target_total * 100`.
5. The non-negative rule for target, actual and cost is an assumption for validation; the supplied brief and dictionary do not define numeric limits.
6. Date values are standardized to ISO `YYYY-MM-DD`. Record IDs are preserved as text.

## Limitations
- The data dictionary does not specify units or currency for `target`, `actual`, or `cost`; therefore, the report does not label cost as a monetary amount.
- No approved team list, target tolerance, or business-specific threshold was supplied.
- T02 and T03 are controlled test scenarios used to demonstrate detection. They do not represent errors found in the original dataset.
- The source data is identified as fictional practice data.

## How to reproduce
Open the CSV files in Excel or Google Sheets. Use `monthly-recurring-report.csv` for the recurring monthly view and `completed-validation-results.csv` for validation evidence.
