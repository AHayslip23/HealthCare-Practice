# HealthCare Practice

A data cleaning, feature engineering, exploratory data analysis and machine learning project on a hospital admissions dataset (55,500 patient records). The dataset includes age, gender, blood type, medical condition, admission type, insurance provider and billing amount.

## Key Findings
- **Test Results can't be predicted from the other columns.** Six classifiers scored at the random baseline (ROC AUC 0.496–0.505 vs. 0.50). A permutation test on the best model (KNN) gave p = 0.069, so its slight lead isn't statistically significant.
- **Billing Amount can't be predicted either.** No regression model beat predicting the mean (best R² ≈ 0.000). The more flexible models did worse than the baseline (Random Forest R² = -0.127) because they overfit noise.
- **Impurity-based feature importance is misleading on this data.** It ranks columns by how many distinct values they have (Age and Length of Stay ranked highest), while permutation importance shows no feature has a measurable effect.
- **The original numeric columns are uncorrelated** (|r| < 0.01). Together with the modeling results, this suggests the dataset is synthetic, with each column generated independently.

## Repository Contents

| File | Description |
|---|---|
| `Healthcare Data Analysis.ipynb` | Main notebook: cleaning, feature engineering, EDA, clustering, classification and regression |
| `healthcare_dataset.csv` | Raw dataset (55,500 rows) |
| `Medical Condition.png` | Exported chart of admissions by medical condition |

## Commit History

### `6df1b45`: Initial commit (2026-08-02)
- Created the repository with a `.gitattributes` file.

### `90f54d8`: Commit #1, data cleaning, feature engineering and EDA (2026-08-02)
- **Added the files:** `healthcare_dataset.csv`, the notebook, and `Medical Condition.png`.
- **Cleaning:**
  - dropped `Room Number`
  - converted the admission and discharge dates to datetime
  - rounded `Billing Amount` to 2 decimals
- **Feature engineering:**
  - one-hot encoded Gender, Blood Type, Admission Type and Test Results
  - added an age range column
  - added admission and discharge year and month-year columns
  - added `Is_Lifestyle_Condition` (diabetes, hypertension, obesity) and `Is_Chronic_Condition` (asthma, cancer, arthritis) flags
- **Data quality checks:**
  - checked for nulls and duplicates (534 duplicate rows)
  - removed rows with duplicate patient names, then dropped the `Name` column
  - checked `Age` and `Billing Amount` for outliers with the IQR method (none found)
- **EDA:**
  - histograms of age and billing amount
  - yearly admissions by condition, with lifestyle vs. chronic conditions side by side
  - admission type by year
  - pivot tables of condition by admission type, blood type by condition, gender by blood type, and condition by insurance provider
  - admissions by age category

### `7adfd4d`: Commit #2, EDA nearly finished (2026-10-16)
- **Rebuilt the age brackets with `pd.cut`:** 0–17, 18–34, 35–49, 50–64, 65–74, 75–89 and 90+.
- **Removed rows with negative billing amounts.**
- **Reworked the EDA into consistent year-by-year breakdowns:**
  - patient composition by gender
  - admissions per year by medical condition, blood type, admission type, age range and insurance provider
  - billing amount by insurance provider, age bracket, gender and medical condition
- **Added a notebook checkpoint file.**

### `9b242cb`: Commit #3, billing categories, length of stay, clustering (2026-12-01)
- **Billing categories:** wrote a `billing_category` function and added a `Billing Category` column (Low / Medium / High), split into equal thirds with `pd.qcut`.
- **New column `Length of Stay`:** days between admission and discharge (1–30 days).
- **Data quality checks:**
  - IQR outlier checks on `Billing Amount` and `Length of Stay` (none found)
  - checked `Age`, `Billing Amount` and `Length of Stay` for negative values and removed 96 rows with negative billing amounts (49,992 → 49,896 rows)
  - checked for free visits ($0 bills; none found)
- **EDA:**
  - histogram and summary statistics for `Length of Stay`
  - low-billing patients broken down by insurance provider, age bracket and medical condition
  - correlation matrix of Age, Billing Amount and Length of Stay (all near zero)
- **Clustering:** K-Means on Age and Billing Amount, with an elbow plot to choose k = 4, centroids, cluster labels (`Cluster`, `Cluster Label`) and a scatter plot of the clusters.
- **Started the classification section** with `Test Results` as the target.

### `485fa1e`: Commit #4, classification and regression models (2026-12-01)
- **New feature `Billing per Day`:** Billing Amount ÷ Length of Stay, with an IQR outlier check, negative-value check, histogram and summary statistics. Its correlations with Billing Amount (0.32) and Length of Stay (-0.54) come from how it's calculated, not from a real relationship.
- **Classification (target: `Test Results`):**
  - 9 features chosen by KNN permutation importance: Age, Billing Amount, Blood Type O-, Blood Type O+, Admission Type Emergency, Medical Condition Obesity, Medication Paracetamol, Medication Penicillin, Insurance Provider Cigna
  - 75/25 stratified train-test split, stratified 10-fold cross-validation
  - six models: Logistic Regression, Decision Tree, KNN, Random Forest, Hist Gradient Boosting, XGBoost
  - scored with one-vs-rest ROC AUC, accuracy, and macro recall and precision
  - **results:** ROC AUC 0.496–0.505 and accuracy 0.331–0.341, all at the random baseline (0.50 / 0.33)
  - KNN permutation importance chart, and a permutation test with 100 shuffles: real ROC AUC 0.504 vs. a shuffled mean of 0.500, **p = 0.069** (not significant)
  - written conclusion for the classification section
- **Regression (target: `Billing Amount`):**
  - inputs: Age, Length of Stay, Gender_Male and the three Admission Type flags. Billing-derived columns (`Billing per Day`, `Billing Category`, `Cluster`, `Cluster Label`) were excluded to prevent leakage.
  - 5-fold cross-validation with eight models, including a baseline that always predicts the mean
  - **results:** the baseline, Ridge and Linear Regression tied at R² ≈ 0.000, and the more flexible models scored below the baseline (XGBoost -0.035, KNN -0.050, Decision Tree -0.060, Random Forest -0.127). Ridge on the test set: R² = -0.0003.
  - side-by-side feature importance: Random Forest impurity ranked Age (0.417) and Length of Stay (0.348) highest, but permutation importance on Ridge showed every feature under 0.0002 R², with Age the most negative
  - written conclusion for the regression section

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, XGBoost, Jupyter Notebook
