# Configuration Guide

BEAST behavior can be customized through the `config.yaml` configuration file located in the `binding_analysis/` directory. This file controls fitting parameters, model-specific settings, diagnostic thresholds, and output preferences.

---

## Configuration File Location

**Default path**: `binding_analysis/config.yaml`

**Override with custom config**:
```bash
python binding_analysis/binding_analysis_tool.py --config /path/to/custom_config.yaml
```

---

## Configuration Structure

The configuration file is organized into four main sections:

1. **General Settings** - Global parameters for analysis
2. **Model Parameters** - Initial guesses and bounds for each binding model
3. **Diagnostic Thresholds** - Acceptance criteria for statistical tests
4. **Output Preferences** - Control what gets saved and displayed

---

## General Settings

```yaml
general:
  # Maximum function evaluations for curve fitting optimization
  maxfev: 100000
  
  # Enable advanced residual diagnostics (optional tests)
  advanced_residuals: true
  
  # Number of lags for autocorrelation tests
  lags: 5
  
  # Convergence tolerance for iterative solvers
  tolerance: 1.0e-6
  
  # Maximum iterations for iterative models (multi-equilibrium)
  max_iterations: 100000
```

### Parameter Descriptions

#### `maxfev` (Maximum Function Evaluations)
**Type**: Integer | **Default**: 100000 | **Range**: 10000 - 1000000

Maximum number of function evaluations allowed during curve fitting optimization. Higher values allow more thorough optimization but increase computation time.

**When to adjust**:
- **Increase** (200000+) if fits fail to converge or give unrealistic parameters
- **Decrease** (50000) for faster batch processing if convergence is already good
- Complex models (1:2, 2:1, multi) may benefit from higher values

#### `advanced_residuals`
**Type**: Boolean | **Default**: true

Enable or disable optional diagnostic tests (Run ratio, Spectral ratio, Zero-crossings, Cook's Distance, Breusch-Godfrey).

**When to disable**:
- Large batch analyses where speed is critical
- Core tests are sufficient for your application
- Preliminary screening of many datasets

**Note**: Core tests and criteria are always computed.

#### `lags`
**Type**: Integer | **Default**: 5 | **Range**: 1 - 10

Number of lag terms to include in autocorrelation tests (Ljung-Box, Breusch-Godfrey).

**When to adjust**:
- **Increase** (8-10) for datasets with >50 points or suspected long-range patterns
- **Decrease** (3) for small datasets (<15 points) to avoid overfitting tests
- Typical recommendation: min(5, n/3) where n = number of data points

#### `tolerance`
**Type**: Float | **Default**: 1.0e-6 | **Range**: 1e-8 - 1e-4

Convergence tolerance for iterative numerical solvers (used in multi-equilibrium model).

**When to adjust**:
- **Tighter** (1e-8) for high-precision requirements
- **Looser** (1e-5) if convergence issues occur or speed is critical
- Should match expected experimental precision

#### `max_iterations`
**Type**: Integer | **Default**: 100000 | **Range**: 10000 - 1000000

Maximum iterations for iterative solvers in complex models (multi-equilibrium system).

**When to adjust**:
- Rarely needs changing - most systems converge in <100 iterations
- Increase only if seeing "max iterations reached" warnings
- Very high values (>500000) may indicate fundamental convergence problems

---

## Model Parameters

Each binding model has configurable initial guesses and parameter bounds. The structure is:

```yaml
models:
  model_name:
    initial_guess: [param1, param2, ...]
    bounds:
      lower: [lower1, lower2, ...]
      upper: [upper1, upper2, ...]
```

### 1:1 Binding Model (HG)

```yaml
models:
  "1:1 (HG)":
    initial_guess: [1000.0, 10.0]  # [K_HG, d_inf]
    bounds:
      lower: [0.0, -1000.0]        # K_HG ≥ 0, d_inf unbounded
      upper: [1.0e10, 1000.0]
```

**Parameters**:
1. **K_HG** - Association constant (M⁻¹)
   - Initial: 1000 M⁻¹ (moderate binding)
   - Range: 0 to 10¹⁰ M⁻¹
   - Adjust initial guess based on expected affinity

2. **d_inf** - Limiting chemical shift (Hz or ppm)
   - Initial: 10 Hz (typical aromatic shift)
   - Range: -1000 to +1000 Hz
   - Adjust based on observed maximum Δδ in data

**When to adjust**:
- High affinity systems (K > 10⁶): Start with `[1.0e6, 20.0]`
- Weak binding (K < 100): Start with `[50.0, 5.0]`
- Large chemical shift changes: Increase d_inf bounds

---

### 1:2 Binding Model (HG + HG₂)

```yaml
models:
  "1:2 (HG + HG₂)":
    initial_guess: [1000.0, 500.0, 15.0, 25.0]  # [K_HG, K_HG2, d_HG, d_HG2]
    bounds:
      lower: [0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0, 1000.0]
```

**Parameters**:
1. **K_HG** - First binding constant (M⁻¹)
   - Initial: 1000 M⁻¹
   
2. **K_HG2** - Second binding constant (M⁻¹)
   - Initial: 500 M⁻¹ (negative cooperativity)
   - For positive cooperativity, try 2000 M⁻¹

3. **d_HG** - Chemical shift of singly-bound guest
   - Initial: 15 Hz
   
4. **d_HG2** - Chemical shift of doubly-bound guest
   - Initial: 25 Hz
   - Should be > d_HG if sequential binding increases shift

**Cooperativity guidance**:
- **Negative**: Set K_HG2 < K_HG (e.g., `[1000, 500, ...]`)
- **Positive**: Set K_HG2 > K_HG (e.g., `[1000, 2000, ...]`)
- **Non-cooperative**: Set K_HG2 ≈ K_HG (e.g., `[1000, 1000, ...]`)

---

### 2:1 Binding Model (HG + H₂G)

```yaml
models:
  "2:1 (HG + H₂G)":
    initial_guess: [1000.0, 500.0, 15.0, 25.0]  # [K_HG, K_H2G, d_HG, d_H2G]
    bounds:
      lower: [0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0, 1000.0]
```

**Parameters**:
1. **K_HG** - First host binding constant (M⁻¹)
2. **K_H2G** - Second host binding constant (M⁻¹)
3. **d_HG** - Chemical shift in HG complex
4. **d_H2G** - Chemical shift in H₂G complex

**Notes**:
- Similar to 1:2 model but with reversed roles
- d_H2G often larger than d_HG due to enhanced binding environment
- Adjust initial guess based on expected sandwich complex stability

---

### Host Dimerization Model (HG + H₂)

```yaml
models:
  "Dimer (HG + H₂)":
    initial_guess: [1000.0, 100.0, 15.0]  # [K_HG, K_H2, d_HG]
    bounds:
      lower: [0.0, 0.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0]
```

**Parameters**:
1. **K_HG** - Host-guest binding constant (M⁻¹)
   - Initial: 1000 M⁻¹
   
2. **K_H2** - Host dimerization constant (M⁻¹)
   - Initial: 100 M⁻¹ (weaker than H-G binding)
   - Increase if host is known to aggregate strongly

3. **d_HG** - Chemical shift of bound guest
   - Initial: 15 Hz

**When to adjust**:
- Strongly aggregating hosts: Increase K_H2 initial guess to 1000-5000 M⁻¹
- Hosts with π-π stacking: Try `[1000.0, 2000.0, 15.0]`
- If dimerization dominates: Increase K_H2 bounds

---

### Multi-Equilibrium Model (HG + H₂ + H₂G)

```yaml
models:
  "Multi (H₂G + HG + H₂)":
    initial_guess: [1000.0, 100.0, 500.0, 15.0, 25.0]  # [K_HG, K_H2, K_H2G, d_HG, d_H2G]
    bounds:
      lower: [0.0, 0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1.0e10, 1000.0, 1000.0]
```

**Parameters**:
1. **K_HG** - Host-guest binding constant (M⁻¹)
2. **K_H2** - Host dimerization constant (M⁻¹)
3. **K_H2G** - Second host binding to HG (M⁻¹)
4. **d_HG** - Chemical shift in HG complex
5. **d_H2G** - Chemical shift in H₂G complex

**Notes**:
- Most complex model with 5 parameters
- Requires excellent data quality and coverage
- Initial guesses critical for convergence
- Consider results from simpler models to inform guesses

**Strategy for setting initial guess**:
1. Fit 1:1 model first → Use K_HG estimate
2. Fit dimer model → Use K_H2 estimate
3. Fit 2:1 model → Use K_H2G estimate
4. Combine estimates for multi-equilibrium initial guess

---

## Diagnostic Thresholds

Configure acceptance criteria for statistical tests. Tests compare against these thresholds to determine pass/fail status.

```yaml
diagnostics:
  # Goodness-of-fit criteria
  r_squared_threshold: 0.98
  
  # Normality test (Shapiro-Wilk)
  shapiro_p_threshold: 0.05
  
  # Autocorrelation tests
  ljung_box_p_threshold: 0.05
  breusch_godfrey_p_threshold: 0.05
  
  # Model specification test
  reset_p_threshold: 0.05
  
  # Correlation thresholds
  pearson_threshold: 0.35
  spearman_threshold: 0.35
  rolling_r2_threshold: 0.35
  
  # Pattern detection
  run_ratio_lower: 0.65
  run_ratio_upper: 1.35
  spectral_ratio_threshold: 0.3
  
  # Outlier detection
  cooks_distance_threshold: 1.0
```

### Threshold Descriptions

#### `r_squared_threshold`
**Default**: 0.98 | **Range**: 0.90 - 0.99

Minimum R² value for acceptable fit quality. Models with R² below this are flagged.

**When to adjust**:
- **Lower** (0.95) for noisy data or preliminary screening
- **Higher** (0.99) for high-quality data or final analysis
- Never set below 0.90 - indicates fundamental model inadequacy

#### `shapiro_p_threshold`
**Default**: 0.05 | **Range**: 0.01 - 0.10

Significance level for Shapiro-Wilk normality test. Lower values make test more stringent.

**When to adjust**:
- **Lower** (0.01) for stricter normality requirement
- **Higher** (0.10) for more tolerance (not recommended)
- Standard practice: Keep at 0.05

#### `ljung_box_p_threshold` and `breusch_godfrey_p_threshold`
**Default**: 0.05 | **Range**: 0.01 - 0.10

Significance levels for autocorrelation tests.

**When to adjust**:
- Generally keep at 0.05 (standard statistical practice)
- Lower values increase Type I error risk (false negatives)
- Higher values increase Type II error risk (false positives)

#### `reset_p_threshold`
**Default**: 0.05 | **Range**: 0.01 - 0.10

Significance level for Ramsey RESET test of model specification.

**When to adjust**:
- Keep at 0.05 for standard use
- Failed RESET test strongly indicates wrong model - threshold change rarely appropriate

#### Correlation Thresholds
**Defaults**: 0.35 for all | **Range**: 0.20 - 0.50

Maximum acceptable correlation between consecutive residuals.

**When to adjust**:
- **Lower** (0.25) for stricter independence requirement
- **Higher** (0.45) for more tolerance with noisy data
- Pearson and Spearman should typically use same threshold

#### `run_ratio_lower` and `run_ratio_upper`
**Defaults**: 0.65 - 1.35 | **Range**: 0.50 - 1.50

Acceptable range for runs test ratio (observed/expected runs).

**When to adjust**:
- **Wider** (0.50 - 1.50) for more tolerance
- **Narrower** (0.70 - 1.30) for stricter randomness requirement
- Should be symmetric around 1.0

#### `spectral_ratio_threshold`
**Default**: 0.3 | **Range**: 0.2 - 0.5

Maximum acceptable spectral ratio (dominant frequency power / total power).

**When to adjust**:
- **Lower** (0.2) for stricter white noise requirement
- **Higher** (0.4) for tolerance of weak patterns
- Very sensitive test - consider carefully before changing

#### `cooks_distance_threshold`
**Default**: 1.0 | **Range**: 0.5 - 2.0

Maximum acceptable Cook's Distance for any single point.

**When to adjust**:
- **Lower** (0.5) to flag moderately influential points
- **Higher** (1.5-2.0) to only flag extreme outliers
- Standard statistical practice: 1.0

---

## Output Preferences

Control what gets saved and displayed during analysis.

```yaml
output:
  # Save individual model result CSV files
  save_individual_results: true
  
  # Save combined results CSV (all models together)
  save_combined_results: true
  
  # Save diagnostic plots
  save_plots: true
  
  # Include normalized residuals in plots
  plot_normalized_residuals: true
  
  # Logging level: DEBUG, INFO, WARNING, ERROR
  log_level: INFO
  
  # Save detailed log file
  save_log_file: true
```

### Output Options

#### `save_individual_results`
**Default**: true

Save separate CSV file for each input dataset containing all model fits.

**File format**: `{input_name}_results.csv`

**Contains**:
- Fitted parameters for each model
- Standard errors
- All diagnostic metrics
- Residuals

#### `save_combined_results`
**Default**: true

Save aggregate CSV with all models compared for each dataset.

**File format**: `{input_name}_combined.csv`

**Contains**:
- Best model ranking by AIC/BIC
- Summary statistics for each model
- Pass/fail flags for diagnostic tests

#### `save_plots`
**Default**: true

Generate and save visualization plots.

**File format**: `{input_name}_plot.png`

**Contains**:
- Experimental data points
- Fitted curves for all models
- Residual plots (raw and normalized)
- Color-coded by model

#### `plot_normalized_residuals`
**Default**: true

Include normalized residual subplot in plots.

**When to disable**:
- Only interested in raw residuals
- Simplify plots for publications
- Use `--no_normalized` flag as alternative

#### `log_level`
**Options**: DEBUG, INFO, WARNING, ERROR | **Default**: INFO

Control verbosity of console output and log file.

**Levels**:
- **DEBUG**: Very detailed, every calculation step
- **INFO**: Standard operation messages (recommended)
- **WARNING**: Only warnings and errors
- **ERROR**: Only errors

**When to adjust**:
- **DEBUG**: Troubleshooting convergence issues or unexpected results
- **WARNING**: Batch processing, only see problems
- Never use ERROR unless intentionally suppressing all output

#### `save_log_file`
**Default**: true

Save comprehensive log file to `results/log.txt`.

**Contains**:
- Timestamp for analysis
- All console output
- Detailed diagnostic tables
- Parameter estimates and uncertainties
- Warnings and errors

**When to disable**:
- Disk space concerns with very large batch analyses
- Temporary testing runs
- Not recommended for production use

---

## Advanced Configuration

### Custom Model Definitions

Advanced users can add custom binding models by modifying `models.py` and adding corresponding entries to `config.yaml`.

**Example custom model entry**:
```yaml
models:
  "Custom 3:2":
    initial_guess: [1000.0, 500.0, 200.0, 15.0, 20.0, 30.0]
    bounds:
      lower: [0.0, 0.0, 0.0, -1000.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1.0e10, 1000.0, 1000.0, 1000.0]
```

See [Binding Models and Theory](Binding-Models-and-Theory) for model equations and [Contributing](#) for adding new models.

---

## Configuration Best Practices

### Starting a New Project

1. **Use default config** for initial exploration
2. **Examine first results** to understand system behavior
3. **Adjust initial guesses** based on preliminary fits
4. **Refine thresholds** only if needed for specific application

### Troubleshooting Poor Fits

1. **Increase `maxfev`** (try 200000)
2. **Adjust initial guesses** closer to expected values
3. **Check data quality** (sufficient saturation? outliers?)
4. **Try different models** (may be wrong stoichiometry)
5. **Widen bounds** if parameters hitting limits

### Optimizing for Speed

1. **Disable advanced diagnostics**: `advanced_residuals: false`
2. **Reduce `maxfev`**: Try 50000
3. **Use CLI flag**: `--skip_tests`
4. **Lower `max_iterations`**: Try 50000

### Publication-Quality Analysis

1. **Enable all diagnostics**: `advanced_residuals: true`
2. **High `maxfev`**: 200000
3. **Tight tolerances**: `tolerance: 1.0e-8`
4. **Save all outputs**: All save options true
5. **Log level INFO**: Comprehensive documentation

---

## Configuration Validation

BEAST validates the configuration file on startup and will:
- **Warn** if parameters seem unusual (e.g., very low bounds)
- **Error** if required fields are missing
- **Use defaults** if optional fields are absent

**Check your config**:
```bash
python binding_analysis/binding_analysis_tool.py --config my_config.yaml --validate-only
```

---

## Example Configurations

### High-Affinity Systems (K > 10⁶ M⁻¹)

```yaml
models:
  "1:1 (HG)":
    initial_guess: [5.0e6, 50.0]  # High K, large shift
    bounds:
      lower: [1.0e5, -1000.0]     # Don't allow very weak binding
      upper: [1.0e10, 1000.0]

general:
  maxfev: 200000  # May need more evaluations
  tolerance: 1.0e-8  # Tighter convergence
```

### Weak Binding Systems (K < 500 M⁻¹)

```yaml
models:
  "1:1 (HG)":
    initial_guess: [100.0, 5.0]  # Low K, small shift
    bounds:
      lower: [1.0, -1000.0]      # Allow very weak binding
      upper: [10000.0, 1000.0]   # Upper limit not too high

diagnostics:
  r_squared_threshold: 0.95  # More tolerant for weak binding
```

### Complex Multi-Equilibrium Systems

```yaml
models:
  "Multi (H₂G + HG + H₂)":
    initial_guess: [2000.0, 500.0, 1000.0, 20.0, 35.0]  # Refined guesses
    bounds:
      lower: [100.0, 10.0, 100.0, -1000.0, -1000.0]     # Tighter lower bounds
      upper: [1.0e8, 1.0e7, 1.0e8, 1000.0, 1000.0]      # Reasonable upper limits

general:
  maxfev: 500000  # Complex model needs more evaluations
  max_iterations: 200000  # Higher iteration limit
  tolerance: 1.0e-7  # Good balance

diagnostics:
  r_squared_threshold: 0.99  # Demand excellent fit for complex model
```

### Fast Batch Screening

```yaml
general:
  maxfev: 50000
  advanced_residuals: false  # Skip optional tests
  max_iterations: 50000

output:
  save_individual_results: false  # Only save combined
  save_plots: false  # No plots for speed
  log_level: WARNING  # Minimal output
```

---

## Configuration File Template

Complete template with all options:

```yaml
# BEAST Configuration File
# Complete template with all available options

general:
  maxfev: 100000
  advanced_residuals: true
  lags: 5
  tolerance: 1.0e-6
  max_iterations: 100000

models:
  "1:1 (HG)":
    initial_guess: [1000.0, 10.0]
    bounds:
      lower: [0.0, -1000.0]
      upper: [1.0e10, 1000.0]
  
  "1:2 (HG + HG₂)":
    initial_guess: [1000.0, 500.0, 15.0, 25.0]
    bounds:
      lower: [0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0, 1000.0]
  
  "2:1 (HG + H₂G)":
    initial_guess: [1000.0, 500.0, 15.0, 25.0]
    bounds:
      lower: [0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0, 1000.0]
  
  "Dimer (HG + H₂)":
    initial_guess: [1000.0, 100.0, 15.0]
    bounds:
      lower: [0.0, 0.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1000.0]
  
  "Multi (H₂G + HG + H₂)":
    initial_guess: [1000.0, 100.0, 500.0, 15.0, 25.0]
    bounds:
      lower: [0.0, 0.0, 0.0, -1000.0, -1000.0]
      upper: [1.0e10, 1.0e10, 1.0e10, 1000.0, 1000.0]

diagnostics:
  r_squared_threshold: 0.98
  shapiro_p_threshold: 0.05
  ljung_box_p_threshold: 0.05
  breusch_godfrey_p_threshold: 0.05
  reset_p_threshold: 0.05
  pearson_threshold: 0.35
  spearman_threshold: 0.35
  rolling_r2_threshold: 0.35
  run_ratio_lower: 0.65
  run_ratio_upper: 1.35
  spectral_ratio_threshold: 0.3
  cooks_distance_threshold: 1.0

output:
  save_individual_results: true
  save_combined_results: true
  save_plots: true
  plot_normalized_residuals: true
  log_level: INFO
  save_log_file: true
```

---

## Related Pages

- [CLI Usage and Flags](CLI_Usage_and_Flags) - Command-line options
- [Binding Models and Theory](Binding_Models_and_Theory) - Understand parameter meanings
- [Fit Diagnostics](Fit_Diagnostics) - Diagnostic threshold interpretation

---

[← Return to Wiki Home](Home)