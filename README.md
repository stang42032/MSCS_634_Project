# MSCS 634 — Final Project: Advanced Data Mining for Data-Driven Insights and Predictive Modeling

## Dataset

**Diamonds dataset** — 53,940 records, 10 attributes (`carat`, `cut`, `color`, `clarity`, `depth`, `table`, `price`, `x`, `y`, `z`), sourced from the seaborn-data repository (originally distributed with ggplot2). Chosen because it exceeds the project's size/attribute requirements and supports every stage of the pipeline: a continuous `price` target for regression, an ordinal `cut` label for classification, physical measurements for clustering, and categorical grades for association rule mining.

## Project Steps

1. **Data Cleaning & EDA** — removed 146 duplicate rows and 22 physically impossible/extreme measurement rows (53,940 → 53,772 rows). EDA revealed price is right-skewed, `carat`/`x`/`y`/`z` are highly collinear, and — most notably — a **Simpson's paradox**: median price appears to *decrease* as cut/color/clarity improve, because carat (a confounder) is lower for higher grades.
2. **Feature Engineering** — added `volume` (x·y·z, consolidating collinear dimensions), `carat_sq` (captures the non-linear price/carat curve), `log_price` (regression target transform), and ordinal encodings of the three quality grades.
3. **Regression Modeling** — Linear, Ridge, Lasso, and Random Forest predicting price. Random Forest performed best (R² = 0.982, RMSE = $535) versus ~0.93 R² / ~$1,000 RMSE for the linear models.
4. **Classification** — Decision Tree and k-NN predicting `cut` (5 classes), with GridSearchCV hyperparameter tuning on the Decision Tree (`max_depth=12, min_samples_leaf=20, criterion='gini'`), lifting accuracy from 65% to 74.3% and macro-F1 from 0.65 to 0.73.
5. **Clustering** — K-Means (k=4, chosen via elbow + silhouette) on carat/price/depth/table/volume, with no grade labels used, discovered four segments lined up along a single carat/price continuum (from $1,312 small stones to $12,682 large stones).
6. **Association Rule Mining** — Apriori over cut/color/clarity/binned-carat/binned-price found 722 rules (lift > 1.2); rules combining size *and* grade consistently outperformed size alone in lift.

## Major Findings

A single theme runs through every technique: **carat/size is the dominant driver of price**, and **quality grades matter as a real but secondary, size-conditional effect** — visible in the regression feature importances, the classification confusion patterns (only adjacent grades confused), the fully unsupervised clustering structure, and the association-rule lift values. See the full written report for the complete discussion, ethical considerations, and practical recommendations.

## Repository Contents

- `MSCS_634_Project.ipynb` — consolidated notebook with all code (cleaning, EDA, feature engineering, regression, classification, clustering, association rule mining) and supporting visualizations, executed end-to-end
- `diamonds.csv` — raw dataset
- `MSCS_634_Final_Report.docx` — comprehensive written report (title page, introduction, methodology, results, insights, ethical considerations, recommendations, references)
- `MSCS_634_Presentation.pptx` — slide deck with speaker notes for the 5–7 minute video presentation
- `README.md` — this file

## Individual Deliverable Repositories

- Deliverable 1 (Data Cleaning & EDA): `MSCS_634_ProjectDeliverable_1`
- Deliverable 2 (Regression): `MSCS_634_ProjectDeliverable_2`
- Deliverable 3 (Classification, Clustering, Pattern Mining): `MSCS_634_ProjectDeliverable_3`
