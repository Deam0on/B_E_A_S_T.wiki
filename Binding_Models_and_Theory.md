# Binding Models and Theory

This page documents the mathematical foundation and thermodynamic models used in BEAST. Each model represents a different chemical equilibrium scenario commonly encountered in NMR titration studies of host-guest systems.

For complete mathematical derivations, see [MODEL_PROOFS.md](https://github.com/Deam0on/B_E_A_S_T/blob/master/MODEL_PROOFS.md) in the repository.

---

## General Notation

### Concentrations
- $[H_0]$: Total host concentration (mol/L)
- $[G_0]$: Total guest concentration (mol/L)
- $[H]$: Free (unbound) host concentration
- $[G]$: Free (unbound) guest concentration
- $[HG]$, $[HG_2]$, $[H_2G]$, $[H_2]$: Complex concentrations

### Equilibrium Constants
- $K_{HG}$: Association constant for H + G ⇌ HG (M⁻¹)
- $K_{HG_2}$ or $K_d$: Association constant for HG + G ⇌ HG₂ (M⁻¹)
- $K_{H_2G}$: Association constant for H + HG ⇌ H₂G (M⁻¹)
- $K_{H_2}$ or $K_d$: Dimerization constant for 2H ⇌ H₂ (M⁻¹)

### Chemical Shifts
- $\delta_{obs}$: Observed chemical shift (Hz or ppm)
- $\delta_{free}$ or $\delta_G$: Chemical shift of free guest (reference = 0)
- $\Delta\delta$: Chemical shift change relative to free guest
- $d_{inf}$, $d_{HG}$, $d_{H_2G}$: Limiting chemical shifts of bound species

### Important Notes
- All models assume **guest-observed NMR** (monitoring guest signal)
- Chemical shifts of free guest serve as the **reference point** (Δδ = 0)
- Only species containing guest molecules contribute to the observed shift
- Fast exchange on the NMR timescale is assumed (population-weighted average)

---

## Model 1: 1:1 Host-Guest Binding (HG)

### Equilibrium

$$H + G \rightleftharpoons HG$$

$$K_{HG} = \frac{[HG]}{[H][G]}$$

### Description

The simplest binding scenario where one host molecule binds to one guest molecule to form a 1:1 complex. This is the most common binding mode in supramolecular chemistry.

### Algebraic Solution

**Mass balance equations:**

$$[H_0] = [H] + [HG]$$
$$[G_0] = [G] + [HG]$$

**Quadratic equation solution:**

$$[HG] = \frac{1}{2}\left([H_0] + [G_0] + \frac{1}{K_{HG}} - \sqrt{\left([H_0] + [G_0] + \frac{1}{K_{HG}}\right)^2 - 4[H_0][G_0]}\right)$$

### Chemical Shift Calculation

$$\Delta\delta = d_{inf} \cdot \frac{[HG]}{[G_0]}$$

### Fitted Parameters
- $K_{HG}$: Binding constant (M⁻¹)
- $d_{inf}$: Limiting chemical shift of bound guest (Hz or ppm)

### Physical Interpretation
- Strong binding: $K_{HG} > 10^5$ M⁻¹
- Moderate binding: $10^3 < K_{HG} < 10^5$ M⁻¹
- Weak binding: $K_{HG} < 10^3$ M⁻¹

---

## Model 2: 1:2 Host-Guest Binding (HG + HG₂)

### Equilibria

$$H + G \rightleftharpoons HG \quad (K_{HG})$$
$$HG + G \rightleftharpoons HG_2 \quad (K_{HG_2})$$

### Description

Sequential binding of two guests to one host molecule. The first guest binds with constant $K_{HG}$, and the second guest binds to the resulting HG complex with constant $K_{HG_2}$ (also called $K_d$).

### Algebraic Solution

**Cubic equation for free guest concentration [G]:**

$$a[G]^3 + b[G]^2 + c[G] + d = 0$$

Where:
- $a = K_{HG} \cdot K_{HG_2}$
- $b = K_{HG}(2K_{HG_2}[H_0] - K_{HG_2}[G_0] + 1)$
- $c = K_{HG}([H_0] - [G_0]) + 1$
- $d = -[G_0]$

**Solution method:** Select the smallest positive real root.

**Complex concentrations:**

$$[HG] = \frac{K_{HG}[H_0][G]}{1 + K_{HG}[G] + K_{HG}K_{HG_2}[G]^2}$$

$$[HG_2] = \frac{K_{HG}K_{HG_2}[H_0][G]^2}{1 + K_{HG}[G] + K_{HG}K_{HG_2}[G]^2}$$

### Chemical Shift Calculation

$$\Delta\delta = \frac{d_{HG} \cdot [HG] + d_{HG_2} \cdot 2[HG_2]}{[G_0]}$$

**Note:** Factor of 2 for $[HG_2]$ accounts for two guest molecules per complex.

### Fitted Parameters
- $K_{HG}$: First binding constant (M⁻¹)
- $K_{HG_2}$: Second binding constant (M⁻¹)
- $d_{HG}$: Chemical shift of guest in HG
- $d_{HG_2}$: Chemical shift of guest in HG₂

### Cooperativity Analysis
- Positive cooperativity: $K_{HG_2} > K_{HG}$ (second guest binds stronger)
- Negative cooperativity: $K_{HG_2} < K_{HG}$ (second guest binds weaker)
- Non-cooperative: $K_{HG_2} \approx K_{HG}$

---

## Model 3: 2:1 Host-Guest Binding (HG + H₂G)

### Equilibria

$$H + G \rightleftharpoons HG \quad (K_{HG})$$
$$H + HG \rightleftharpoons H_2G \quad (K_{H_2G})$$

### Description

Sequential binding of two hosts to one guest molecule. First, HG forms with constant $K_{HG}$, then a second host binds to form H₂G with constant $K_{H_2G}$ (also called $K_d$).

### Algebraic Solution

**Cubic equation for free host concentration [H]:**

$$a[H]^3 + b[H]^2 + c[H] + d = 0$$

Where:
- $a = K_{HG} \cdot K_{H_2G}$
- $b = K_{HG}(2K_{H_2G}[G_0] - K_{H_2G}[H_0] + 1)$
- $c = K_{HG}([G_0] - [H_0]) + 1$
- $d = -[H_0]$

**Solution method:** Select the smallest positive real root.

**Complex concentrations:**

$$[HG] = \frac{K_{HG}[H][G_0]}{1 + K_{HG}[H] + K_{HG}K_{H_2G}[H]^2}$$

$$[H_2G] = \frac{K_{HG}K_{H_2G}[H]^2[G_0]}{1 + K_{HG}[H] + K_{HG}K_{H_2G}[H]^2}$$

### Chemical Shift Calculation

$$\Delta\delta = \frac{d_{HG} \cdot [HG] + d_{H_2G} \cdot [H_2G]}{[G_0]}$$

### Fitted Parameters
- $K_{HG}$: First binding constant (M⁻¹)
- $K_{H_2G}$: Second binding constant (M⁻¹)
- $d_{HG}$: Chemical shift of guest in HG
- $d_{H_2G}$: Chemical shift of guest in H₂G

### Physical Interpretation
This model is common when:
- Host molecules can aggregate around the guest
- Guest acts as a template for host assembly
- Sandwich complexes form in supramolecular systems

---

## Model 4: Host Dimerization with Guest Binding (HG + H₂)

### Equilibria

$$H + G \rightleftharpoons HG \quad (K_{HG})$$
$$2H \rightleftharpoons H_2 \quad (K_{H_2})$$

### Description

Competitive equilibria where host-guest binding occurs simultaneously with host self-association (dimerization). The host dimer (H₂) does not bind guest in this model.

### Algebraic Solution

**Cubic equation for free host concentration [H]:**

$$a[H]^3 + b[H]^2 + c[H] + d = 0$$

Where:
- $a = 2K_{HG}K_{H_2}$
- $b = K_{HG} + 2K_{H_2}$
- $c = K_{HG}([G_0] - [H_0]) + 1$
- $d = -[H_0]$

**Solution method:** Select the smallest positive real root.

**Free guest concentration:**

$$[G] = \frac{[G_0]}{1 + K_{HG}[H]}$$

**Complex concentrations:**

$$[HG] = \frac{K_{HG}[H][G_0]}{1 + K_{HG}[H]}$$

$$[H_2] = K_{H_2}[H]^2$$

### Chemical Shift Calculation

$$\Delta\delta = \frac{d_{HG} \cdot [HG]}{[G_0]}$$

**Note:** H₂ does not contain guest, so it doesn't contribute to guest-observed shift.

### Fitted Parameters
- $K_{HG}$: Host-guest binding constant (M⁻¹)
- $K_{H_2}$: Host dimerization constant (M⁻¹)
- $d_{HG}$: Chemical shift of guest in HG complex

### Physical Interpretation
This model applies when:
- Host molecules tend to self-associate in solution
- Dimerization competes with guest binding
- Higher host concentrations reduce apparent binding affinity
- Common in systems with π-π stacking or hydrogen bonding hosts

---

## Model 5: Multi-Equilibrium System (HG + H₂ + H₂G)

### Equilibria

$$H + G \rightleftharpoons HG \quad (K_{HG})$$
$$2H \rightleftharpoons H_2 \quad (K_{H_2})$$
$$H + HG \rightleftharpoons H_2G \quad (K_{H_2G})$$

### Description

Complex system with three competing equilibria: 1:1 binding, host dimerization, and 2:1 complex formation. This is the most general model and can describe systems where multiple processes occur simultaneously.

### Algebraic Solution

**Iterative numerical solution required** due to quartic polynomial complexity.

**Mass balance equations:**

$$[H_0] = [H] + [HG] + 2[H_2] + 2[H_2G]$$
$$[G_0] = [G] + [HG] + [H_2G]$$

**Iterative scheme:**

1. Initial guess: $[H]_0$, $[G]_0$
2. Calculate complexes:
   - $[HG] = K_{HG}[H][G]$
   - $[H_2] = K_{H_2}[H]^2$
   - $[H_2G] = K_{H_2G}K_{HG}[H]^2[G]$
3. Update free concentrations from mass balance
4. Repeat until convergence (typically $|\Delta[H]| < 10^{-6}$)

### Chemical Shift Calculation

For guest-observed NMR, only HG and H₂G contribute:

$$\Delta\delta = \frac{d_{HG} \cdot [HG] + d_{H_2G} \cdot [H_2G]}{[G_0]}$$

**Note:** H₂ doesn't contribute (no guest molecule).

### Fitted Parameters
- $K_{HG}$: Host-guest binding constant (M⁻¹)
- $K_{H_2}$: Host dimerization constant (M⁻¹)
- $K_{H_2G}$: Second host binding constant (M⁻¹)
- $d_{HG}$: Chemical shift of guest in HG
- $d_{H_2G}$: Chemical shift of guest in H₂G

### Thermodynamic Relationships

The overall formation of H₂G can occur via:

**Sequential pathway:** 
$$2H + G \rightleftharpoons H_2G \quad K_{overall} = K_{HG} \times K_{H_2G}$$

This model is particularly relevant when:
- Host aggregation is significant
- Multiple binding modes coexist
- Concentration-dependent behavior is observed
- Simple models fail to fit the data adequately

---

## Model Selection Guidelines

### When to Use Each Model

| Model | Use When |
|-------|----------|
| **1:1 (HG)** | Simple binding curve, clear saturation, no evidence of higher-order complexes |
| **1:2 (HG + HG₂)** | Two distinct binding regions, biphasic curve, guest in excess |
| **2:1 (HG + H₂G)** | Binding increases with host concentration, evidence of sandwich complexes |
| **Dimer (HG + H₂)** | Non-linear behavior at high host concentration, aggregation-prone hosts |
| **Multi (HG + H₂ + H₂G)** | Complex behavior, multiple equilibria evident, simple models fail |

### Model Comparison Criteria

BEAST automatically fits all models and ranks them using:
- **AIC (Akaike Information Criterion)** - Penalizes complexity
- **BIC (Bayesian Information Criterion)** - More stringent penalty
- **R²** - Goodness of fit
- **Residual diagnostics** - Systematic patterns indicate wrong model

**Lower AIC/BIC = Better model**

---

## Numerical Considerations

### Root Selection for Polynomial Equations

When solving cubic equations for [G] or [H]:

1. Calculate all roots (may be complex)
2. Filter for real roots
3. Filter for positive roots
4. Select smallest positive root within physical bounds:
   - $0 < [G] \leq [G_0]$
   - $0 < [H] \leq [H_0]$

### Fallback Strategy

If no valid root is found (rare, usually during initial guess optimization):
- Set $[H] \approx 10^{-10}$ M or $[G] \approx 10^{-10}$ M
- Prevents division by zero
- Allows optimization to continue toward valid parameter space

### Convergence Criteria (Multi-Equilibrium Model)

Iterative solution converges when:
$$|\Delta[H]| < 10^{-6} \text{ and } |\Delta[G]| < 10^{-6}$$

Maximum iterations: 100,000 (typically converges in < 100)

---

## Chemical Shift Fundamentals

### Population-Weighted Average

The observed chemical shift is the mole-fraction-weighted average of all species:

$$\delta_{obs} = \sum_i \frac{\delta_i \cdot [species_i]}{[total]}$$

### Delta-Delta (Δδ) Convention

Chemical shift **changes** are reported relative to free guest:

$$\Delta\delta = \delta_{obs} - \delta_{free}$$

Since $\delta_{free} = 0$ (reference point):

$$\Delta\delta = \frac{\sum_i \delta_i \cdot [G_{in\ complex_i}]}{[G_0]}$$

This explains why:
- $\Delta\delta = 0$ when no binding occurs
- $\Delta\delta$ increases toward $d_{inf}$ at saturation
- Units are Hz or ppm depending on input data

---

## Implementation Notes

### Units
- **Concentrations:** mol/L (M)
- **Chemical shifts:** Hz or ppm (consistent with input)
- **Association constants:** M⁻¹

### Assumptions
1. **Fast exchange** on NMR timescale (averaged signal)
2. **Guest-observed NMR** (monitoring guest nucleus)
3. **No guest aggregation** (only host-guest complexes)
4. **Closed system** (no precipitation or phase separation)
5. **Temperature-independent K** during measurement

### Limitations
- Cannot distinguish between different binding geometries with same stoichiometry
- Requires sufficient data points (≥8-10) for reliable fitting
- Multiple models may fit data equally well (use AIC/BIC for selection)
- Extreme affinity ($K > 10^8$ M⁻¹) may be difficult to measure accurately

---

## References

For detailed mathematical derivations, see:
- [MODEL_PROOFS.md](../MODEL_PROOFS.md) - Complete step-by-step algebraic solutions

### Literature

1. **Fielding, L.** *Determination of association constants (Ka) from solution NMR data.* Tetrahedron 2000, 56, 6151-6170. [DOI](https://doi.org/10.1016/S0040-4020(00)00492-0)

2. **Hirose, K.** *A practical guide for the determination of binding constants.* J. Incl. Phenom. Macrocycl. Chem. 2001, 39, 193-209. [DOI](https://doi.org/10.1023/A:1011117412693)

3. **Thordarson, P.** *Determining association constants from titration experiments in supramolecular chemistry.* Chem. Soc. Rev. 2011, 40, 1305-1323. [DOI](https://doi.org/10.1039/C0CS00062K)

4. **Ulatowski, F.; et al.** *Recognizing the Limited Applicability of Job Plots in Studying Host–Guest Interactions in Supramolecular Chemistry.* J. Org. Chem. 2016, 81, 1746-1756. [DOI](https://doi.org/10.1021/acs.joc.5b02909)

---

## Related Pages

- [Configuration Guide](Configuration-Guide) - Customize model parameters and bounds
- [Fit Diagnostics](Fit-Diagnostics) - Evaluate model quality
- [Input Format and File Structure](Input-Format-and-File-Structure) - Prepare your data

---

[← Return to Wiki Home](Home)