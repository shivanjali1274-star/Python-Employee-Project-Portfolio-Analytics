# Employee & Project Portfolio Analytics (Python | Pandas & NumPy)

An end-to-end Python data manipulation, imputation, and business-rule automation pipeline built using **Pandas** and **NumPy** to evaluate project budgets, completion rates, compensation bonuses, and employee seniority progression across a multi-city portfolio.

## Repository Contents
* `PythonCapstoneProject_Shivanjali_Final.ipynb` — Complete Jupyter Notebook containing all 10 analytical tasks, inline documentation, and executed outputs.
* `Employee_DF.csv` — Master employee directory (`ID`, `Name`, `Gender`, `City`, `Age`) across 5 global locations.
* `Project_DF.csv` — Portfolio dataset covering **14 projects** (`ID`, `Project`, `Cost`, `Status`).
* `Senior_DF.csv` — Baseline leadership designation tiers (`ID`, `Designation Level`).

## Technical Workflow & SQL/Python Concepts
* **Automated CSV Persistence & Ingestion:** Programmatically generated and reloaded normalized relational tables (`pd.read_csv()`).
* **Iterative Running-Average Imputation:** Implemented a stateful `for`-loop imputation algorithm to resolve **14.3% missing budget values** (`2 of 14` records: `Project 5` imputed at **$3.25M** and `Project 9` at **$2.06M**) without distorting longitudinal cost trends.
* **Relational Data Integration:** Executed multi-table inner merges (`pd.merge()`) linking employee demographics, seniority tiers, and project financials into a unified analytical dataset.
* **Vectorized Conditional Logic & Business Rules:**
  * Calculated **5% performance bonuses** (`np.where()`) on completed projects.
  * Applied automated designation level adjustments for failed projects (`Status == 'Failed'`) and senior tenure (`Age > 29`).
  * Standardized salutation prefixes (`Mr.` / `Mrs.`) and parsed full names into structured `First Name` and `Last Name` fields.
* **Group-By Aggregations & String Filtering:** Computed employee-level capital allocation (`groupby().sum()`) and isolated city-level cohorts via string pattern matching (`str.contains()`).

## Key Quantitative Outcomes
* **Total Portfolio Value:** **$26.24M** (`$26,244,214`) across **14 projects** and **5 project leads**.
* **Project Completion & Bonus Payout:** **7 finished projects** (**50.0% completion rate**) generated **$622.6K** (`$622,625`) in total performance bonuses.
* **Top Budget Ownership:** Led by `A004` (**$9.50M**, **36.2%** of total portfolio spend) and `A003` (**$5.15M**, **19.6%**), with employee totals ranging from **$2.68M** (`A002`) to **$9.50M** (`A004`).
* **Geographic Concentration:** **35.7% of project records** (`5 of 14`) were concentrated in `London` and `Newyork`.
