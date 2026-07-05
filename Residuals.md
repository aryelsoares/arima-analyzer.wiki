# Residuals

Residual diagnostics evaluate whether the fitted model has successfully captured the underlying structure of the time series. Well-behaved residuals should resemble white noise, exhibiting no autocorrelation and approximate normality.

<img alt="residuals" src="https://github.com/user-attachments/assets/67e84a54-f619-4e70-a5b6-6803bd7c7940" width="1200" />

---

## Residual Autocorrelation
The residual autocorrelation analysis examines whether temporal dependencies remain after model fitting.

The Autocorrelation Function (ACF) of the residuals is displayed, along with confidence intervals representing the expected range under the assumption of no serial correlation.

When all relevant lags fall within the confidence bounds, the residuals are considered uncorrelated, indicating that the model has adequately captured the time-dependent structure of the data.

A residual autocorrelation score is computed to summarize this behavior.
The score increases as residual autocorrelations remain within the confidence interval and decreases when significant correlations appear.

Early lags are penalized more heavily using an exponential weighting function, as autocorrelation at low lags is particularly harmful to forecast validity.

Scores closer to 1 indicate strong evidence of residual independence.

---

## Normality of Residuals
The normality of residuals is evaluated using a Quantile-Quantile (QQ) plot.

The QQ plot compares the empirical quantiles of the residuals with the theoretical quantiles of a normal distribution.
Points closely aligned with the reference line suggest approximate normality.

A Jarque–Bera (JB) score is reported alongside the plot to provide a statistical assessment of normality.
The JB test evaluates skewness and kurtosis deviations from a normal distribution.

Normality validation is performed based on the selected significance level.
If the test fails to reject the null hypothesis, the residuals are considered approximately normally distributed.

---

> [!NOTE]
> Passing residual diagnostics does not guarantee optimal forecasts.
>
> It indicates that model assumptions are reasonably satisfied and that the model is statistically well-specified.