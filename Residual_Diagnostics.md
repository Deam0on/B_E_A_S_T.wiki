
# Residual Diagnostics — Test Interpretations

This document describes the statistical and custom residual diagnostic tests used in this tool, with guidance on what each test detects and how to interpret the results.

---

## Standard Residual Diagnostics

### 1. Ljung-Box Test
**Type of correlation tested**: Autocorrelation at multiple lags.

**Description**:  
Checks whether a group of autocorrelations differs from zero. Useful for identifying trend-like or repetitive patterns.

**Interpretation**:  
- **p < 0.05** → Autocorrelation present. Residuals may be structured.  
- **p ≥ 0.05** → Residuals likely resemble white noise.

---

### 2. Breusch-Godfrey (or White's) Test
**Type of correlation tested**: Serial correlation or heteroscedasticity.

**Description**:  
Detects higher-order autocorrelation and/or non-constant variance in residuals.

**Interpretation**:  
- **p < 0.05** → Residuals likely exhibit correlation or non-uniform variance.  
- **p ≥ 0.05** → Residuals are likely random.

---

### 3. Ramsey RESET Test
**Type of correlation tested**: Model misspecification.

**Description**:  
Tests whether nonlinear terms (powers of predictions) improve the fit. Detects omitted variables or wrong model form.

**Interpretation**:  
- **p < 0.05** → Model may be mis-specified. Try a different form.  
- **p ≥ 0.05** → No evidence of structural problems.

---

### 4. Cook’s Distance
**Type of structure tested**: Influential outliers.

**Description**:  
Measures the influence of individual data points on the overall regression. Larger values mean higher leverage.

**Interpretation**:  
- **max > 4/n** → Outliers that may distort results.  
- **max ≤ 4/n** → No problematic outliers.

---

### 5. Normality Check (Skewness, Kurtosis, Z-score)
**Type of structure tested**: Gaussianity of residuals.

**Description**:  
Evaluates whether residuals resemble a normal distribution.

**Interpretation**:  
- **Skew ≈ 0, Kurtosis ≈ 0, Z-scores < 3** → Residuals likely normal.  
- **Extreme values** → Residuals might have heavy tails or asymmetry.

---

### 6. Zero-Crossing Test
**Type of structure tested**: Residual sign randomness.

**Description**:  
Compares number of sign changes to white noise benchmark.

**Interpretation**:  
- **Similarity > 90%** → Likely random behavior.  
- **Similarity < 80%** → Possible structural pattern.

---

## Custom Composite Residual Tests

### 1. Lag-1 Pearson Correlation
**Type of correlation tested**: Linear autocorrelation.

**Description**:  
Detects simple linear relationships between consecutive residuals.

**Interpretation**:  
- **|r| > 0.3** → Suggests autocorrelation.  
- **|r| ≤ 0.3** → No strong linear correlation.

---

### 2. Lag-1 Spearman Correlation
**Type of correlation tested**: Monotonic trends.

**Description**:  
Captures monotonic (not necessarily linear) relationships in residual order.

**Interpretation**:  
- **|ρ| > 0.3** → Residuals likely non-random.  
- **|ρ| ≤ 0.3** → Residuals appear independent.

---

### 3. Spectral Energy Ratio
**Type of correlation tested**: Low-frequency dominance.

**Description**:  
Detects if residual energy is concentrated in slow-changing (trend-like) components.

**Interpretation**:  
- **> 25%** in low frequencies → Drift or trend present.  
- **≤ 25%** → Residuals resemble white noise.

---

### 4. Rolling Window R²
**Type of correlation tested**: Local linear trends.

**Description**:  
Measures how linear small segments of the residuals are.

**Interpretation**:  
- **Avg R² > 0.3** → Persistent pattern across segments.  
- **≤ 0.3** → Segments appear random.

---

### 5. Runs Test Ratio
**Type of structure tested**: Expected sign changes.

**Description**:  
Assesses whether the sequence of residual signs switches randomly.

**Interpretation**:  
- **< 0.7 or > 1.3** → Residuals exhibit clustering or over-alternation.  
- **≈ 1.0** → Matches expected randomness.

---
