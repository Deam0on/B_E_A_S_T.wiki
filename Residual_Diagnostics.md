# Residual Diagnostics

BEAST provides a comprehensive suite of statistical diagnostics to evaluate the quality and validity of model fits. These diagnostics are systematically organized into three categories to help users understand model performance and identify potential issues.

---

## Overview

The residual diagnostics in BEAST are structured into three main categories:

1. **Criteria** - Standard fit quality metrics
2. **Core Tests** - Essential statistical tests for model validation
3. **Optional Tests** - Advanced pattern detection and outlier analysis

Each diagnostic provides specific insights into different aspects of model performance, from basic goodness-of-fit to sophisticated pattern detection in residuals.

---

## Criteria

These fundamental metrics assess the basic quality of model fits and provide standard comparison benchmarks.

### R² (Coefficient of Determination)
**Range**: 0 to 1 | **Target**: > 0.98

**Description**: Measures the proportion of variance in the experimental data explained by the model. Higher values indicate better fit quality.

**Interpretation**:
- **> 0.98** → Excellent fit quality
- **0.95-0.98** → Good fit, may be acceptable
- **< 0.95** → Poor fit, model may be inadequate

### RMSE (Root Mean Square Error)
**Range**: 0 to ∞ | **Target**: Low

**Description**: Measures the average magnitude of residuals in the same units as the experimental data. Lower values indicate better precision.

**Interpretation**:
- **Low values** → Good model precision
- **High values** → Poor fit or high experimental noise

### Weighted RMSE
**Range**: 0 to ∞ | **Target**: Low

**Description**: RMSE normalized by the global range of Δδ values across all datasets, enabling comparison across different experimental scales.

**Interpretation**:
- **Low values** → Good normalized fit quality
- **High values** → Poor relative performance

### AIC (Akaike Information Criterion)
**Range**: −∞ to ∞ | **Target**: Low

**Description**: Balances model fit quality against complexity (number of parameters). Used for comparing different models on the same dataset.

**Interpretation**:
- **Lower values** → Better model selection
- **Higher values** → Overfitting or poor fit

### BIC (Bayesian Information Criterion)
**Range**: −∞ to ∞ | **Target**: Low

**Description**: Similar to AIC but with stronger penalty for model complexity. More conservative than AIC for model selection.

**Interpretation**:
- **Lower values** → Better model selection (stricter than AIC)
- **Higher values** → Model too complex or poor fit

---

## Core Tests

Essential statistical tests that validate fundamental assumptions about residual behavior and model adequacy.

### Shapiro-Wilk (Normality Test)
**Output**: Passed/Failed | **Target**: Passed

**Description**: Tests whether residuals follow a normal distribution, which is a key assumption for parameter confidence intervals and statistical inference.

**What it detects**: Non-normal distributions, outliers, skewed residuals, heavy tails

**Interpretation**:
- **Passed** → Residuals are normally distributed
- **Failed** → Residuals may contain outliers, systematic bias, or heavy-tailed distributions

### Ljung-Box Test (Autocorrelation)
**Range**: 0 to 1 (p-value) | **Target**: > 0.05

**Description**: Detects general autocorrelation across multiple lags in residuals. Tests whether residuals are independent across the concentration range.

**What it detects**: Systematic trends, periodicities, temporal dependencies

**Interpretation**:
- **p ≥ 0.05** → Residuals appear independent (good)
- **p < 0.05** → Autocorrelation present, model may miss systematic effects

### Ramsey RESET Test (Model Misspecification)
**Range**: 0 to 1 (p-value) | **Target**: > 0.05

**Description**: Tests whether the model functional form is adequate or if important nonlinear terms are missing.

**What it detects**: Structural misspecification, omitted nonlinearities, wrong functional form

**Interpretation**:
- **p ≥ 0.05** → No evidence of misspecification
- **p < 0.05** → Model may be too simple, try different binding model

### Lag-1 Pearson Correlation
**Range**: -1 to 1 | **Target**: < 0.35

**Description**: Measures linear correlation between consecutive residuals. Detects first-order linear autocorrelation.

**What it detects**: Linear trends, systematic drift in residuals

**Interpretation**:
- **|r| < 0.35** → No strong linear autocorrelation
- **|r| ≥ 0.35** → Linear trend present in residuals

### Lag-1 Spearman Correlation
**Range**: -1 to 1 | **Target**: < 0.35

**Description**: Measures monotonic (rank-order) correlation between consecutive residuals, capturing nonlinear but consistent trends.

**What it detects**: Monotonic trends, consistent directional patterns

**Interpretation**:
- **|ρ| < 0.35** → Residuals appear independent
- **|ρ| ≥ 0.35** → Monotonic pattern detected

### Rolling window R² Analysis
**Range**: 0 to 1 | **Target**: < 0.35

**Description**: Computes R² for linear trends within sliding windows across residuals. High values indicate persistent local structure.

**What it detects**: Local trends, segmented patterns, regional systematic errors

**Interpretation**:
- **< 0.35** → No persistent local patterns
- **≥ 0.35** → Consistent local structure indicates model inadequacy

---

## Optional Tests

Advanced diagnostics for detailed pattern detection, outlier identification, and sophisticated residual analysis.

### Runs Test Ratio (Sign Clustering)
**Range**: 0 to ~2.0 | **Target**: ≈ 1.0 (0.65-1.35)

**Description**: Compares the number of sign changes in residuals to expected random behavior. Detects clustering of positive/negative residuals.

**What it detects**: Sign clustering, systematic over/under-prediction regions, oscillatory patterns

**Interpretation**:
- **0.65-1.35** → Normal randomness in sign changes
- **< 0.65** → Too few runs, residuals cluster by sign
- **> 1.35** → Too many runs, excessive alternation

### Zero-Crossing Similarity
**Range**: 0 to 100% | **Target**: > 80%

**Description**: Compares the zero-crossing behavior of residuals to simulated white noise. High similarity indicates random-like behavior.

**What it detects**: Non-random fluctuation patterns, systematic deviations from noise-like behavior

**Interpretation**:
- **> 80%** → Residuals behave like white noise
- **≤ 80%** → Systematic patterns present

### Cook's Distance (Outlier Detection)
**Range**: 0 to ∞ | **Target**: < 1.0

**Description**: Identifies individual data points that exert excessive influence on the model fit. High values indicate potential outliers or leverage points.

**What it detects**: Influential outliers, data points that disproportionately affect fit parameters

**Interpretation**:
- **< 1.0** → No problematic outliers
- **≥ 1.0** → Outliers may be distorting the fit

### Breusch-Godfrey Test
**Range**: 0 to 1 (p-value) | **Target**: > 0.05

**Description**: Tests for higher-order serial correlation in residuals across multiple lags. More sophisticated than simple lag-1 tests.

**What it detects**: Complex autocorrelation patterns, higher-order dependencies

**Interpretation**:
- **p ≥ 0.05** → No evidence of serial correlation
- **p < 0.05** → Higher-order autocorrelation detected

---

## Diagnostic Table Output

BEAST presents these diagnostics in a structured table format for each model, organized by category:

```
=== Criteria ===
Metric          Value    Acceptable Range    Interpretation
R²              0.9923   > 0.98             OK - No significant issues detected
RMSE            2.45     Low                Lower indicates better fit
AIC             -45.2    Low                Used to compare model fit

=== Core Tests ===
Normality test  Passed   Passed             OK - No significant issues detected
Ljung-Box p     0.234    > 0.05             OK - No significant issues detected
RESET p         0.156    > 0.05             OK - No significant issues detected

=== Optional Tests ===
Cook's Distance 0.23     < 1.0              OK - No significant issues detected
Run ratio       1.12     ≈ 1.0              OK - No significant issues detected
```

---

## Best Practices

### Interpreting Multiple Failed Tests
- **Single failed test**: May indicate specific issue (e.g., one outlier, minor autocorrelation)
- **Multiple failed tests**: Suggests fundamental model inadequacy or data quality issues
- **Systematic patterns**: Consider different binding models or data preprocessing

### Model Selection Guidelines
1. **Start with criteria**: Ensure R² > 0.98 and reasonable RMSE
2. **Check core tests**: All should pass for reliable parameter estimates
3. **Review optional tests**: Help identify specific improvement areas
4. **Compare models**: Use AIC/BIC for systematic model comparison

### Common Diagnostic Patterns
- **High autocorrelation + low R²**: Model missing binding mode or cooperative effects
- **Failed normality + high Cook's Distance**: Outliers affecting fit
- **High spectral ratio + failed runs test**: Systematic trend not captured by model
- **Failed RESET + low R²**: Need more complex binding model

---

## Implementation Notes

- Tests are automatically run for each model and dataset
- Use `--skip_tests` flag to disable optional diagnostics for faster processing
- All diagnostic results are saved in CSV output and logged for review
- Failed tests are flagged in the summary for easy identification

This comprehensive diagnostic suite ensures robust model validation and helps users make informed decisions about binding model selection and data quality.
