# HR Data Quality & Migration Validation

**Business impact:** SQL validation checks and a Power BI dashboard that test whether HR data is accurate and complete enough to migrate to a new system.

![Dashboard Preview](Dashboard.png)

## Business Problem
Before an HR data migration goes live, the data must be checked for duplicates, missing values, invalid entries, and mismatches between the source and target systems. Errors that reach production can cause payroll and reporting problems.

## Approach
1. Loaded the source and target HR data into SQLite
2. Wrote SQL checks for each data quality rule
3. Reconciled record counts between source and target
4. Summarized the results in a Power BI dashboard

## Validation Checks and Results

| Check | Rule | Result |
|---|---|---|
| Duplicate employee IDs | Each Employee ID must be unique | 1 issue found (E1003) |
| Missing employee data | Name must not be blank | 1 issue found (E1017) |
| Salary validation | Salary must be present and above zero | Passed |
| Employment status | Status must be a valid value | Passed |
| Future hire dates | Hire date must not be after today | Passed |
| Record reconciliation | Source and target counts must match | Passed |

## Example Query
```sql
-- Duplicate Employee ID detection
SELECT employee_id, COUNT(*) AS occurrences
FROM employees
GROUP BY employee_id
HAVING COUNT(*) > 1;
```

## Findings and Recommendations
- Remove or merge the duplicate record for E1003 before go-live.
- Obtain the missing name for E1017 from the source system and correct it.
- Re-run the full validation suite after fixes and confirm zero exceptions before deployment.
- Overall, the dataset is close to migration-ready once the two issues are resolved.

## Tools
SQL (SQLite) · Power BI · Excel

## Files
- `SQL_Validation_Queries.sql`: all validation queries (rename the .txt to .sql)
- `HR Data.txt`: sample HR data
- `HR Data Quality & Migration Validation Dashboard.pbix`: Power BI dashboard
- `Dashboard.png`: dashboard preview

## Skills Demonstrated
Data quality assessment · Data validation · Data reconciliation · SQL · Power BI reporting · HR analytics
**Dashboard Preview**

<img width="1116" height="603" alt="Dashboard" src="https://github.com/user-attachments/assets/64db242d-f020-4bb7-9347-a8dd9d5f21c7" />

**Business Impact**

This project demonstrates how structured validation and reconciliation processes can identify data quality risks before deployment, helping improve reporting accuracy and migration reliability.
