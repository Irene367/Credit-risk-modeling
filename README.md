# Credit-risk-modeling
CREDIT RISK PREDICTION UNDER PRACTICAL CONSTRAINTS: A MULTI-DATASET STUDY OF MODEL PERFORMANCE, INTERPRETABILITY, AND VALIDATION

## LendingClub experiment

This research notebook compares Logistic Regression, Random Forest, and XGBoost across four nested sets of original loan fields: 17 (100%), 13 (75%), 9 (50%), and 5 (25%). The shared feature ranking is based on mutual information estimated from the training partition.

The notebook includes validation and independent test evaluation, repeated stratified cross validation, calibration, model interpretation, probability to score conversion, score group analysis, and an audit of the original feature ranking. Code comments and several tables are in Chinese.

## Run

1. Open [lending-club.ipynb](lending-club.ipynb) in a Kaggle Python notebook.
2. Add the LendingClub dataset used by this experiment. The notebook reads /kaggle/input/datasets/ireneliu11/lendingclub/loan.csv.
3. Run the notebook from top to bottom. It uses pandas, NumPy, scikit-learn, XGBoost, Matplotlib, and IPython.

The notebook was exported with code and markdown only. Cell outputs and execution counts were removed before publication. It writes scoring and ranking audit files under /kaggle/working/lendingclub_score_outputs/ when run. The source loan data and generated record-level outputs are not included in this repository.

## Experimental scope

The feature subsets and model settings are reused across the later score analysis. Score conversion does not retrain or recalibrate the models. The notebook is intended as a reproducible research record, not an operational lending decision system.
