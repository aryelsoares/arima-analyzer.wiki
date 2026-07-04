# Descriptive Statistics

Descriptive statistics in time series analysis are numerical and graphical measures used to summarize the patterns, trends, and dependencies within a sequence of data points ordered by time. Unlike standard descriptive statistics that treat data as independent observations, time series descriptive statistics account for temporal dependence between successive values.

<img src="https://github.com/user-attachments/assets/bc2308c2-f76f-4fb6-86f2-b657313e40c4" alt="descriptive_statistics" width="800" />
</p>

---

## Table Content
* **N**: Total number of observations in the time series. (Sample Size)
* **Mean**: Arithmetic average of the values. Sensitive to extreme values.
* **Median**: Middle value of the ordered series. More robust than the mean in the presence of outliers.
* **Fashion**: Most frequently occurring value. May be undefined or non-informative for continuous data.
* **Deviation**: Measures the dispersion of values around the mean. High values indicate greater variability.
* **Min**: Smallest observed value in the series.
* **Max**: Largest observed value in the series.

> [!NOTE]
> Descriptive statistics summarize the data distribution but do not capture temporal dependencies.
They should be used together with time series plots and autocorrelation analyses.

---

## Time Series Graph

Displays the evolution of the time series over time.

This visualization helps identify:
- Global trends
- Structural breaks
- Volatility changes
- Potential Seasonality
- Anomalous observations

It serves as a primary diagnostic tool and should be interpreted before applying any statistical transformations or forecasting models.

> [!NOTE]
> For ARIMA modeling, descriptive statistics provide insight into variance stability and data scale,
which influence differencing and transformation choices.