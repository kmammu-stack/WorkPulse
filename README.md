# WorkPulse: Who Earns Well and Who Is Stuck in Low-Wage Work in India?

An end-to-end data analytics mini-project: cleaning a messy employment dataset with **pandas**, testing group differences statistically, and presenting the results in interactive dashboards built in both **Tableau** and **Power BI**.

## Project Links

| What | Link |
|---|---|
| Google Colab notebook (analysis) | [Open in Colab](https://colab.research.google.com/drive/16Q93I1mpjyMDM7Eziu5A_Gc35-eOJV0e?usp=sharing) |
| Tableau dashboard | [YOUR_TABLEAU_PUBLIC_LINK] |
| Power BI dashboard | [YOUR_POWER_BI_LINK_OR_PBIX_FILE_IN_THIS_REPO] |
| Dataset (Kaggle) | https://www.kaggle.com/datasets/soniaaaaaaaa/employment-of-india-cleaned-and-messy-data |

## Dashboard Previews

![Tableau dashboard](screenshots/tableau_dashboard.png)
![Power BI dashboard](screenshots/powerbi_dashboard.png)

## Problem Statement

Job quality in India varies widely. This project analyses an employment dataset to find which groups (by education, industry, age, experience and location) earn more or less, where unemployment is concentrated, and which differences are real rather than chance.

## Objectives

1. Clean and prepare a messy real-world-style dataset using pandas.
2. Compare salary across education, industry, age group, experience and location.
3. Compare employed and unemployed groups and identify low-wage groups.
4. Test whether the differences between groups are statistically meaningful.
5. Build interactive dashboards in Tableau and Power BI.

## Dataset

- **Name:** Employment of India (Cleaned and Messy Data), Kaggle, by soniaaaaaaaa
- **Size:** 2,000 records, 9 columns
- **Columns:** employment status, age group, education, industry, location, perceived AI risk, years of experience, monthly salary (INR), date recorded

## Workflow

1. **Download** the data with `kagglehub` and inspect it.
2. **Preprocess** with pandas (see the table below).
3. **Analyse** with group summaries, cross-tabulations, correlation and permutation tests.
4. **Visualise** with 8 charts in matplotlib.
5. **Build dashboards** in Tableau and Power BI from the cleaned CSV.
6. **Report** the findings, including limitations.

## Data Cleaning Highlights

| Problem found | Fix |
|---|---|
| Spelling variants (Master/Masters, Ph.D/PhD, Tech/Technology, moderate/Medium, 18 to 24/18-24) | Mapped to one standard label |
| Missing values (about 51% of experience, about 19% of salary) | Categories set to `Unknown`; experience and salary left missing, not invented |
| Salary stored as text | Converted to numbers |
| Dates in month/day/year format | Converted to dates |
| Location mixed cities and area types | Split into `city` and `area_type` |
| Unemployed people with a salary | Created `salary_employed` (employed only) for all salary analysis |
| New features | `salary_band` (Low / Medium / High), `experience_band`, `salary_outlier` |

## Analysis Techniques

- Group summaries (count, mean, median, standard deviation) with 95% ranges
- Cross-tabulation percentages (employment status and salary band by group)
- Pearson and Spearman correlation (experience vs salary)
- Permutation tests with a Bonferroni-corrected cut-off (p < 0.0024 across 21 tests)

## Dashboards

Both dashboards use `employment_india_clean.csv`.

**Tableau** (calculated fields) and **Power BI** (DAX measures) both include:
- KPI cards: Records, Average Salary, Unemployment Rate, Low Wage Share
- Average salary by industry and by education
- Employment status by education (100% stacked)
- Salary band (Low / Medium / High) by industry (100% stacked)
- Industry x education heatmap
- Interactive filters / slicers: age group, education, industry, city, area type, employment status
- A data note explaining the dataset's limitations

## Key Findings

- Employed people with a known salary: 706 of 2,000. Average salary about Rs 76,400.
- Experience and salary are essentially unrelated (correlation about 0.01).
- Of 21 statistical tests, one crossed the strict cut-off: **low-wage share differs by industry** (Finance has far fewer low-wage workers than Fintech, a gap of about 27 percentage points).
- Salary gaps between groups were not statistically reliable and could be due to chance.

## Limitations

- The dataset appears to be synthetically generated: salaries are spread evenly, unrelated to experience, dates run into the future, and some unemployed people have salaries. Results therefore demonstrate the method more than real labour-market facts.
- It has no gender or formal/informal job columns.
- Finance and Fintech were kept as separate industries; merging them would change the industry result.
- Future work: repeat the analysis on real survey data such as PLFS (MoSPI).

## Skills Demonstrated

- **Python / pandas:** data loading, cleaning, grouping, reshaping, feature engineering
- **Data quality:** handling missing values, duplicates, inconsistent labels, impossible values
- **Statistics:** descriptive statistics, correlation, permutation testing, multiple-comparison correction
- **Data visualization:** matplotlib charts (bar, histogram, scatter, stacked bar, heatmap)
- **Tableau:** worksheets, calculated fields, filters, dashboard design
- **Power BI:** data modelling, DAX measures, slicers, dashboard design
- **Communication:** documenting methods, stating limitations honestly, presenting insights
- **Tools:** Google Colab, Kaggle, Git/GitHub

## How to Run

1. Open the Colab notebook (link above) and choose **Runtime > Run all**.
2. Download the cleaned CSV and analysis tables the notebook creates.
3. Open the CSV in Tableau or Power BI to rebuild the dashboards.

## Repository Structure

- `notebooks/` : Colab notebook(s)
- `data/` : cleaned CSV
- `dashboards/` : Tableau workbook (.twbx) and Power BI file (.pbix)
- `screenshots/` : dashboard images
- `README.md`

## Acknowledgements

Dataset: Kaggle (soniaaaaaaaa). Tools: pandas, matplotlib, Google Colab, Tableau, Microsoft Power BI.
