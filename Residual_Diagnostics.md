# Residual Diagnostics – Interpretation Guide

This guide explains each diagnostic test used in residual analysis of NMR binding isotherms. It outlines what type of correlation or behavior each test detects and how to interpret the results.

---

## Statistical Residual Tests

### Ljung-Box Test

**Type of Correlation**: Detects general autocorrelation (lag-based dependence) in residuals.

**Description**: This test evaluates whether any group of autocorrelations at multiple lags is significantly different from zero. It is ideal for catching general patterns of dependency in residuals. A **p-value < 0.05** typically indicates significant autocorrelation, suggesting the model may not fully explain systematic trends in the data.

---

### Breusch-Godfrey Test

**Type of Correlation**: Serial correlation in residuals across multiple lags.

**Description**: Useful for detecting higher-order autocorrelation, especially in models where residuals may depend on more than just their immediate past value. A **low p-value** indicates correlated residuals and potential model misspecification.

---

### White’s Test (Fallback)

**Type of Correlation**: Heteroscedasticity (non-constant variance in residuals).

**Description**: Though not a direct correlation test, White's test checks if residual variance depends on input variables, which can distort autocorrelation checks. It's used as a fallback if Breusch-Godfrey fails.

---

### Ramsey RESET Test

**Type of Correlation**: Structural misspecification or omitted nonlinearities.

**Description**: The RESET test checks if the model misses key nonlinear terms or interactions. A failed test implies your model may be too simple and that nonlinear terms could improve the fit.

---

### Cook's Distance

**Type of Correlation**: Influence of individual data points on the fit.

**Description**: While not directly a correlation measure, Cook’s Distance indicates whether individual points unduly influence the regression. A high value (especially above `4/n`) suggests the point might be an outlier or leverage point skewing your fit.

---

### Normality Check (Skewness/Kurtosis)

**Type of Correlation**: Shape analysis of residual distribution.

**Description**: Evaluates whether residuals are normally distributed. Deviations in skewness or kurtosis can suggest the presence of systematic error, unmodeled structure, or outliers. The presence of heavy tails or asymmetry might reflect model mismatch or data preprocessing issues.

---

## Composite Residual Correlation Test

This test uses multiple sub-metrics to assess different aspects of non-random behavior:

### Lag-1 Pearson Correlation

**Type of Correlation**: Linear autocorrelation between consecutive residuals.

**Description**: Captures first-order linear dependencies. If residual(i) tends to predict residual(i+1), this test detects it. Correlation coefficients > 0.3 suggest mild to strong linear autocorrelation.

---

### Lag-1 Spearman Correlation

**Type of Correlation**: Monotonic, possibly nonlinear trend between consecutive residuals.

**Description**: Similar to Pearson, but captures rank-order monotonic relationships. Useful for identifying residual patterns that rise or fall in consistent order, even if not linear.

---

### Spectral Energy Ratio

**Type of Correlation**: Frequency-domain periodicity or slow-trend bias.

**Description**: Measures how much of the residual energy is contained in low frequencies. High ratios (> 25%) indicate that the residuals contain slow-changing or periodic components — a sign of systematic modeling error.

---

### Rolling R²

**Type of Correlation**: Local trend stability in residuals.

**Description**: Computes the goodness-of-fit for a linear trend inside moving windows. High average R² (> 0.3) means consistent short-term linear patterns exist — the opposite of white noise.

---

### Runs Test Ratio

**Type of Correlation**: Sign change irregularity.

**Description**: Checks whether the residuals change sign too frequently or not enough compared to expected behavior. Too few or too many runs (sign changes) implies systematic non-randomness in residual polarity — potentially missed trends or oscillations.

---

Use these diagnostics together to interpret the quality and randomness of your residuals. High confidence in uncorrelated residuals strengthens the validity of model parameters.