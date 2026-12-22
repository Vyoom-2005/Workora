# Delivery Time Prediction — Completed Task 3

## Files
- `delivery_time_prediction_completed.ipynb` — completed and executed notebook, including plots, preprocessing pipelines, cross-validation, test results, and final recommendation.
- `ds_delivery_times_v1.csv` — supplied practice dataset required by the notebook.

## Run in Google Colab
1. Open https://colab.research.google.com/
2. Upload `delivery_time_prediction_completed.ipynb`.
3. In the notebook's Files panel, upload `ds_delivery_times_v1.csv`.
4. Choose Runtime → Run all.
5. To share, use Share → General access → Anyone with the link → Viewer, then test the link in a private/incognito window.

## Results (minutes)
| Model | 5-fold CV MAE | CV standard deviation | Test MAE |
|---|---:|---:|---:|
| Baseline (training mean) | — | — | 8.56 |
| Linear Regression | 4.73 | 0.10 | 4.80 |
| Random Forest (200 trees) | 5.18 | 0.18 | 5.17 |

**Recommendation:** Linear Regression, because it has the lowest test MAE and is simpler and easier to explain.

The notebook's final check cell reports OK for features, leakage, baseline, and model results.
