# Energy Consumption Time Series Forecasting

## Objective

The objective of this project is to forecast short-term household energy consumption using historical power usage data and compare the performance of multiple forecasting models.

## Approach

* Loaded and preprocessed the Household Power Consumption dataset
* Parsed date and time information into datetime format
* Resampled the data into hourly intervals for time-series analysis
* Engineered time-based features such as:

  * Hour of day
  * Day of week
  * Weekend indicator
* Trained and compared three forecasting models:

  * ARIMA
  * Prophet
  * XGBoost
* Evaluated model performance using MAE and RMSE
* Visualized actual vs forecasted energy consumption

## Results and Insights

### Model Performance

| Model   | MAE    | RMSE   |
| ------- | ------ | ------ |
| ARIMA   | 0.5934 | 0.8187 |
| Prophet | 0.4848 | 0.6370 |
| XGBoost | 0.4988 | 0.6672 |

* Prophet achieved the best overall performance with the lowest MAE and RMSE
* XGBoost also performed well by learning nonlinear consumption patterns
* ARIMA showed comparatively higher forecasting error
* Energy usage patterns vary significantly based on time-related behavior such as hourly and weekend usage trends
# energy-consumption-time-series-forecasting
