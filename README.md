# Customer Trend Analysis

An analysis of 3,900 customer shopping records. It covers data cleaning, PostgreSQL business queries, cohort analysis, churn-proxy and engagement models, customer segmentation, and a Power BI dashboard.

## Summary of results

The analysis answers its business questions with descriptive statistics and SQL. The predictive models were built and evaluated, but **none of them predicts the churn proxy or engagement better than a baseline**. The results are reported as measured.

| Area | Result |
|---|---|
| Revenue | $233,081 total. Male customers account for $157,890 (67.7%). |
| Subscriptions | Subscribers spend $59.49 on average, non-subscribers $59.87. Subscribing does not raise spend. |
| Discounts | Discounted purchases average $59.28, undiscounted $60.13. Discounts do not raise spend. |
| Loyalty cohorts | Subscription rate rises from 18% (New) to 24% (Returning) to 28% (Loyal). |
| Churn classification | Logistic regression, KNN, and random forest reach ROC-AUC ≈ 0.48–0.52, the same as chance. |
| Engagement regression | Linear regression and random forest reach R² ≈ 0, the same as predicting the mean. |
| Segmentation | KMeans, 5 segments, silhouette ≈ 0.20 (weak cluster structure). |

## Repository contents

| File | Purpose |
|---|---|
| `customer_shopping_behavior.csv` | Raw dataset (one row per customer, no dates). |
| `Customer_Trends_Analysis.ipynb` | Cleaning, feature engineering, database load, EDA, cohorts, models, segments, exports. Executed, with outputs. |
| `customer_behavior_sql.sql` | 12 business queries for PostgreSQL. Tested against the loaded data. |
| `Customer_behavior_dashboard.pbix` | Power BI dashboard built on the cleaned `customer` table (descriptive KPIs). |
| `outputs/customer_scores.csv` | Per-customer churn probability, predicted engagement, segment, and value/risk quadrant. |
| `outputs/segment_summary.csv` | KPIs by segment. |
| `outputs/cohort_summary.csv` | KPIs by purchase-history cohort. |
| `outputs/model_metrics.csv` | Cross-validated and holdout metrics for every model. |
| `outputs/eda_overview.png`, `outputs/dashboard_summary.png` | Charts from the notebook. |
| `requirements.txt` | Python dependencies. |

## Methodology

### Data cleaning
- **Missing ratings (37 rows):** filled with the median rating of each product category.
- **Column names:** converted to snake_case.
- **Redundant column:** `Promo Code Used` is identical to `Discount Applied` in every row. The notebook asserts this, then drops it.

### Feature engineering
- `age_group`: age quartiles (cutoffs at 31, 44, 57).
- `purchase_frequency_days`: purchase cadence converted to days.
- `history_cohort`: New (1 prior purchase), Returning (2–10), Loyal (11+). This matches the SQL definitions.
- `churn_proxy`: 1 if the customer buys at a cadence of 90 days or longer.

### Important limitations
- **There is no churn label.** The dataset has no churn or date column. `churn_proxy` is a definition, not observed churn.
- **Cohorts are purchase-history cohorts,** not signup-date cohorts, because there are no dates.
- **No leakage:** `frequency_of_purchases` and `purchase_frequency_days` define the label, so they are excluded from the churn model's features. `previous_purchases` is the engagement target, so it is excluded from the engagement model's features.

### Models
- **Classification (churn proxy):** logistic regression, KNN (k=25), and random forest. Compared with 5-fold stratified cross-validation and a 20% holdout. A majority-class baseline is included.
- **Regression (engagement):** linear regression and random forest, predicting previous purchases. Compared with 5-fold cross-validation and a mean baseline.
- **Segmentation:** KMeans on spend, purchase history, rating, and age. The number of clusters is chosen by silhouette score.
- **Scores:** churn probabilities and predicted engagement are out-of-fold predictions, so no customer is scored by a model that trained on them.

## Database

The notebook loads the cleaned data into PostgreSQL:
- Database: `customer_behavior`
- Table: `customer` (cleaned data)
- Table: `customer_scores` (per-customer scores, created when the notebook runs with a database password)

The SQL file runs against these tables.

## How to run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the notebook

The notebook reads database settings from environment variables. Set the password before you start Jupyter. The password is never stored in the notebook.

```bash
export PG_PASSWORD='your-password'
export PG_USER='postgres'        # optional, default: postgres
export PG_HOST='localhost'       # optional, default: localhost
export PG_PORT='5432'            # optional, default: 5432
export PG_DB='customer_behavior' # optional, default: customer_behavior
jupyter notebook Customer_Trends_Analysis.ipynb
```

If `PG_PASSWORD` is not set, the notebook skips the database load and still runs the analysis and writes the `outputs/` files.

### 3. Run the SQL queries

After the notebook has loaded the tables:

```bash
psql -h localhost -U postgres -d customer_behavior -f customer_behavior_sql.sql
```

### 4. View the dashboard

Open `Customer_behavior_dashboard.pbix` in Power BI Desktop. The dashboard shows descriptive KPIs. It was built before the churn and engagement scores existed, so it does not display them. To show the scores, import `outputs/customer_scores.csv` (or the `customer_scores` table) into Power BI.

## Known gaps

- The Power BI dashboard does not yet display the churn probabilities or engagement scores. Import `outputs/customer_scores.csv` to add them.
- No Tableau dashboard exists in this project.
- The churn model is evaluated against a proxy label. Results would need to be re-checked against real churn outcomes, which this dataset does not contain.
- The dataset is a single 3,900-row sample, with no time dimension.

## Tech stack

Python (pandas, NumPy, scikit-learn, SQLAlchemy, Matplotlib, Seaborn), PostgreSQL, Power BI, Jupyter.
