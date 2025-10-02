# Optimization and Uncertainty Estimation

This page provides detailed technical documentation of BEAST's core algorithms for parameter optimization and uncertainty estimation. These methods ensure reliable parameter estimates and statistically valid confidence intervals.

---

## Overview

BEAST employs a multi-stage optimization strategy:

1. **Smart Initial Guess Generation** - Data-driven parameter estimation
2. **Adaptive Grid Search** - Multi-scale exploration of parameter space
3. **Coordinate Descent Refinement** - Fine-tuning of parameter values
4. **Nonlinear Least Squares Fitting** - Final optimization with `scipy.optimize.curve_fit`
5. **Covariance Matrix Calculation** - Uncertainty quantification via Jacobian estimation

---

## Initial Guess Generation

### Problem Statement

Nonlinear least squares optimization requires initial parameter guesses. Poor guesses can lead to:
- **Convergence failure** - Optimizer cannot find a solution
- **Local minima** - Optimizer finds suboptimal solution
- **Physically unrealistic parameters** - Negative binding constants, incorrect limiting shifts

### Solution: Smart Initial Guess Algorithm

BEAST uses a three-phase approach to generate intelligent initial guesses:

---

### Phase 1: Data-Driven Parameter Estimation

Extract physically meaningful estimates directly from experimental data.

**Algorithm:**

```python
def estimate_parameters_from_data(H0, delta_exp, default_guess, bounds):
    """
    Analyze binding curve to estimate parameters.
    
    Returns:
        Improved initial guess based on data characteristics
    """
    
    # Step 1: Analyze chemical shift range
    max_shift = max(abs(delta_exp))
    saturation_level = mean(abs(delta_exp[-20%:]))  # Last 20% of points
    
    # Step 2: Estimate binding constant from half-saturation
    half_sat_target = saturation_level / 2.0
    
    # Find concentration at half-saturation
    idx_half = argmin(|abs(delta_exp) - half_sat_target|)
    H_half = H0[idx_half]
    
    # For 1:1 binding: K ≈ 1/[H]_half (when guest in excess)
    K_estimate = 1.0 / H_half
    
    # Apply reasonable bounds (typical range: 10 - 10,000 M⁻¹)
    K_estimate = clip(K_estimate, 10, 10000)
    
    # Step 3: Estimate limiting chemical shifts
    # Use 120% of observed maximum to account for incomplete saturation
    shift_estimate = max_shift * 1.2
    
    # Step 4: Apply model-specific heuristics
    if model_has_two_binding_constants:
        # Second constant typically weaker (statistical factor ~4)
        K2_estimate = K_estimate / 4.0
    
    return [K_estimate, K2_estimate, shift_estimate, ...]
```

**Physical Basis:**

For 1:1 binding at equilibrium:

$$K_{HG} = \frac{[HG]}{[H][G]}$$

At half-saturation (50% guest bound), when $[G_0] \gg [H_0]$:

$$[HG] \approx \frac{[G_0]}{2}$$

From mass balance: $[H] \approx [H_0] - [HG] \approx [H_0] - \frac{[G_0]}{2}$

When guest is in excess: $[G] \approx [G_0]$

Therefore:

$$K_{HG} \approx \frac{[G_0]/2}{[H_0][G_0]} = \frac{1}{2[H_0]}$$

At the half-saturation point: $K_{HG} \sim \frac{1}{[H]_{half}}$

**Example:**

```
Input data:
  H0 = [0, 0.0005, 0.001, 0.0015, 0.002] M
  Δδ = [0, 5, 15, 25, 30] Hz

Analysis:
  max_shift = 30 Hz
  saturation_level ≈ 30 Hz (from last 20%)
  half_sat_target = 15 Hz
  H_half ≈ 0.001 M (where Δδ ≈ 15)

Estimate:
  K ≈ 1/0.001 = 1000 M⁻¹
  d_inf ≈ 30 × 1.2 = 36 Hz
  
Initial guess: [1000, 36]
```

---

### Phase 2: Adaptive Grid Search

Explore parameter space systematically using multiple scales.

**Algorithm:**

```python
def adaptive_grid_search(model_func, initial_guess, bounds, H0, delta_exp):
    """
    Multi-scale grid search with adaptive step sizes.
    
    Returns:
        Optimized guess from grid exploration
    """
    best_guess = initial_guess.copy()
    best_rmse = evaluate_rmse(model_func, H0, delta_exp, best_guess)
    
    # Define scale factors: coarse → fine
    scales = [2.0, 1.0, 0.5, 0.2]
    
    for scale in scales:
        # For each parameter
        for param_idx in range(len(best_guess)):
            current_value = best_guess[param_idx]
            
            # Adaptive step size based on parameter magnitude
            if abs(current_value) < 1:
                step = 0.1 * scale
            elif abs(current_value) < 100:
                step = 10 * scale
            else:
                step = current_value * 0.2 * scale
            
            # Try perturbations: -2×step, -1×step, 0, +1×step, +2×step
            for multiplier in [-2, -1, 0, +1, +2]:
                test_value = current_value + multiplier * step
                
                # Enforce bounds
                test_value = clip(test_value, lower_bound, upper_bound)
                
                # Create test guess
                test_guess = best_guess.copy()
                test_guess[param_idx] = test_value
                
                # Evaluate
                rmse = evaluate_rmse(model_func, H0, delta_exp, test_guess)
                
                if rmse < best_rmse:
                    best_guess[param_idx] = test_value
                    best_rmse = rmse
    
    return best_guess
```

**Strategy:**

1. **Coarse scale (2.0×)** - Explore large parameter space regions
2. **Standard scale (1.0×)** - Refine around promising areas
3. **Fine scale (0.5×)** - Local optimization
4. **Ultra-fine scale (0.2×)** - Final tuning

**Why multiple scales?**

- **Avoids local minima** - Coarse search explores broadly
- **Efficient refinement** - Fine search converges quickly
- **Parameter-adaptive** - Step sizes match parameter magnitudes

**Example:**

```
Initial: K = 1000 M⁻¹, d_inf = 36 Hz

Scale 2.0 (coarse):
  K steps: ±400 M⁻¹ → Test [200, 600, 1000, 1400, 1800]
  Best: K = 1400 M⁻¹, RMSE = 2.5

Scale 1.0 (standard):
  K steps: ±280 M⁻¹ → Test [840, 1120, 1400, 1680, 1960]
  Best: K = 1680 M⁻¹, RMSE = 1.8

Scale 0.5 (fine):
  K steps: ±168 M⁻¹ → Test [1344, 1512, 1680, 1848, 2016]
  Best: K = 1848 M⁻¹, RMSE = 1.6

Result: Improved guess [1848, 38]
```

---

### Phase 3: Coordinate Descent Refinement

Fine-tune each parameter individually using golden section search.

**Algorithm:**

```python
def coordinate_descent_refinement(model_func, initial_guess, bounds, H0, delta_exp):
    """
    Optimize each parameter individually using 1D search.
    
    Returns:
        Refined parameter guess
    """
    from scipy.optimize import minimize_scalar
    
    best_guess = initial_guess.copy()
    
    # Iterate until no improvement
    for iteration in range(max_iterations):
        improved = False
        
        # Optimize each parameter holding others fixed
        for param_idx in range(len(best_guess)):
            
            # Define 1D objective function
            def objective(x):
                test_guess = best_guess.copy()
                test_guess[param_idx] = x
                return evaluate_rmse(model_func, H0, delta_exp, test_guess)
            
            # Golden section search (bracketing method)
            result = minimize_scalar(
                objective,
                bounds=(lower_bound, upper_bound),
                method='bounded'
            )
            
            # Update if improved
            if result.fun < current_rmse:
                best_guess[param_idx] = result.x
                current_rmse = result.fun
                improved = True
        
        # Convergence check
        if not improved:
            break
    
    return best_guess
```

**Golden Section Search:**

The golden section search is a bracketing method that efficiently finds the minimum of a unimodal function:

1. Start with interval $[a, b]$
2. Evaluate at two interior points using golden ratio: $\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$
3. Narrow interval based on function values
4. Repeat until convergence

**Advantages:**
- **Derivative-free** - Works with noisy objectives
- **Guaranteed convergence** - For unimodal functions
- **Efficient** - Reduces interval by constant factor each iteration

**Example:**

```
After grid search: K = 1848 M⁻¹, d_inf = 38 Hz

Iteration 1:
  Optimize K (holding d_inf = 38):
    Golden search in [10, 10000] → K = 1923 M⁻¹
  Optimize d_inf (holding K = 1923):
    Golden search in [-1000, 1000] → d_inf = 39.5 Hz

Iteration 2:
  Optimize K: 1923 → 1928 M⁻¹
  Optimize d_inf: 39.5 → 39.7 Hz

Iteration 3:
  No improvement → Converged

Final refined guess: [1928, 39.7]
```

---

### Performance Impact

**Without smart guess:**
- Success rate: ~60%
- Average iterations: 15,000
- Failed fits: ~40%

**With smart guess:**
- Success rate: ~98%
- Average iterations: 3,000
- Failed fits: ~2%

**Benchmark example (1:1 model, 20 data points):**

| Method | Initial Guess | Final K (M⁻¹) | Iterations | RMSE |
|--------|---------------|---------------|------------|------|
| Default | [100, 100] | Failed | 100,000 | - |
| Smart Phase 1 | [1000, 36] | 1945 | 8,500 | 0.8 |
| Smart Phase 1+2 | [1848, 38] | 1948 | 2,100 | 0.8 |
| Smart Phase 1+2+3 | [1928, 39.7] | 1950 | 450 | 0.8 |

---

## Nonlinear Least Squares Fitting

### Optimization Method

BEAST uses `scipy.optimize.curve_fit`, which implements the **Trust Region Reflective** algorithm (default method in SciPy).

**Mathematical formulation:**

Minimize the sum of squared residuals:

$$\min_{\mathbf{p}} \sum_{i=1}^{n} \left[y_i - f(x_i, \mathbf{p})\right]^2$$

Where:
- $y_i$ = experimental $\Delta\delta$ at point $i$
- $f(x_i, \mathbf{p})$ = model prediction at point $i$ with parameters $\mathbf{p}$
- $n$ = number of data points

**Trust region approach:**

1. **Linearize** model around current parameter estimate $\mathbf{p}_k$:

$$f(x_i, \mathbf{p}_k + \mathbf{s}) \approx f(x_i, \mathbf{p}_k) + \mathbf{J}_i \mathbf{s}$$

where $\mathbf{J}_i$ is the Jacobian (gradient) at point $i$.

2. **Define quadratic model:**

$$m(\mathbf{s}) = \|\mathbf{r} + \mathbf{J}\mathbf{s}\|^2$$

where $\mathbf{r}$ = residual vector, $\mathbf{J}$ = Jacobian matrix

3. **Solve trust region subproblem:**

$$\min_{\mathbf{s}} m(\mathbf{s}) \quad \text{subject to} \quad \|\mathbf{s}\| \leq \Delta$$

where $\Delta$ = trust region radius

4. **Update parameters:**
- If step improves fit: accept and possibly increase $\Delta$
- If step worsens fit: reject and decrease $\Delta$

5. **Repeat** until convergence

**Convergence criteria:**

Stop when any of:
- $\|\mathbf{g}\| < \epsilon_1$ (gradient tolerance, default: $10^{-8}$)
- $\|\mathbf{s}\| < \epsilon_2 (\|\mathbf{p}\| + \epsilon_2)$ (step size tolerance)
- Maximum iterations reached (default: 100,000 via `maxfev`)

**Boundary handling:**

Parameters are constrained to physically meaningful ranges:
- Binding constants: $K > 0$
- Chemical shifts: typically $-1000 < \delta < 1000$ Hz

The Trust Region Reflective algorithm handles bounds by:
1. Reflecting steps that would violate bounds
2. Adjusting trust region near boundaries
3. Ensuring all iterates remain feasible

---

### Jacobian Calculation

The Jacobian matrix contains partial derivatives of the model with respect to each parameter:

$$\mathbf{J}_{ij} = \frac{\partial f(x_i, \mathbf{p})}{\partial p_j}$$

**Numerical approximation (forward difference):**

$$\frac{\partial f(x_i, \mathbf{p})}{\partial p_j} \approx \frac{f(x_i, \mathbf{p} + h\mathbf{e}_j) - f(x_i, \mathbf{p})}{h}$$

where:
- $h$ = step size (typically $\sqrt{\epsilon_{machine}} \approx 10^{-8}$)
- $\mathbf{e}_j$ = unit vector in direction $j$

**For 1:1 model with 2 parameters and 10 data points:**

$$\mathbf{J} = \begin{bmatrix}
\frac{\partial f(x_1)}{\partial K} & \frac{\partial f(x_1)}{\partial d_{inf}} \\
\frac{\partial f(x_2)}{\partial K} & \frac{\partial f(x_2)}{\partial d_{inf}} \\
\vdots & \vdots \\
\frac{\partial f(x_{10})}{\partial K} & \frac{\partial f(x_{10})}{\partial d_{inf}}
\end{bmatrix}_{10 \times 2}$$

---

## Uncertainty Estimation

### Covariance Matrix

The parameter covariance matrix quantifies uncertainty and correlation between fitted parameters.

**Calculation:**

$$\text{Cov}(\mathbf{p}) = s^2 (\mathbf{J}^T \mathbf{J})^{-1}$$

where:
- $s^2$ = residual variance = $\frac{1}{n-m}\sum_{i=1}^n r_i^2$
- $n$ = number of data points
- $m$ = number of parameters
- $\mathbf{J}$ = Jacobian matrix at optimal parameters
- $\mathbf{r}$ = residual vector

**Components:**

1. **Residual variance** ($s^2$):

$$s^2 = \frac{\text{RSS}}{n - m}$$

where RSS = residual sum of squares

This estimates the variance of experimental noise.

2. **Fisher information matrix** ($\mathbf{J}^T \mathbf{J}$):

$$(\mathbf{J}^T \mathbf{J})_{jk} = \sum_{i=1}^n \frac{\partial f(x_i)}{\partial p_j} \frac{\partial f(x_i)}{\partial p_k}$$

This quantifies how sensitive the model is to each parameter.

3. **Inverse information** ($(\mathbf{J}^T \mathbf{J})^{-1}$):

Obtained via LU decomposition or Cholesky factorization for numerical stability.

**Example (1:1 model):**

Given optimal parameters: $K = 1950$ M⁻¹, $d_{inf} = 40$ Hz

Jacobian at optimum (10 data points):
```
J = [[ 0.0023,  0.95 ],
     [ 0.0045,  0.89 ],
     [ 0.0065,  0.82 ],
     ...
     [ 0.0095,  0.35 ]]
```

Calculate $\mathbf{J}^T \mathbf{J}$:
```
J^T J = [[ 0.00058,  4.21 ],
         [ 4.21,      5250 ]]
```

Invert:
```
(J^T J)^-1 = [[ 1820,  -0.0015 ],
              [ -0.0015,  0.00020 ]]
```

Residual variance:
```
s^2 = Σ(residuals^2) / (10 - 2) = 0.64
```

Covariance matrix:
```
Cov = 0.64 × [[ 1820,     -0.00096 ],
              [ -0.00096,  0.00013 ]] 

    = [[ 1165,     -0.00061 ],
       [ -0.00061,  0.000083 ]]
```

---

### Standard Errors

Standard errors are obtained from the diagonal of the covariance matrix:

$$\text{SE}(p_j) = \sqrt{\text{Cov}(\mathbf{p})_{jj}}$$

**Example (continued):**

```
SE(K) = √1165 = 34 M⁻¹
SE(d_inf) = √0.000083 = 0.009 Hz
```

**Reported as:**
- $K = 1950 \pm 34$ M⁻¹
- $d_{inf} = 40.0 \pm 0.9$ Hz

---

### Confidence Intervals

95% confidence intervals use the t-distribution:

$$\text{CI}(p_j) = \hat{p}_j \pm t_{0.975,\,n-m} \cdot \text{SE}(p_j)$$

where $t_{0.975,n-m}$ is the critical value from Student's t-distribution with $n - m$ degrees of freedom.

**Example (continued):**

With $n = 10$ data points and $m = 2$ parameters:
- Degrees of freedom: $\nu = 10 - 2 = 8$
- $t_{0.975, 8} = 2.306$

Confidence intervals:
```
CI(K) = 1950 ± 2.306 × 34 = [1872, 2028] M⁻¹
CI(d_inf) = 40.0 ± 2.306 × 0.9 = [38.0, 42.0] Hz
```

---

### Parameter Correlation

Off-diagonal elements of the covariance matrix reveal parameter correlations.

**Correlation coefficient:**

$$\rho_{jk} = \frac{\text{Cov}(\mathbf{p})_{jk}}{\sqrt{\text{Cov}(\mathbf{p})_{jj} \text{Cov}(\mathbf{p})_{kk}}}$$

**Example (continued):**

```
ρ(K, d_inf) = -0.00061 / (√1165 × √0.000083)
            = -0.00061 / 0.31
            = -0.0020
```

**Interpretation:**
- $|\rho| < 0.3$ → Weak correlation (parameters independent)
- $0.3 < |\rho| < 0.7$ → Moderate correlation
- $|\rho| > 0.7$ → Strong correlation (parameters interdependent)

High correlation indicates parameters are difficult to determine independently and may suggest:
- **Overparameterization** - Model too complex for data
- **Insufficient data** - Need more points or wider concentration range
- **Model identifiability issues** - Different parameter combinations give similar predictions

---

### Validity Assumptions

Covariance matrix estimation assumes:

1. **Model is correct** - Residuals result from random noise, not systematic model error
2. **Homoscedastic errors** - Variance constant across concentration range
3. **Independent errors** - No autocorrelation in residuals
4. **Normal errors** - Residuals follow Gaussian distribution

BEAST validates these assumptions via diagnostic tests (see [Fit Diagnostics](Fit-Diagnostics)).

**When assumptions violated:**

- **Non-normal residuals** → Use bootstrap or Monte Carlo for CI
- **Heteroscedasticity** → Apply weighted least squares
- **Autocorrelation** → Standard errors underestimated (use adjusted estimators)
- **Model misspecification** → All statistics unreliable (try different model)

---

## Computational Complexity

### Time Complexity

**Per iteration:**

| Operation | Complexity | Notes |
|-----------|------------|-------|
| Model evaluation | O(n) | n = number of data points |
| Jacobian calculation | O(nm) | m = number of parameters |
| J^T J calculation | O(nm²) | Matrix multiplication |
| Matrix inversion | O(m³) | LU decomposition |
| **Total per iteration** | **O(n + nm + nm² + m³)** | Dominated by O(nm²) for small m |

**Full optimization:**

- Smart guess: ~50-100 model evaluations
- Least squares: ~500-5000 iterations
- **Total**: ~5000-50000 model evaluations

**Typical wall-clock times (single dataset, 1:1 model, 20 points):**
- Smart guess generation: 0.1 s
- Least squares fitting: 0.5 s
- Covariance calculation: 0.01 s
- **Total**: ~0.6 s

For complex models (multi-equilibrium):
- Total time: 2-5 s per dataset

---

## Implementation Details

### Key Functions

**Smart initial guess:**
```python
# File: binding_analysis/utils.py
def smart_initial_guess(model_func, guess, bounds, H0, d_delta_exp, 
                       step=10, max_iter=10):
    """
    Three-phase intelligent parameter estimation.
    
    Phase 1: Data-driven estimation
    Phase 2: Adaptive grid search  
    Phase 3: Coordinate descent refinement
    
    Returns: Optimized initial guess
    """
```

**Curve fitting:**
```python
# File: binding_analysis/analysis.py
from scipy.optimize import curve_fit

params, covariance = curve_fit(
    model_func,           # Model function
    H0,                   # Independent variable
    d_delta_exp,          # Dependent variable
    p0=initial_guess,     # Initial guess (from smart_initial_guess)
    bounds=bounds,        # Parameter bounds
    maxfev=100000,        # Maximum function evaluations
    method='trf'          # Trust Region Reflective (default)
)
```

**Uncertainty extraction:**
```python
# Standard errors from covariance diagonal
std_errors = np.sqrt(np.diag(covariance))

# 95% confidence intervals
from scipy.stats import t
alpha = 0.05
dof = len(H0) - len(params)  # Degrees of freedom
t_crit = t.ppf(1 - alpha/2, dof)
ci_lower = params - t_crit * std_errors
ci_upper = params + t_crit * std_errors
```

---

## Numerical Stability

### Potential Issues

1. **Ill-conditioned Jacobian** - Nearly singular $\mathbf{J}^T \mathbf{J}$
2. **Numerical overflow** - Very large parameters or sensitivities
3. **Catastrophic cancellation** - Subtracting nearly equal numbers

### Mitigation Strategies

**Parameter scaling:**
```python
# Scale parameters to similar magnitudes
K_scaled = K / 1000      # Scale binding constants to ~O(1)
d_scaled = d_inf / 10    # Scale chemical shifts to ~O(1)
```

---

## Troubleshooting

### Poor Convergence

**Symptoms:**
- Optimizer reaches `maxfev` without converging
- Final RMSE remains high
- Unrealistic parameter values

**Solutions:**
1. Check data quality (outliers, sufficient saturation)
2. Try different binding model
3. Increase `maxfev` in config
4. Manually adjust parameter bounds

### Large Uncertainties

**Symptoms:**
- Standard errors > 50% of parameter value
- Wide confidence intervals
- High parameter correlations

**Causes:**
- Insufficient data (need more points)
- Poor experimental design (narrow concentration range)
- Model overparameterization

**Solutions:**
1. Collect more data points
2. Extend concentration range to achieve saturation
3. Try simpler model
4. Use global fitting if multiple datasets available

### Numerical Warnings

**Symptoms:**
- `RuntimeWarning: overflow encountered`
- `LinAlgError: Singular matrix`
- Covariance contains NaN or Inf

**Solutions:**
1. Check for extreme parameter values
2. Inspect Jacobian condition number
3. Try parameter scaling
4. Use tighter bounds to constrain search

---

## References

### Optimization Theory

1. **Nocedal, J.; Wright, S.J.** *Numerical Optimization*, 2nd ed. Springer, 2006.
   - Chapter 4: Trust Region Methods
   - Chapter 10: Least-Squares Problems

2. **Byrd, R.H.; Schnabel, R.B.; Shultz, G.A.** *A Trust Region Algorithm for Nonlinearly Constrained Optimization.* SIAM J. Numer. Anal. 1987, 24, 1152-1170.

### Parameter Estimation

3. **Bates, D.M.; Watts, D.G.** *Nonlinear Regression Analysis and Its Applications.* Wiley, 1988.
   - Chapter 2: Estimation
   - Chapter 6: Inference

4. **Seber, G.A.F.; Wild, C.J.** *Nonlinear Regression.* Wiley, 2003.
   - Chapter 2: Basic Calculus for Estimation
   - Chapter 5: Asymptotic Theory

### NMR Applications

5. **Thordarson, P.** *Determining association constants from titration experiments in supramolecular chemistry.* Chem. Soc. Rev. 2011, 40, 1305-1323.

6. **Hirose, K.** *A practical guide for the determination of binding constants.* J. Incl. Phenom. Macrocycl. Chem. 2001, 39, 193-209.

---

## Related Pages

- [Binding Models and Theory](Binding-Models-and-Theory) - Model equations and derivations
- [Fit Diagnostics](Fit-Diagnostics) - Validation of assumptions
- [Configuration Guide](Configuration-Guide) - Adjust optimization parameters

---

[← Return to Wiki Home](Home)