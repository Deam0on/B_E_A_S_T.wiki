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

## Residual Normalization Options

Residuals are optionally normalized to allow comparison across models and experiments. Two modes are available:

- **Local normalization**: Each residual is scaled by the Δδ range of the current file.
- **Global normalization**: All residuals in the batch are scaled using the maximum Δδ across all files.

Use the `--global_norm` flag to enable batch-wide scaling.
 ---

[Return to Main Wiki](https://github.com/Deam0on/mysak_delta_iso/wiki)