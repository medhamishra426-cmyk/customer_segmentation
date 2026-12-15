# Customer Segmentation & Churn Prediction

## Project Overview

This project segments 500 customers using K-Means clustering, then builds a separate
churn prediction model for each segment. It ends with business recommendations and
an estimate of the impact of targeted retention offers.

**Goals**
1. Identify customer segments with distinct churn and spending patterns.
2. Build and tune a Random Forest churn model for each segment.
3. Evaluate the models and recommend retention actions based on the results.

**Dataset:** `customer_churn.csv`, 500 customers, 9 columns. `TotalCharges` is excluded
from modelling because it does not match tenure multiplied by monthly charges.

## Setup Instructions

The notebook was developed in Google Colab.

1. Open `customer_segmentation.ipynb` in Google Colab (File → Upload notebook).
2. Upload `customer_churn.csv` to the Colab file panel (the folder icon on the left).
3. Install the report library by running:
   ```python
   !pip install reportlab -q
   ```
4. Run all cells from top to bottom (Runtime → Run all). The run takes about a minute,
   mostly for grid search.

**Local setup (optional)**

```bash
pip install pandas numpy scikit-learn scipy matplotlib reportlab
jupyter notebook customer_segmentation.ipynb
```

Python 3.10 or later is recommended.

## Code Structure

```
.
├── customer_segmentation.ipynb      # Full pipeline, run top to bottom
├── customer_churn.csv               # Input data
├── segmentation_data.csv            # Customers with segment labels
├── segment_profiles.md              # Segment descriptions and caveats
├── model_evaluation_results.csv     # Per-segment cross-validation results
├── tuning_results.csv               # Grid search: baseline vs tuned models
├── segment_impact_targeted.csv      # Threshold-based impact estimates
├── business_recommendations.pdf     # Final report with recommendations
└── README.md
```

**Notebook sections**
1. Profiling and data-quality checks
2. K-Means clustering with Elbow method and silhouette scores (k = 2 to 8)
3. Cross-check with hierarchical clustering (Ward) and DBSCAN
4. Segment naming and profiling
5. Random Forest per segment with 5-fold stratified cross-validation
6. Grid search for tuned parameters
7. Out-of-fold churn probabilities, threshold sweep, and impact estimate
8. PDF report generation

## Testing Evidence

**Clustering**
- K-Means with k = 3 was selected. Silhouette score 0.171 (k = 3), compared with
  0.169 for hierarchical clustering (Ward, k = 3).
- DBSCAN placed all 500 customers in one cluster with the chosen eps, so it was not used.

**Segments**

| Segment | Customers | Churn rate | Avg monthly charge |
|---|---|---|---|
| Steady Premium | 232 | 10.3% | $116.74 |
| Loyal Mid-Spend | 144 | 6.9% | $114.11 |
| High-Risk Budget | 124 | 15.3% | $107.28 |

**Churn models (5-fold stratified cross-validation, tuned parameters)**

| Segment | F1 (baseline → tuned) | ROC-AUC (tuned) |
|---|---|---|
| Steady Premium | 0.875 → 0.956 | 1.000 |
| Loyal Mid-Spend | 0.693 → 0.813 | 0.974 |
| High-Risk Budget | 0.844 → 0.914 | 0.997 |

**Limitations**
- The model results are unusually strong. Tenure dominates every segment, and churners
  average 6 months against 40 for non-churners. The dataset is likely synthetic, or the
  churn label closely follows tenure.
- Loyal Mid-Spend has only 10 churners, so its metrics are indicative only.
- The silhouette score (0.17) shows soft segment boundaries.
- Grid search and evaluation use the same folds, so tuned scores are slightly optimistic.
- Retention rate (20%) and offer cost ($5 per month) are assumptions, not measured values.

## Author
Medha Mishra

Medha Mishra
