# Completed: Forecasting Daily Sales

## Files
- `Completed_Forecasting_Daily_Sales.ipynb`: completed and executed notebook, including plots, metrics, interpretation and validation.
- `ds_daily_sales_v1.csv`: supplied 731-day dataset required by the notebook.

## Run in Google Colab
1. Upload both files to the same Colab session.
2. Open `Completed_Forecasting_Daily_Sales.ipynb`.
3. Select **Runtime -> Run all**.
4. Confirm the final validation cell reports `OK` for the split and all three forecasting methods.

## Main test results
The final 56 days (6 Nov 2025 to 31 Dec 2025) are held out from fitting.
- Same weekday, last training week: MAE Rs 7,216; MAPE 12.1%.
- 28-day moving average: MAE Rs 14,054; MAPE 29.4%.
- Holt-Winters additive trend and weekly seasonality: MAE Rs 6,129; MAPE 10.8%.

The notebook includes the required analysis and charts. Minor forecast-value differences can occur across statsmodels versions; the Holt-Winters MAE is within the assignment guide's 5% tolerance.
