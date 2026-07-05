# Correlation

The correlation analysis visualizes temporal dependencies within the time series using autocorrelation and partial autocorrelation diagnostics.

<img alt="correlation" src="https://github.com/user-attachments/assets/38d5fc93-7661-450a-9aee-582758311441" width="1200" />

---

## What is shown
By default, the analysis displays:
* **ACF** (Autocorrelation Function)

    Measures the correlation between the series and its lagged values.
* **PACF** (Partial Autocorrelation Function)

    Measures the correlation between the series and a specific lag after removing the effects of intermediate lags.

When seasonality is detected, additional plots are included:
* **SACF** (Seasonal Autocorrelation Function)
* **SPACF** (Seasonal Partial Autocorrelation Function)

## How it works

Autocorrelations are computed for a predefined number of lags determined by the selected lag amount.

Confidence intervals are shown to indicate statistical significance under the assumption of white noise.

Bars exceeding the confidence bounds represent statistically significant correlations.

The first lag rejection is highlighted using an X marker, indicating that the null hypothesis of no autocorrelation at lag 1 is rejected.

## Interpretation Guidelines
* Significant spikes in ACF suggest potential values for the MA (q) parameter.
* Significant spikes in PACF suggest potential values for the AR (p) parameter.
* Gradual decay in ACF combined with sharp PACF cutoffs indicates autoregressive behavior.
* Seasonal spikes at regular intervals indicate seasonal parameters.
* Absence of significant correlations suggests a near-random or over-differenced series.

> [!IMPORTANT]
> Correlation diagnostics guide the selection of maximum AR and MA orders.
>
> They do not uniquely determine model parameters and should be combined with information criteria.