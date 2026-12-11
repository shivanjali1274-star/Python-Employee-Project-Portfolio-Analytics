# Employee & Project Portfolio Analytics (Python | Pandas & NumPy)

An end-to-end Python data manipulation, imputation, and business-rule automation pipeline built using **Pandas** and **NumPy** to evaluate project budgets, completion rates, compensation bonuses, and employee seniority progression across a multi-city portfolio.

## Business Questions & Context
Completed as a **Python Data Analytics Capstone Project**, this analysis addresses four core operational questions:
1. **Budget Imputation:** How can missing project cost records be estimated sequentially without distorting longitudinal portfolio spend?
2. **Performance Compensation:** Which project leads qualify for the 5% completion bonus, and what is the total payout liability?
3. **Seniority Governance:** How do project failures and employee age thresholds impact leadership designation levels?
4. **Portfolio Allocation:** Which leads and regional offices account for the highest capital concentration?

## Output Previews

### Merged Employee-Project Dataset & Bonus Calculations
![Merged Employee-Project Output](portfolio_output_preview.png)

### Total Project Budget Allocation by Employee
![Total Cost by Employee](portfolio_output_preview(1).png)

## Repository Contents
- `PythonCapstoneProject_Shivanjali_Final.ipynb` — Complete Jupyter Notebook containing all 10 analytical tasks, inline documentation, and executed outputs.
- `Employee_DF.csv` — Master employee directory (`ID`, `Name`, `Gender`, `City`, `Age`) across 5 locations (`Paris`, `London`, `Berlin`, `Newyork`, `Madrid`).
- `Project_DF.csv` — Portfolio dataset covering **14 projects** (`ID`, `Project`, `Cost`, `Status`).
- `Senior_DF.csv` — Baseline leadership designation tiers (`ID`, `Designation Level`).
- `portfolio_output_preview.png` & `portfolio_output_preview(1).png` — Rendered output previews of the final analytical tables.

## Technical Workflow & Concepts
- **Automated CSV Persistence & Ingestion:** Programmatically generated and reloaded normalized relational tables (`pd.read_csv()`).
- **Iterative Running-Average Imputation:** Implemented a stateful `for`-loop imputation algorithm to resolve **14.3% missing budget values** (`2` of `14` records: `Project 5` imputed at **$3.25M** and `Project 9` imputed at **$2.06M**) without distorting sequential cost trends.
- **Relational Data Integration:** Executed multi-table inner merges (`pd.merge()`) linking employee demographics, seniority tiers, and project financials into a unified analytical dataset.
- **Vectorized Conditional Logic & Business Rules:**
  - Calculated **5% performance bonuses** (`np.where()`) strictly on completed projects (`Status == 'Finished'`).
  - Applied automated designation level adjustments for failed projects (`Status == 'Failed'`) and senior tenure (`Age > 29`).
  - Standardized salutation prefixes (`Mr.` / `Mrs.`) and parsed full names into structured `First Name` and `Last Name` fields.
- **Group-By Aggregations & String Filtering:** Computed employee-level capital allocation (`groupby().sum()`) and isolated city-level cohorts via string pattern matching (`str.contains()`).

## Key Quantitative Outcomes
- **Total Portfolio Value:** **$26.24M** (`$26,244,214`) across **14 projects** and **5 project leads**.
- **Project Completion & Bonus Payout:** **7 finished projects** (**50.0% completion rate**) generated **$622.6K** (`$622,625`) in total performance bonuses.
- **Top Budget Ownership:** Led by `A004` (**$9.50M**, **36.2%** of total portfolio spend) and `A003` (**$5.15M**, **19.6%**), with employee totals ranging from **$2.68M** (`A002`) to **$9.50M** (`A004`).
- **Geographic Concentration:** **35.7% of project records** (`5` of `14`) were concentrated in `London` and `Newyork`.

## Assumptions & Limitations
- **Synthetic Capstone Dataset:** Figures represent a structured 14-record practice dataset designed to test relational merging, missing-value imputation, and rule-based transformations rather than live corporate financials.
- **Sequential Imputation Assumption:** Missing project costs (`Project 5` and `Project 9`) assume chronological ordering in the source table so the running mean of prior records provides an unbiased estimate.
- **Bonus Eligibility Scope:** Performance bonuses (`5%` of project cost) apply exclusively to projects marked `Finished`; `Ongoing` and `Failed` projects receive `$0`.

## How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/shivanjali1274-star/Python-Employee-Project-Portfolio-Analytics.git](https://github.com/shivanjali1274-star/Python-Employee-Project-Portfolio-Analytics.git)
   cd Python-Employee-Project-Portfolio-Analytics
