# What Drives Corporate Credit Spreads? Evidence from U.S. Macroeconomic Data

**Author:** Jovanni Reyes\
**Course:** Computing for Economics

## Project overview

This project investigates whether publicly available U.S. macroeconomic and financial indicators can forecast one-month-ahead changes in the Moody's Baa--Aaa corporate bond yield spread. It compares ordinary least squares (OLS), LASSO regression, random forest regression, and a no-change benchmark using R.

## Project files

-   `analysis.R` --- Data preparation, model estimation, validation, evaluation, and visualization.
-   `Replication.Rmd` --- R Markdown document that sources the analysis script and presents tables and figures.
-   `Final_Report.pdf` --- Research methodology, findings, and economic interpretation.
-   `raw/` --- All 21 original FRED CSV files. Keep their original filenames.

## Data and methodology

The data come from the Federal Reserve Economic Data (FRED) database: https://fred.stlouisfed.org/. The script constructs monthly observations from January 2005 through November 2026 and restricts forecast origins to January 2006 through October 2026, subject to complete data availability. The target is the next month's Baa--Aaa spread minus the current month's spread.

The 20 candidate predictors include the current spread, interest rates, labor market indicators, inflation, economic activity, financial conditions, and credit supply. Selected predictors are lagged to approximate publication delays. Training ends in November 2019 and testing begins in January 2020. Five expanding-window validation folds with a one-month gap are used for model tuning. Forecast accuracy is evaluated using RMSE and MAE in basis points.

## Requirements and instructions

Install R and RStudio (recommended), with Pandoc available for HTML rendering. In the R console, install the required packages:

``` r
install.packages(c("glmnet", "randomForest", "rmarkdown", "knitr"))
```

Extract the project folder and set the R working directory to the folder containing `analysis.R`, `Replication.Rmd`, and `raw/`. To run the analysis and generate the HTML replication document, execute:

``` r
rmarkdown::render("Replication.Rmd")
```

Alternatively, open `Replication.Rmd` in RStudio and select **Knit to HTML**. To generate the analysis outputs without rendering the document, run:

``` r
source("analysis.R")
```

## Generated outputs

  ----------------------------------------------------------------------------------------------
  File                                Description
  ----------------------------------- ----------------------------------------------------------
  `Replication.html`                  Rendered replication document

  `monthly.csv`                       Processed monthly dataset

  `audit.csv`                         Data coverage and missing-value audit

  `summary.csv`                       Descriptive statistics

  `metrics.csv`                       Out-of-sample RMSE and MAE

  `predictions.csv`                   Actual and predicted spread changes in percentage points

  `coefficients.csv`                  Regression coefficients and random forest importance

  `correlations.csv`                  Correlation matrix

  `spread.png`                        Historical corporate credit spread

  `forecast.png`                      Actual and predicted spread changes

  `model_errors.png`                  Model RMSE comparison

  `predictor_correlations.png`        Predictor correlations with the target
  ----------------------------------------------------------------------------------------------

## Interpretation and limitations

Model performance should be evaluated against the no-change benchmark, not solely against OLS. Forecasting associations do not establish causality. Revised macroeconomic data, approximate publication lags, a limited monthly sample, and changes in economic regimes constrain real-time interpretation. Use the generated metrics and coefficient tables when interpreting the R model results.
