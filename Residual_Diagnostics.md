# Residual Diagnostics

This section describes the statistical tests used to evaluate the quality of model fits.

## Autocorrelation Tests

- **Ljung–Box test**: Tests if residuals are independently distributed.
- **Breusch–Godfrey test** (or **White's test** fallback): Detects serial correlation or heteroscedasticity.

## Model Specification

- **Ramsey RESET test**: Detects functional form misspecification.

## Outlier Detection

- **Cook’s Distance**: Identifies influential data points.

## Normality Checks

- **Skewness & Kurtosis**: Describes shape of residual distribution.
- **D’Agostino’s test**: Normality test based on skew and kurtosis.

## Zero-Crossing Noise Test

Compares the residual zero-crossing behavior to white noise for additional insight into residual randomness.

---

# Residual Diagnostics and Normalization

## Overview

After each model fit, the tool performs statistical analysis on residuals to determine if they exhibit autocorrelation, non-randomness, or deviation from expected Gaussian behavior.

## Standard Tests

- **Ljung-Box**: Tests for autocorrelation
- **Breusch-Godfrey or White's**: Serial correlation or heteroscedasticity
- **Ramsey RESET**: Non-linearity or omitted variables
- **Cook’s Distance**: Influence of individual points
- **Skewness / Kurtosis / Normality**: Deviation from normal residuals

## Custom Residual Pattern Test

To improve sensitivity for detecting correlation or trends in residuals, a custom test is implemented that analyzes:

- 1st-order differences (trend strength)
- 2nd-order differences (curvature)
- Sign change ratio (randomness)

If residuals are too flat, too smooth, or overly structured, the test flags them.
 ---

[Return to Main Wiki](https://github.com/Deam0on/mysak_delta_iso/wiki)