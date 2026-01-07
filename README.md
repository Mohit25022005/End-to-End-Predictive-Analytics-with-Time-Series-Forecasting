# End-to-End-Predictive-Analytics-with-Time-Series-Forecasting
# 📈 Airline Passenger Time Series Forecasting

**Forecasting the skies—literally!** This project predicts monthly airline passenger numbers using advanced time series analysis. From trend spotting to seasonal modeling, we take the classic airline dataset and turn it into a crystal ball.

---

## 🚀 Project Objective

To build a robust **time series forecasting model** that predicts future airline passenger numbers. This project covers the full workflow, from data exploration to **ARIMA** and **SARIMA** modeling, complete with evaluation and visualization.

---

## 🧠 Core Concepts Covered

1. **Time Series Fundamentals** – Trend, seasonality, residuals, and noise.
2. **Stationarity** – Why constant mean & variance matter, and how to test with the Augmented Dickey-Fuller (ADF) test.
3. **Data Transformation** – Log transforms and differencing to stabilize variance and remove trends.
4. **Model Identification** – Using ACF and PACF plots to identify ARIMA parameters.
5. **ARIMA Modeling** – Building a baseline non-seasonal model.
6. **SARIMA Modeling** – Tackling seasonality head-on with SARIMA.
7. **Forecasting & Evaluation** – Making predictions and quantifying accuracy with RMSE.

---

## 📊 Dataset

* **Source:** [Airline Passenger Dataset (1949–1960)](https://raw.githubusercontent.com/kush-agra-soni/6_airline_passenger_prediction/refs/heads/main/airline_passenger_timeseries.csv)
* **Frequency:** Monthly
* **Feature:** `Passengers` (number of monthly passengers)
* **Observation:** Clear upward trend + yearly seasonality.

---

## 🧐 Exploratory Data Analysis

* **Upward Trend:** Passenger numbers grow steadily over time.
* **Seasonality:** Peaks and troughs repeat annually.
* **Increasing Variance:** Seasonal fluctuations grow larger over time.

Decomposition confirmed a **multiplicative pattern**, suggesting log transformation for variance stabilization.

---

## 🔬 Stationarity Testing

* **ADF Test Result (Original Data):**

  * Test Statistic = 0.815
  * p-value = 0.991 → non-stationary ✅

* **Solution:** Apply **log transform** + **first differencing** + **seasonal differencing (lag=12)**.

* **ADF Test Result (Transformed Data):**

  * Test Statistic = -4.443
  * p-value = 0.0002 → stationary 🎯

> Now we have a series ready for ARIMA/SARIMA modeling.

---

## 📈 Model Identification

* **ACF & PACF Plots:**

  * PACF cuts off at lag 1 → suggests `p=1`
  * ACF cuts off at lag 1 → suggests `q=1`
* **Initial ARIMA:** ARIMA(1,1,1) → captures trend but **misses seasonality**.

---

## ✈️ SARIMA: Capturing Seasonality

* **SARIMA(p,d,q)(P,D,Q,m)** allows modeling both trend and seasonality.
* Grid search over parameters optimized **AIC/BIC**.
* Best configuration: `SARIMA(2,0,0)(1,0,1,12)` → perfectly captures trend & seasonal cycles.

**Forecast vs Actual:**

* SARIMA model **matches seasonal peaks and troughs**, outperforming non-seasonal ARIMA.
* RMSE on test set: ✅ **low and acceptable**, showing strong predictive power.

---

## 💡 Key Takeaways

1. Airline passenger data is **non-stationary**: trends + seasonal spikes must be addressed.
2. **Log transform + differencing** is critical for variance stabilization and stationarity.
3. **ARIMA** models trends well, but **SARIMA is essential for seasonality**.
4. Systematic **grid search** with AIC/BIC ensures optimized parameter selection.
5. Proper modeling of trend + seasonality → **accurate forecasts** and actionable insights.

---

## 🖼 Visualizations

* Time Series Plot (Original vs Transformed)
* Decomposed Components (Trend, Seasonality, Residuals)
* ACF & PACF Plots
* Forecast Plots: ARIMA vs SARIMA (with confidence intervals)

---

## 📚 References

* [Statsmodels Documentation – Time Series Analysis](https://www.statsmodels.org/stable/tsa.html)
* [Airline Passenger Dataset](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv)
---

## ✨ Conclusion

This project demonstrates **end-to-end time series forecasting**, highlighting the importance of **stationarity, parameter tuning, and seasonal modeling**. SARIMA clearly outperforms basic ARIMA by capturing both **trend** and **seasonal cycles**, making it a powerful tool for forecasting airline passengers—or any seasonal time series.

> “Predicting the skies just got a little easier.” ✈️
