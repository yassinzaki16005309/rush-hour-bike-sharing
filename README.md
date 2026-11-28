# Rush Hour: Predicting Bike-Sharing Demand

Predict hourly bike-share rentals (`cnt`) from calendar and weather features, then classify
"high-demand" hours. Everything is built **from scratch with NumPy** (own gradient descent,
polynomial expansion, Elastic Net, logistic regression); scikit-learn is used only for
splitting, metrics and one sanity check.

## Results (validation, seeded 80/20 split)

| Phase | Method | Key result |
|---|---|---|
| 1 | Linear regression, batch GD on `log(1+cnt)` | R² 0.717, RMSE 94.8 (underfits) |
| 1 bonus | Asymmetric loss (under-prediction costs 3×) | operator cost −11% (19,144 → 17,056) |
| 2 | Polynomial + hour × workingday interaction | degree 3: R² 0.903, RMSE 55.6 |
| 3 | Bias–variance, learning curves, time-aware splits | bias-dominated; random split ~20% too optimistic; target degree 2 |
| 4 | Ridge / Lasso / Elastic Net + feature verdicts | final Lasso (λ = 0.001): RMSE 54.3 random, 60.0 chronological |
| 5 | Logistic regression (own GD), "high demand" label | F1 0.627, ROC-AUC 0.846, recall 0.760 |

Highlights
- The `hr × workingday` interaction drove most of the gain (R² 0.717 → 0.877 alone).
- Chronological and held-out-day validation exposed time drift and same-day leakage that a
  random split hides (RMSE 55.6 vs 62.0 vs 66.7).
- The "high demand" label is relative to hour × day type × year, so the classifier can't just
  read the clock.

Final test predictions (Lasso, degree 2): [`outputs/test_predictions.csv`](outputs/test_predictions.csv).

## Layout

```
rush-hour-bike-sharing/
├── rush_hour_bike_sharing.ipynb   # full pipeline, Phases 0–5 + final predictions
├── data/                          # train.csv, test.csv, sample_submission.csv
├── outputs/test_predictions.csv   # instant,cnt for the 574 test hours
├── reports/rush_hour_notebook_export.pdf
└── requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
cp data/*.csv .          # the notebook reads the CSVs from its own folder
jupyter notebook rush_hour_bike_sharing.ipynb
```

The last cell writes predictions to `sample_submission.csv` (overwriting the template copy
in the notebook's folder); the committed copy is `outputs/test_predictions.csv`.
Re-running the notebook end to end reproduces those predictions exactly.
