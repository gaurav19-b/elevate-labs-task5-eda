# Elevate Labs Internship — Task 5: Exploratory Data Analysis (Titanic Dataset)

## Objective
Perform Exploratory Data Analysis (EDA) on the Titanic dataset (`titanic.csv`) using Python to inspect dataset structure, missing values, distributions, outliers, bivariate survival relationships, and feature correlations, and document the findings.

## Tech Stack & Tools
- **Environment:** Python, Jupyter Notebook (VS Code)
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

## Repository Deliverables
- `Task5_Titanic_EDA.ipynb` — Jupyter Notebook containing code execution, visualizations, and Markdown observations across univariate, bivariate, and multivariate analysis.
- `Task5_EDA_Report.pdf` — PDF report summarizing the EDA findings and takeaways.
- `titanic.csv` — Dataset used for the exploratory analysis.
- `README.md` — Project overview, structure, and key findings.

## Key EDA Highlights
- **Data Overview & Missingness:** Inspected dataset shape, data types, summary statistics, category counts, and missing values (such as missing entries in `age`).
- **Distributions & Outliers (Univariate):** Examined `age` and `fare` distributions using histograms and boxplots across passenger classes and survival status, noting right-skewness and high-value outliers in `fare`.
- **Survival & Relationships (Bivariate):** Analyzed survival rates by `sex` and `pclass`, alongside `age` vs. `fare` relationships.
- **Multivariate Analysis:** Evaluated linear relationships among numeric features using a correlation heatmap (`sns.heatmap`) and pairwise distributions across features using a pairplot (`sns.pairplot`).

## Submission
Submitted as part of Task 5 for the Elevate Labs internship.
