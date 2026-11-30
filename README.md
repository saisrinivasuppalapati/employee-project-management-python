# Employee Project Management & Operations Analysis (Python)

## Project Overview
Automated data cleaning, relational merging, missing-value imputation, and business-rule reporting pipeline built in Python (`Pandas` and `NumPy`) across three CSV datasets (`employee.csv`, `seniority.csv`, and `project.csv`).

## Key Pipeline Steps
1. **Multi-CSV Ingestion & Export:** Created and loaded employee, seniority, and project tables (`14` project records across `5` employees).
2. **Running-Average Cost Imputation:** Replaced missing (`NaN`) project costs sequentially using the running average of prior valid entries.
3. **Data Cleaning & Relational Merging:** Split `Name` into `First Name` and `Last Name`, dropped redundant columns, and inner-merged all three tables on `ID`.
4. **Business Rule Automation:**
   - Calculated a **5% Bonus** on project `Cost` for all `Finished` projects.
   - Demoted `Designation Level` by `+1` for `Failed` projects and filtered out records exceeding level `4`.
   - Standardized name prefixes (`Mr.` / `Mrs.`) based on gender and promoted employees aged `> 29` by `1` level (capped at level `1`).
5. **Aggregation & Filtering:** Computed grouped `TotalProjCost` per employee and filtered employee records by city substring match.

## Tools Used
Python 3, Pandas, NumPy, Jupyter Notebook
