# Stationarity and Seasonality Scores

The stationarity and seasonality scores are heuristic indicators designed to summarize multiple statistical signals into a single, interpretable measure. They are not formal hypothesis tests and should be interpreted alongside visual diagnostics and domain knowledge.

<img alt="stationary_seasonal_score" src="https://github.com/user-attachments/assets/cd429c3b-58c1-4129-ae26-c9deb120a59c" weight="800" />

---

## Stationarity Score

The stationarity score evaluates whether the time series can be considered stationary at its current level by combining multiple stability indicators. The score is computed from three complementary factors: moving average behavior, standard deviation stability, and trend presence.

* Moving average stability measures whether the rolling mean remains approximately constant over time. Large deviations or persistent drifts reduce the stationarity score, indicating potential non-stationary behavior.

* Standard deviation stability evaluates whether the dispersion of values changes over time. Increasing or oscillating variance suggests heteroscedasticity, which negatively impacts stationarity.

* Trend assessment identifies long-term upward or downward movements in the series. Strong deterministic trends lower the stationarity score, as stationary series fluctuate around a constant mean.

Each factor contributes proportionally to the final score, which is expressed as normalized value [0,1]. Higher values indicate stronger evidence of stationarity.

## Seasonality Score

The seasonality score assesses the presence and strength of repeating patterns within the time series. This score is derived from three main factors: consistency of cycles, cyclic structure, and correlation behavior at seasonal lags.

* Consistency measures how regularly patterns repeat over time. Stable repetition intervals increase the seasonality score, while irregular or intermittent patterns reduce it.

* Cyclic structure evaluates the presence of dominant periodic components, often identified through repeating peaks in rolling statistics or autocorrelation functions.

* Correlation analysis examines autocorrelation strength at specific lags associated with seasonal periods. Significant correlations at these lags increase the seasonality score.

The final seasonality score is expressed as normalized value [0,1], where higher values indicate stronger and more reliable seasonal behavior.

## Interpretation Guidelines

Scores should be interpreted using relative thresholds rather than absolute values.

Low scores suggest weak evidence, medium scores indicate moderate signals, and high scores represent strong and consistent patterns.

These scores are intended to guide AutoARIMA modeling decisions, such as differencing or seasonal parameter selection. 

>[!NOTE]
> Stationarity and seasonality scores are heuristic indicators, not statistical tests.
>
>They summarize multiple signals to improve interpretability but do not provide p-values or guarantees.