# Booking Completion Prediction (Notebook)

## Objective

Prepare booking data to build a predictive model for:

- Target: `booking_complete` (0/1)

## Data inspection summary

- Dataset size: 50,000 rows × 14 columns
- Target imbalance:
    - ~85% incomplete (0)
    - ~15% complete (1)
- No missing values
- Duplicated rows removed before modeling

## Modeling approach

**Baseline: Logistic Regression (with proper preprocessing)**

- One-hot encoding for categorical variables
- Standard scaling for numeric variables
- `class_weight="balanced"` for class imbalance

Example baseline results (test set):
- ROC AUC ~ 0.77
- PR AUC ~ 0.35

Threshold tuning was applied to maximize F1 for the positive class.

**Stronger model: Random Forest**

A Random Forest model was trained and evaluated for improved ranking performance.
Example results (test set):
- ROC AUC ~ 0.77
- PR AUC ~ 0.35

**Feature contribution (Permutation Importance)**

Permutation importance (scoring = PR AUC) was used to measure which raw input variables most affect model performance.
Top drivers included:

- `booking_origin` (strongest)
- `length_of_stay`
- `route`
