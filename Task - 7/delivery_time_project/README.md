# Food Delivery Time Prediction

**Workora Data Science – Task 7 | Made-up practice project**

## Business question
Should the delivery app show a machine-learning delivery-time estimate, and when should it show a wider time range or a caution?

## Answer in brief
On 400 held-out deliveries, a Random Forest model had a mean absolute error (MAE) of **5.17 minutes**, compared with **8.56 minutes** for a simple training-set-average estimate. This is a **39.6% reduction** in average absolute error. Errors were higher for the combined **heavy-rain OR Old City** segment (94 test deliveries; 8.26 minutes) than for all other deliveries (306; 4.22 minutes).

## Data
- 2,000 made-up food-delivery records from 05 Jan 2026 to 28 Jun 2026, across five zones.
- Weather is missing in 53 rows and traffic in 40 rows.
- The dataset is practice material and describes no real business or people.

## Method
- 80/20 train/test split, `random_state=42` (400 test records).
- Random Forest: 400 trees, `min_samples_leaf=2`.
- Categorical missing values: most-frequent imputation; numeric missing values: median imputation.
- Preprocessing is fitted only on training data in a scikit-learn pipeline.
- Baseline predicts the training-set mean for every test record.
- Main metric: mean absolute error in minutes.

## Results
- Model MAE: 5.17 minutes; baseline MAE: 8.56 minutes.
- R-squared: 0.634.
- Heavy rain OR Old City: 8.26 minutes MAE (94 records).
- All other test deliveries: 4.22 minutes MAE (306 records).

## Recommendation
Treat the prediction as decision support, not a guaranteed arrival time. Validate on real, recent orders before launch. If validated, consider a wider estimated range or caution for heavy-rain conditions and Old City deliveries, and monitor accuracy by zone and weather.

## Limits and safe use
This is made-up practice data. The risk subgroup is relatively small. Restaurant waiting time, road closures and live incidents are absent. A random split does not prove future performance over time. Do not use predictions to rate or penalise riders.

## How to run
1. Install Python 3.10+.
2. Run `pip install -r requirements.txt`.
3. Open `notebook/delivery_time_prediction.ipynb` in Jupyter or Google Colab.
4. Keep `data/ds_delivery_times_v1.csv` in the project structure.
5. Run all cells from top to bottom. Charts are saved in `charts/`; results are saved as `model_results.csv`.

## Project files
- `notebook/delivery_time_prediction.ipynb` — reproducible analysis and model.
- `data/ds_delivery_times_v1.csv` — supplied practice data.
- `charts/` — slide-ready charts.
- `slides/` — five-slide PDF and PowerPoint.
- `one_page_summary.pdf` — manager summary.
- `requirements.txt` — pinned dependencies.
