# Getting Started

The tool features settings that allow you to modify how data is extracted and how models are analyzed to obtain the results.

<img width="1161" height="336" alt="csv_input" src="https://github.com/user-attachments/assets/18956425-90b4-43b0-9907-a46d433772c5" />

## 🛠️ Data Treatment

ETL process used to fix defects in the dataset.

---

### Missing Values

Used when the dataset contains null or missing observations.

**Forward Fill**: Propagates the last valid value forward. Best suited for slowly varying time series where abrupt changes are unlikely.

Example: [1, 2, NaN, 4] → [1, 2, 2, 4]

**Backward Fill**: Propagates the next valid value backward.

Example: [1, 2, NaN, 4] → [1, 2, 4, 4]

**Average**: Replaces missing values with the arithmetic mean of the entire series. Simple but may distort local dynamics and temporal dependencies.

**Median**: Replaces missing values with the median of the series. More robust than the mean in the presence of outliers.

**Interpolate**: Estimates missing values using linear interpolation between neighboring observations. Preserves local trends and is generally preferred for time series continuity.

---

### Duplication

Applied when duplicate timestamps or repeated observations are detected.

**Keep First**: Keeps the first occurrence and removes subsequent duplicates. Recommended when data is ordered and earlier values are considered more reliable.

**Keep Last**: Keeps the last occurrence and removes earlier duplicates. Useful when later values reflect corrections or updates.

**Average**: Replaces duplicate entries with their arithmetic mean. Smooths inconsistencies but may dampen short-term variability.

**Sum**: Aggregates duplicate values by summation. Appropriate for count-based or cumulative metrics.

---

### Outliers

Outlier handling is optional and should be used with caution, as extreme values may carry important information.

**None**: Does not apply any outlier treatment. Recommended when spikes represent real events or regime changes.

**IQR Median**: Detects outliers using the interquartile range (IQR) and replaces them with the median. Helps stabilize variance but may suppress genuine peaks.

**IQR Clamp**: Limits extreme values to the lower and upper IQR bounds. Preserves ordering while reducing the influence of extreme observations.

**Zscore Clamp**: Identifies outliers based on standard deviation thresholds (z-score) and clamps them to the acceptable range. Effective for approximately normally distributed series.

---

### Transform

Transforms change the scale or distribution of the series.

**None**: Keeps the original data unchanged.

**Log**: Applies logarithmic transformation to reduce skewness and stabilize variance. Commonly used for economic or growth-related time series.

**Min-Max**: Scales values to the range [0, 1]. Useful for visualization but may affect interpretability of residuals and forecast magnitude.

---

## ⚙️ Model Settings

**Split Size**: Defines the proportion of data used for training relative to testing.

Example: ```80% → 80% training / 20% testing```

**Precision**: Sets the number of decimal places displayed in numerical outputs. This setting affects visualization and reported metrics only and does not alter model calculations.

Range: ```1 - 6```

**Lag Amount**: Defines the maximum number of lags used in autocorrelation (ACF) and partial autocorrelation (PACF) analyses.
* Low: 10 Lags
* Medium: 20 Lags
* High: 30 Lags

**Significance**: Defines the statistical significance level used for hypothesis testing in autocorrelation and normality analyses. Lower significance levels reduce false positives but may miss weak correlations.
* Low: 1%
* Medium: 5%
* High: 10%

**Stationary Score**: Heuristic threshold used to assess whether the time series can be considered stationary at the current level. This score is based on multiple indicators, including mean stability, variance stability and trend presence.
* Low: 30%
* Medium: 50%
* High: 70%

**Seasonal Score**: Heuristic threshold used to evaluate the presence of seasonality in the time series. Seasonality assessment considers cycle consistency, periodic autocorrelations and autocorrelation behavior.
* Low: 30%
* Medium: 50%
* High: 70%

## 💉 Data Injector

This is where the CSV file is sent. The pipeline will extract data with changes requested from previous components.

Source file shows the name of the file.

### Requirements
- Input only accepts CSV files.
- Must have two columns with headers and separated by comma.
- Columns must be date and number, respectively.
- Dataset size must be between **50** and **10.000**.