# Heart Disease Prediction: External Validation Across Hospitals

Code for an ongoing study on how well heart disease prediction models generalize to an unseen hospital.

Data: UCI Heart Disease dataset (Cleveland, Hungarian, Switzerland, VA Long Beach; 920 patients), downloaded automatically by the notebook.
https://archive.ics.uci.edu/dataset/45/heart+disease

## Notebook
`Heart_Disease_Prediction_v3.ipynb` (open in Google Colab and run all cells).

It includes:
- Missing-value indicators and leakage-free preprocessing
- Hyperparameter tuning (cross-validation on the training set only)
- Bootstrap 95% confidence intervals
- Leave-One-Source-Out external validation
- Per-hospital recalibration
- Calibration analysis and permutation feature importance

## Status
Manuscript in preparation. Random seed: 42.

## License
MIT
