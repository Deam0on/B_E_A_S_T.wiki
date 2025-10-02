# Fit Diagnostics

BEAST provides a comprehensive suite of statistical diagnostics to evaluate the quality and validity of model fits. These diagnostics are systematically organized into three categories to help users understand model performance and identify potential issues.

---

## Overview

The fit diagnostics in BEAST are structured into three main categories:

1. **Criteria** - Standard fit quality metrics for model comparison
2. **Core Tests** - Essential statistical tests for model validation
3. **Optional Tests** - Advanced pattern detection and outlier analysis

Each diagnostic provides specific insights into different aspects of model performance, from basic goodness-of-fit to sophisticated pattern detection in residuals.

### What Are Residuals?

**Residuals** are the differences between experimental data and model predictions:

$$\text{residual}_i = \Delta\delta_{\text{exp},i} - \Delta\delta_{\text{model},i}$$

Ideal residuals should be:
- **Random** - No systematic patterns
- **Small** - Close to zero on average
- **Normally distributed** - Bell-shaped distribution
- **Independent** - No correlation between consecutive points

Diagnostics test these properties to validate model adequacy.

---

## Criteria

These fundamental metrics assess the basic quality of model fits and provide standard comparison benchmarks.

### R² (Coefficient of Determination)
**Range**: 0 to 1 | **Target**: > 0.98 | **Value Range**: 0 to 1

**Description**: Measures the proportion of variance in the experimental data explained by the model. Represents how well the model captures data trends.

**Formula**:

$$R^2 = 1 - \frac{\sum(y_{\text{exp}} - y_{\text{model}})^2}{\sum(y_{\text{exp}} - \bar{y}_{\text{exp}})^2}$$

**Interpretation**:
- **> 0.98** → Excellent fit quality - Model explains >98% of variance
- **0.95-0.98** → Good fit - May be acceptable depending on data quality
- **0.90-0.95** → Moderate fit - Consider alternative models
- **< 0.90** → Poor fit - Model inadequate for this system

**Common issues causing low R²**:
- Wrong binding model (e.g., using 1:1 for 2:1 system)
- Insufficient data points near saturation
- High experimental noise
- Competing equilibria not accounted for

---

### RMSE (Root Mean Square Error)
**Range**: 0 to ∞ | **Target**: Low | **Value Range**: 0 to ∞ (same units as Δδ)

**Description**: Measures the average magnitude of residuals in the same units as the experimental data (Hz or ppm). Represents typical prediction error.

**Formula**:

$$\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(\Delta\delta_{\text{exp},i} - \Delta\delta_{\text{model},i})^2}$$

**Interpretation**:
- **< 2% of Δδ range** → Excellent precision
- **2-5% of Δδ range** → Acceptable precision
- **> 5% of Δδ range** → Poor fit or high noise

**Example**: If Δδ ranges from 0 to 50 Hz, RMSE < 1 Hz (2%) is excellent.

**Note**: RMSE is scale-dependent - compare only within same dataset. Use weighted RMSE for cross-dataset comparisons.

---

### Weighted RMSE (wRMSE)
**Range**: 0 to ∞ | **Target**: Low | **Value Range**: 0 to ∞ (dimensionless)

**Description**: RMSE normalized by the global maximum Δδ across all datasets in the batch analysis, enabling fair comparison across different experimental scales.

**Formula**:

$$\text{wRMSE} = \frac{\text{RMSE}}{\max(\Delta\delta_{\text{global}})}$$

**Interpretation**:
- **< 0.02** → Excellent normalized fit
- **0.02-0.05** → Good normalized fit
- **> 0.05** → Relatively poor performance

**Why use wRMSE?**
- Allows comparing models across different host-guest systems
- Accounts for different chemical shift ranges (e.g., aromatic vs aliphatic protons)
- Useful when analyzing multiple datasets simultaneously

---

### AIC (Akaike Information Criterion)
**Range**: −∞ to ∞ | **Target**: Lowest value | **Value Range**: −∞ to ∞

**Description**: Balances model fit quality against complexity (number of parameters). Used for comparing different models on the **same dataset**.

**Formula**:

$$\text{AIC} = n \ln\left(\frac{\text{RSS}}{n}\right) + 2k$$

Where:
- $n$ = number of data points
- RSS = residual sum of squares
- $k$ = number of fitted parameters

**Interpretation**:
- **Lower is better** - Indicates optimal balance of fit vs complexity
- **ΔAIC < 2** → Models essentially equivalent
- **ΔAIC 4-7** → Considerable support for lower AIC model
- **ΔAIC > 10** → Strong support for lower AIC model

**Example interpretation**:
```
Model          AIC      ΔAIC
1:1 (HG)      -45.2     0.0    ← Best model (lowest AIC)
2:1 (HG+H₂G)  -42.1     3.1    ← Moderately worse
Dimer         -38.5     6.7    ← Considerably worse
```

**Important**: Only compare AIC values for fits to the **same dataset**. Absolute AIC values are meaningless.

---

### BIC (Bayesian Information Criterion)
**Range**: −∞ to ∞ | **Target**: Lowest value | **Value Range**: −∞ to ∞

**Description**: Similar to AIC but with stronger penalty for model complexity. More conservative model selection criterion, especially with larger datasets.

**Formula**:

$$\text{BIC} = n \ln\left(\frac{\text{RSS}}{n}\right) + k \ln(n)$$

**Interpretation**:
- **Lower is better** - Favors simpler models than AIC
- **ΔBIC < 2** → Weak evidence
- **ΔBIC 2-6** → Positive evidence for lower BIC model
- **ΔBIC 6-10** → Strong evidence
- **ΔBIC > 10** → Very strong evidence

**AIC vs BIC**:
- **AIC** - Better for prediction, more tolerant of complexity
- **BIC** - Better for identifying "true" model, penalizes complexity more
- If AIC and BIC agree → Strong confidence in model choice
- If they disagree → AIC favors complex model, BIC favors simple model

---

## Core Tests

Essential statistical tests that validate fundamental assumptions about residual behavior and model adequacy. **These should ideally all pass** for reliable parameter estimates.

### Shapiro-Wilk Test (Normality)
**Output**: p-value | **Target**: p > 0.05 | **Value Range**: 0 to 1

**Description**: Tests whether residuals follow a normal (Gaussian) distribution, which is a key assumption for parameter confidence intervals and statistical inference.

**What it tests**: The null hypothesis that residuals come from a normal distribution.

**What it detects**: 
- Non-normal distributions
- Skewed residuals
- Heavy tails (outlier-prone distributions)
- Multimodal distributions

**Interpretation**:
- **p > 0.05** → Cannot reject normality - Residuals appear normally distributed ✓
- **p ≤ 0.05** → Reject normality - Residuals show non-normal behavior ✗

**Why it matters**:
- Parameter uncertainties (errors) assume normal residuals
- Non-normality suggests outliers or systematic model inadequacy
- Confidence intervals may be unreliable if test fails

**Common causes of failure**:
- One or more outliers in data
- Wrong binding model
- Heteroscedasticity (variance changes across concentration range)

---

### Ljung-Box Test (Autocorrelation)
**Output**: p-value | **Target**: p > 0.05 | **Value Range**: 0 to 1

**Description**: Tests for autocorrelation across multiple lags in residuals (typically lags 1-5). Detects whether residuals are independent or show temporal dependencies.

**What it tests**: The null hypothesis that residuals are independently distributed (no autocorrelation).

**What it detects**: 
- Systematic trends across concentration range
- Periodic patterns
- Short-range dependencies
- Model inadequacy

**Interpretation**:
- **p > 0.05** → No significant autocorrelation detected ✓
- **p ≤ 0.05** → Autocorrelation present - Residuals not independent ✗

**Why it matters**:
- Independent residuals indicate model captures all systematic behavior
- Autocorrelation suggests missing effects (cooperativity, aggregation, etc.)
- Affects parameter uncertainty estimates

**Common causes of failure**:
- Wrong binding stoichiometry (e.g., 1:1 fit to 2:1 data)
- Missing equilibria in model
- Systematic experimental drift
- Temperature or solvent effects during titration

---

### Ramsey RESET Test (Model Misspecification)
**Output**: p-value | **Target**: p > 0.05 | **Value Range**: 0 to 1

**Description**: Tests whether the model functional form is adequate or if important nonlinear terms are missing. Uses powers of fitted values to detect omitted variables.

**What it tests**: The null hypothesis that the functional form is correctly specified.

**What it detects**: 
- Structural misspecification
- Omitted nonlinear terms
- Wrong functional form
- Need for more complex model

**Interpretation**:
- **p > 0.05** → No evidence of misspecification ✓
- **p ≤ 0.05** → Model functionally inadequate ✗

**Why it matters**:
- Catches cases where model type is wrong (not just parameter values)
- Indicates need to try different binding model
- Most direct test of "is this the right equation?"

**What to do if it fails**:
1. Try models with more equilibria (1:2, 2:1, multi)
2. Check for host/guest aggregation
3. Consider cooperative binding effects
4. Review experimental design (sufficient saturation?)

---

### Lag-1 Pearson Correlation (PC)
**Output**: Correlation coefficient | **Target**: |r| < 0.35 | **Value Range**: -1 to 1

**Description**: Measures linear correlation between consecutive residuals. Tests for first-order linear autocorrelation.

**What it detects**: 
- Linear trends in residuals
- Systematic drift
- Adjacent-point dependencies

**Interpretation**:
- **|r| < 0.35** → No strong linear autocorrelation ✓
- **|r| ≥ 0.35** → Linear trend present in residuals ✗
- **r > 0** → Positive correlation (errors tend to have same sign)
- **r < 0** → Negative correlation (errors alternate in sign)

**Why it matters**:
- Simplest test for sequential dependence
- Complements Ljung-Box test
- Easy to interpret and visualize

---

### Lag-1 Spearman Correlation (SC)
**Output**: Correlation coefficient | **Target**: |ρ| < 0.35 | **Value Range**: -1 to 1

**Description**: Measures monotonic (rank-order) correlation between consecutive residuals. Captures nonlinear but consistent trends that Pearson might miss.

**What it detects**: 
- Monotonic trends (consistent direction)
- Nonlinear patterns
- Rank-based dependencies

**Interpretation**:
- **|ρ| < 0.35** → No strong monotonic pattern ✓
- **|ρ| ≥ 0.35** → Monotonic trend detected ✗

**Why use both Pearson and Spearman?**
- Pearson detects linear patterns
- Spearman detects any monotonic pattern (linear or not)
- If Spearman fails but Pearson passes → Nonlinear autocorrelation present

---

### Rolling Window R² Analysis
**Output**: Average R² | **Target**: < 0.35 | **Value Range**: 0 to 1

**Description**: Computes R² for linear trends within sliding windows across residuals. High values indicate persistent local structure that the model doesn't capture.

**Method**:
1. Slide a window (typically 4-5 points) across residuals
2. Fit linear trend in each window
3. Calculate R² for each window
4. Average all window R² values

**What it detects**: 
- Local systematic trends
- Segmented patterns
- Regional model inadequacy
- Persistent structure

**Interpretation**:
- **< 0.35** → No persistent local patterns - Residuals appear random ✓
- **≥ 0.35** → Consistent local structure - Model inadequate ✗

**Why it matters**:
- Catches subtle patterns that other tests might miss
- Particularly sensitive to model inadequacy in specific concentration regions
- Helps identify if model works well overall but fails locally

---

## Optional Tests

Advanced diagnostics for detailed pattern detection, outlier identification, and sophisticated residual analysis. These provide additional insights but are less critical than core tests.

### Run Ratio (Sign Clustering)
**Output**: Ratio | **Target**: 0.65-1.35 (≈ 1.0) | **Value Range**: 0 to ~2.0

**Description**: Compares the number of sign changes in residuals to expected random behavior. Tests whether positive and negative residuals cluster together or alternate excessively.

**Method**:
1. Count "runs" - sequences of same-sign residuals
2. Compare to expected runs under randomness
3. Ratio = observed runs / expected runs

**What it detects**: 
- Sign clustering (too few runs)
- Excessive alternation (too many runs)
- Systematic over/under-prediction regions
- Oscillatory patterns

**Interpretation**:
- **0.65-1.35** → Normal randomness in sign changes ✓
- **< 0.65** → Too few runs - Residuals cluster by sign ✗
  - Suggests systematic under/over-prediction regions
  - Model may miss concentration-dependent effects
- **> 1.35** → Too many runs - Excessive alternation ✗
  - May indicate oscillatory pattern
  - Could suggest overparameterization

**Example**:
```
Residuals: [+, +, +, -, -, +, +, -, -]
Runs: 5 (sequences of same sign)
If expected runs ≈ 5, ratio ≈ 1.0 → Good
```

---

### Zero-Crossings (ZC)
**Output**: Count | **Target**: Similar to white noise | **Value Range**: 0 to n-1

**Description**: Counts how many times residuals cross zero (change sign). Compared to expected crossings in white noise.

**What it detects**: 
- Frequency of sign changes
- Random vs systematic behavior
- Alternating patterns

**Interpretation**:
- **Similar to white noise** → Random-like behavior ✓
- **Too few crossings** → Residuals cluster by sign ✗
- **Too many crossings** → Excessive alternation ✗

**Related to Run Ratio**: 
- Zero-crossings directly relate to number of runs
- Provides complementary perspective on sign clustering

---

### Cook's Distance (Outlier Detection)
**Output**: Maximum value | **Target**: < 1.0 | **Value Range**: 0 to ∞

**Description**: Identifies individual data points that exert excessive influence on the model fit. Measures how much fitted parameters change when each point is removed.

**Formula**:

$$D_i = \frac{(y_{\text{pred},i} - y_{\text{pred},-i})^2}{p \cdot \text{MSE}}$$

Where:
- $y_{\text{pred},i}$ = prediction with point i included
- $y_{\text{pred},-i}$ = prediction with point i excluded
- $p$ = number of parameters
- MSE = mean squared error

**What it detects**: 
- Influential outliers
- Leverage points
- Data points that disproportionately affect fit parameters
- Potentially problematic measurements

**Interpretation**:
- **< 0.5** → No concerning outliers
- **0.5-1.0** → Moderate influence points
- **> 1.0** → Problematic outliers present ✗

**What to do if Cook's D > 1.0**:
1. Identify the influential point(s)
2. Check for experimental errors (pipetting, temperature, etc.)
3. Consider removing outlier and refitting
4. Document any removed points

**Note**: High Cook's D doesn't always mean bad data - could be a valid extreme point.

---

### Breusch-Godfrey Test (Higher-Order Autocorrelation)
**Output**: p-value | **Target**: p > 0.05 | **Value Range**: 0 to 1

**Description**: Tests for higher-order serial correlation in residuals across multiple lags. More sophisticated than simple lag-1 tests, can detect complex patterns.

**What it tests**: The null hypothesis of no serial correlation up to a specified lag order.

**What it detects**: 
- Complex autocorrelation patterns
- Higher-order dependencies
- Lag-2, lag-3, etc. correlations
- Subtle serial correlation missed by simpler tests

**Interpretation**:
- **p > 0.05** → No evidence of serial correlation ✓
- **p ≤ 0.05** → Higher-order autocorrelation detected ✗

**Advantage over Ljung-Box**:
- More powerful for specific alternative hypotheses
- Can test specific lag orders
- Better suited for small sample sizes

---

## Diagnostic Table Output

BEAST presents these diagnostics in a structured table format for each model, organized by category:

```
=== Criteria ===
Metric          Value    Acceptable      Value Range        Interpretation
R²              0.9923   > 0.98          0 to 1            OK - No significant issues detected
RMSE            2.45     Low             0 to ∞            Lower indicates better fit
Weighted RMSE   0.019    Low             0 to ∞            Lower indicates better fit
AIC             -45.2    Low             −∞ to ∞           Used for model comparison
BIC             -42.1    Low             −∞ to ∞           More conservative than AIC

=== Core Tests ===
Metric          Value    Acceptable      Value Range        Interpretation
Shapiro-Wilk p  0.312    > 0.05          0 to 1            OK - No significant issues detected
Ljung-Box p     0.234    > 0.05          0 to 1            OK - No significant issues detected
RESET p         0.156    > 0.05          0 to 1            OK - No significant issues detected
Pearson corr    0.12     < 0.35          -1 to 1           OK - No significant issues detected
Spearman corr   0.09     < 0.35          -1 to 1           OK - No significant issues detected
Rolling R²      0.21     < 0.35          0 to 1            OK - No significant issues detected

=== Optional Tests ===
Metric          Value    Acceptable      Value Range        Interpretation
Run ratio       1.12     0.65 - 1.35     0 to ~2.0         OK - No significant issues detected
Zero-crossings  12       ~half of n      0 to n-1          OK - No significant issues detected
Cook's Distance 0.23     < 1.0           0 to ∞            OK - No significant issues detected
Breusch-Godfrey 0.187    > 0.05          0 to 1            OK - No significant issues detected
```

---

## Interpretation Guidelines

### Single Failed Test
**Likely cause**: Specific issue with data or model

**What to do**:
- **Failed Shapiro-Wilk** → Check for outliers, review data quality
- **Failed Ljung-Box** → Try more complex binding model
- **Failed RESET** → Wrong model type, try different stoichiometry
- **High Cook's D** → Identify and investigate influential points
- **Failed runs test** → Check for systematic bias in residuals

---

### Multiple Failed Tests
**Likely cause**: Fundamental model inadequacy or severe data quality issues

**What to do**:
1. **Check R²** - If < 0.95, model definitely wrong
2. **Try different binding models** - 1:2, 2:1, dimer, multi
3. **Review experimental protocol** - Temperature stability, mixing, equilibration time
4. **Check for competing equilibria** - Aggregation, decomposition
5. **Consider data quality** - Sufficient saturation? Enough points?

---

### Common Diagnostic Patterns

| Pattern | Likely Cause | Recommendation |
|---------|-------------|----------------|
| High R² but failed normality | Outlier(s) present | Check Cook's D, remove outliers |
| Low R² + failed RESET | Wrong binding model | Try 1:2, 2:1, or multi model |
| Failed autocorrelation tests | Missing equilibrium | Add complexity (dimer, 2:1) |
| All tests passed but high RMSE | High experimental noise | Accept if other fits similar |
| Failed Pearson but passed Spearman | Nonlinear autocorrelation | Consider nonlinear model terms |

---

## Best Practices for Model Selection

### Step-by-Step Approach

1. **Start with criteria**:
   - Ensure R² > 0.98
   - Check RMSE is reasonable for your system
   - Compare AIC/BIC across all models

2. **Evaluate core tests**:
   - All should ideally pass
   - If multiple fail, model is inadequate
   - Use to eliminate poor models

3. **Review optional tests**:
   - Provide additional confidence
   - Help identify specific issues
   - Useful for borderline cases

4. **Select best model**:
   - Lowest AIC/BIC
   - All or most tests passed
   - Physically meaningful parameters (K > 0, reasonable magnitudes)

### Model Comparison Example

```
Model           R²      AIC     Core Tests  Optional    Recommendation
                                Passed      Tests OK    
1:1 (HG)       0.972   -38.2   4/6        2/5         Poor - Low R², model inadequate
1:2 (HG+HG₂)   0.995   -48.5   6/6        4/5         Excellent - Best choice
2:1 (HG+H₂G)   0.993   -45.1   5/6        3/5         Good alternative
Dimer          0.988   -42.3   5/6        3/5         Acceptable but not best
Multi          0.996   -44.8   6/6        5/5         Excellent fit but complex
```

**Decision**: Choose **1:2 model** - Best AIC, all tests passed, simpler than multi-equilibrium.

---

## When Diagnostics Disagree

### AIC vs BIC Conflict
- **AIC prefers complex model, BIC prefers simple** → Common situation
- **Decision rule**: 
  - If ΔAIC < 2, use simpler model (BIC choice)
  - If ΔAIC > 4, use complex model (AIC choice)
  - Consider physical reasonableness

### Tests Passed but Low R²
- **Possible cause**: Genuinely poor fit due to experimental limitations
- **Decision**: Accept if ALL models show similar R²
- **Check**: Is saturation reached? Enough data points?

### High R² but Failed Tests
- **Possible cause**: Overfitting or outliers
- **Decision**: Don't rely on R² alone
- **Action**: Investigate failed tests, may need simpler model

---

## Implementation Notes

### Automated Execution
- All diagnostics run automatically for each model and dataset
- Results logged to console and saved in CSV files
- Failed tests flagged for easy identification

### Customization
- Use `--skip_tests` flag to disable optional diagnostics
- Speeds up processing for large batch analyses
- Core tests and criteria always computed

### Configuration
- Diagnostic thresholds configurable in `config.yaml`
- Default values based on statistical literature
- Can adjust for specific applications

### Output Files
Each analysis produces:
- **CSV file**: All diagnostic values for all models
- **Log file**: Detailed diagnostic tables and interpretations
- **Console output**: Summary table with pass/fail flags

---

## Statistical References

### Test Implementations

1. **Shapiro-Wilk Test**
   - Shapiro, S.S.; Wilk, M.B. (1965). *Biometrika* 52 (3–4): 591–611.
   
2. **Ljung-Box Test**
   - Ljung, G.M.; Box, G.E.P. (1978). *Biometrika* 65 (2): 297–303.

3. **Ramsey RESET Test**
   - Ramsey, J.B. (1969). *JRSS Series B* 31 (2): 350–371.

4. **Cook's Distance**
   - Cook, R.D. (1977). *Technometrics* 19 (1): 15–18.

5. **Breusch-Godfrey Test**
   - Breusch, T.S.; Pagan, A.R. (1980). *Econometrica* 48 (5): 1287–1294.

### Further Reading

- **Regression Diagnostics**: Belsley, D.A.; Kuh, E.; Welsch, R.E. (1980). *Regression Diagnostics*. Wiley.
- **Time Series Analysis**: Box, G.E.P.; Jenkins, G.M.; Reinsel, G.C. (2015). *Time Series Analysis*. Wiley.
- **Model Selection**: Burnham, K.P.; Anderson, D.R. (2002). *Model Selection and Multimodel Inference*. Springer.

---

## Related Pages

- [Binding Models and Theory](Binding-Models-and-Theory) - Understand model equations
- [Configuration Guide](Configuration-Guide) - Customize diagnostic thresholds
- [Input Format and File Structure](Input-Format-and-File-Structure) - Prepare quality data

---

[← Return to Wiki Home](Home)