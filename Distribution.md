# Distribution

Analyzes the statistical distribution and stability of the time series using complementary visual diagnostics.

<img width="1200" alt="distribution" src="https://github.com/user-attachments/assets/0160ece6-e7b8-485b-a411-d336d0032748" />

---

## Histogram

The histogram represents the empirical probability density of the time series values.

The Kernel Density Estimation (KDE) curve provides a smooth approximation of the underlying distribution, allowing clearer identification of skewness, multimodality, and deviations from normality.

### How It Works
* Histogram bins group observations into value ranges
* KDE estimates a continuous density function using kernel smoothing
* Both are computed using the original, non-differenced series

### Interpretation Guidelines
* Symmetric, bell-shaped KDE suggests approximate normality
* Skewed distributions may benefit from logarithmic transformation
* Multimodal shapes may indicate regime changes or seasonality
* Heavy tails suggest increased probability of extreme events

---

## Rolling Statistics

Displays the time series alongside its rolling mean and rolling standard deviation.

This visualization evaluates stability of the mean and variance over time, which are key assumptions for ARIMA modeling.

### How it works
* A sliding window is applied across the series
* Window size is automatically inferred from the dominant repetition peak
* The same window is used for seasonality diagnostics

### Interpretation Guidelines
* Stable rolling mean indicates potential stationarity
* Increasing rolling variance suggests heteroscedasticity
* Periodic oscillations in rolling statistics indicate seasonality
* Structural breaks appear as abrupt shifts in both metrics

> [!IMPORTANT]
> Distribution analysis does not modify data.
> 
> It provides diagnostic insight that guides transformations and differencing decisions.