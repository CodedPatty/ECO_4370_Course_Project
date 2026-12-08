# ECO_4370_Course_Project
Fall 2026 course project

# What Drives Corporate Credit Spreads?

Jovanni Reyes — Computing for Economics, Fall 2026.

## Run in RStudio

1. Open the extracted folder as your working directory (Session > Set Working Directory > Choose Directory).
2. In the Console run `install.packages(c("glmnet", "randomForest", "rmarkdown", "knitr"))`.
3. Open `Replication.Rmd` and click Knit, or run `source("analysis.R")` to generate all CSVs and charts.
4. Compare the generated metrics and coefficients with the presentation and report; update those documents if needed.

All 21 original FRED CSVs are in `raw/`. The script builds the monthly dataset from scratch, fits the three models, evaluates a chronological holdout and writes the outputs. No Python is needed. R is unavailable in the authoring environment, so this implementation is not yet execution-verified. Do not represent the earlier Python metrics as R results. Random forest implementations and tuning conventions may differ. The report and presentation are intentionally not included until R results are verified. Revised FRED data and approximate publication lags limit real-time interpretation.
