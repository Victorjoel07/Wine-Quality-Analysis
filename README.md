# Wine Quality Analysis

Statistical analysis of 6,497 Portuguese Vinho Verde wine samples using R, ggplot2 and Quarto. This group project was completed for STAT 2000 at Thompson Rivers University in December 2026.

## Objectives

- Investigate the relationship between alcohol content and white wine quality.
- Examine the relationship between volatile acidity and white wine quality.
- Compare the mean quality ratings of red and white wines.

## Dataset

The UCI Wine Quality dataset contains 4,898 white wine samples and 1,599 red wine samples. Each record includes 11 physicochemical measurements and a quality rating. Neither CSV contains missing values. The original CSV files are retained without modification.

## Methods

- Data inspection and exploratory data analysis using R.
- Descriptive statistics, histograms, boxplots, scatterplots and jitter plots.
- One-sided Pearson correlation tests and a two-sided Welch two-sample t-test.
- Simple linear regression for alcohol, volatile acidity, pH and residual sugar.
- 95% confidence intervals, R², Q-Q plots and Shapiro-Wilk normality tests.

## Key findings

| Analysis | Result |
|---|---|
| Alcohol and white wine quality | Moderate positive correlation (r = 0.4356) |
| Volatile acidity and white wine quality | Weak negative correlation (r = -0.1947) |
| Mean wine quality | White: 5.8779; red: 5.6360 |
| Welch two-sample t-test | Mean difference of 0.2419 points; p < 0.05 |
| Alcohol regression | Slope = 0.3135; R² = 0.1897 |
| Volatile acidity regression | Slope = -1.7109; R² = 0.0379 |

All three hypothesis tests were statistically significant at the 5% level. The difference in mean wine quality was small in practical terms. Quality ratings departed from normality, and the data are observational, so the findings describe associations rather than causal effects.

## Project files

| File | Description |
|---|---|
| [Wine_project.qmd](Wine_project.qmd) | Quarto source with R code and analysis |
| [Wine_project.pdf](Wine_project.pdf) | Rendered code, graphs and statistical outputs |
| [Wine_Quality_Analysis_Report.pdf](Wine_Quality_Analysis_Report.pdf) | Final group report |
| [wine_Quality_analysis_presentation.pptx](wine_Quality_analysis_presentation.pptx) | Class presentation |
| [winequality-red.csv](winequality-red.csv) and [winequality-white.csv](winequality-white.csv) | Original datasets |
| [winequality.names](winequality.names) | Original dataset documentation |

## Reproduce the analysis

1. Download or clone the repository.
2. Install R, RStudio and Quarto if needed. Install `ggplot2` in R with `install.packages("ggplot2")`; ensure the Quarto R dependencies (knitr and rmarkdown) are installed.
3. Keep both CSV files in the same directory as `Wine_project.qmd`.
4. Open the QMD file in RStudio and select **Render** to generate the PDF.

## Contributions

**Group members:** Amandeep Kaur, Malinalli Angulo and Joel Victor Ssemambo.

**My contribution (Joel Victor Ssemambo):** Developed the foundational R code for data inspection, exploratory analysis, statistical tests and regression models. Interpreted statistical outputs and provided analysis notes to support the group report and presentation. Collaborated with the other group members on the final project.

## Data source and attribution

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., and Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., and Reis, J. (2009). Modeling wine preferences by data mining from physicochemical properties. *Decision Support Systems, 47*(4), 547–553. https://doi.org/10.1016/j.dss.2009.05.016

The original dataset is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) as stated on the [UCI dataset page](https://archive.ics.uci.edu/dataset/186/wine%2Bquality). The CSV files and dataset documentation retain their original attribution.
