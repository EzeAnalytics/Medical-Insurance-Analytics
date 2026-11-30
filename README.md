# Medical-Insurance-Analytics
End of Year 2 Semester 1 Exam based project. Actuarial predictive modeling, k-means risk segmentation, NLP corpus mining, and tree ensembles in R
# Medical Insurance Actuarial Modeling, Risk Segmentation & NLP Pipeline (DSC2104)

**Author:** Bulima Ezekiel (`M25B38/028` | Access No: `B32918`)  
**Program:** BSc. Data Science and Analytics — Uganda Christian University (Year 2, Semester 1)  
**Course Unit:** DSC2104 — Big Data Analytics (R) & Technologies  

## Project Overview
An end-to-end data science workflow built in **R** (`tidyverse`, `tidymodels`/`recipes`, `glmnet`, `cluster`/`factoextra`, `tm`/`SnowballC`, `randomForest`, `xgboost`) analyzing 2,772 medical insurance records across five analytical milestones:

1. **Milestone 1 — Data Hygiene & EDA:** Resolved hidden `"?"` placeholders via listwise deletion (11 rows) and deduplicated 1,424 repeated rows to produce **1,337 verified unique policyholders** (`Bulima_Data.rds`). Identified right-skewed claim distributions (Mean = `$13,279.12`, Median = `$9,386.16`) and a $3.8\times$ cost surge among smokers ($r = 0.7872$).
2. **Milestone 2 — Regression & Classification:** Built leakage-free `recipes` pipelines comparing Simple OLS ($R^2 = 0.6197$), Multiple OLS ($R^2 = 0.7508$), Linear Ridge, and Degree-2 Polynomial Ridge Regression ($\alpha = 0, \lambda = 0.1$, test $R^2 > 0.84$, `Bulima_RegressionModel.rds`), alongside a balanced median-cutoff Logistic Regression risk classifier (`Bulima_ClassificationModel.rds`).
3. **Milestone 3 — Unsupervised Risk Segmentation:** Standardized ex-ante underwriting features and applied $k$-means clustering ($k = 4$, `Bulima_ClusteringModel.rds`), isolating an ultra-high-risk obese-smoker cohort averaging over `$32,000` in annual claims.
4. **Milestone 4 — NLP Corpus Engineering & Feature Mining:** Generated 1,337 lexically varied synthetic clinical intake notes (`Bulima_Data_WithNotes.rds`), performed Porter stemming and comparative word-cloud analysis, and demonstrated mathematically why text-mined features derived from structured fields add collinear rather than novel predictive lift (`Bulima_Data_Final.rds`).
5. **Milestone 5 — Ensemble Modeling:** Benchmarked 500-tree Bagging and shallow Gradient Boosting (`XGBoost`, `Bulima_EnsembleModel.rds`) against Degree-2 Polynomial Ridge, confirming that Gradient Boosting achieves the lowest out-of-sample RMSE and highest $R^2$.

## Repository Contents
- `B32918_Big Data Analytics (R) & Technologies.Rmd` — Full reproducible R Markdown source code
- `B32918_Big Data Analytics (R) & Technologies.html` — Knitted HTML report with embedded visualizations
- `B32918_Big Data Analytics (R) & Technologies_Project_Report.docx` — Formal IEEE-referenced Word report
- `medical_insurance_dataset.csv` — Raw cohort dataset
- `Bulima_*.rds` — Serialized intermediate datasets and trained model bundles
