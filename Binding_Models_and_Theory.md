# Binding Models and Theory

This page documents the mathematical foundation and model definitions used in the Binding Isotherm Analysis Tool. Each model represents a different chemical equilibrium scenario in NMR titration studies.

---

### General Notation

- $H_0$: Total concentration of host  
- $G_0$: Total concentration of guest  
- $H_\text{free}, G_\text{free}$: Free (unbound) host and guest concentrations  
- $K_{HG}$: Association constant of 1:1 binding  
- $K_{HG_2}$: Association constant of second binding in 1:2 model  
- $K_{H_2G}$: Association constant for H₂G complex  
- $K_{H_2}$: Dimerization constant of host  
- $\delta_\text{obs}$: Observed chemical shift  
- $\delta_\text{free}$: Chemical shift of free species  
- $\delta_\infty$: Limiting shift(s) of bound species  
- $\Delta \delta = \delta_\text{obs} - \delta_\text{obs}(H_0 = 0)$: Normalized observed shift  

---

### 1:1 Binding Model

#### Equilibrium

$$
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]}
$$

#### Complex concentration

$$
[HG] = \frac{1}{2} \left( H_0 + G_0 + \frac{1}{K_{HG}} - \sqrt{(H_0 + G_0 + \frac{1}{K_{HG}})^2 - 4 \cdot H_0 \cdot G_0} \right)
$$

#### Observed shift

$$
\delta_\text{obs} = \delta_\text{free} \cdot \frac{[HG] - G_0}{G_0} + \delta_{\infty, \mathrm{HG}} \cdot \frac{[HG]}{G_0}
$$

The 1:1 binding model describes a simple equilibrium in which one molecule of a host (H) binds to one molecule of a guest (G) to form a complex (HG). The equilibrium is governed by the association constant $K_{\mathrm{HG}}$, which quantifies the affinity of the host for the guest. The free concentration of the complex is determined using a quadratic equation derived from mass balance and equilibrium expressions. Specifically, the equation accounts for the total initial concentrations of host and guest and the contribution of the binding affinity, ensuring the correct allocation of species in solution. To determine the observed chemical shift, the fraction of bound species is computed and used to interpolate between the chemical shifts of the free and bound states.

---

### 1:2 Binding Model (Host:Guest)

#### Equilibria

$$
\begin{align*}
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]} \\
HG + G \leftrightarrow HG_2 \quad K_{HG_2} = \frac{[HG_2]}{[HG][G]}
\end{align*}
$$

#### Cubic equation for $G_\text{free}$

$$
aG^3 + bG^2 + cG + d = 0
$$

with:

$$
\begin{align*}
a &= K_{HG} \cdot K_{HG_2} \\
b &= K_{HG} \cdot (2 \cdot K_{HG_2} \cdot H_0 - K_{HG_2} \cdot G_0 + 1) \\
c &= K_{HG} \cdot (H_0 - G_0) + 1 \\
d &= -G_0
\end{align*}
$$

**Note:** Calculation of $[G]$ does not always produce real positive roots during the optimization of the initial guess in the non-linear fit. Thus, a countermeasure was used: if no real positive root was found, the value was approximated as $[G] \approx 1 \cdot 10^{-10}$.

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty, \mathrm{HG}} \cdot G_0 \cdot K_{HG} \cdot G_\text{free} + 
\delta_{\infty, \mathrm{HG2}} \cdot G_0 \cdot K_{HG} \cdot K_{HG_2} \cdot G_\text{free}^2
}{
1 + K_{HG} \cdot G_\text{free} + K_{HG} \cdot K_{HG_2} \cdot G_\text{free}^2
}
$$

The 1:2 binding model extends the 1:1 model by allowing two host molecules to bind to a single guest, forming two species: the singly-bound complex (HG) and the doubly-bound complex (HG₂). The system is governed by two equilibrium constants: $K_{\mathrm{HG}}$, which defines the formation of the first complex (HG), and $K_{\mathrm{HG_2}}$, which describes the binding of the second host molecule to form HG₂. Since the free guest concentration is not straightforward to determine due to the presence of multiple equilibria, a cubic equation is used to solve for it numerically, selecting the smallest positive real root to ensure physically meaningful results. Once the free guest concentration is obtained, the observed chemical shift is calculated as a weighted sum of the contributions from the free, singly-bound, and doubly-bound states.

---

### 2:1 Binding Model (Host:Guest)

#### Equilibria

$$
\begin{align*}
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]} \\
HG + H \leftrightarrow H_2G \quad K_{H_2G} = \frac{[H_2G]}{[HG][H]}
\end{align*}
$$

#### Cubic equation for $H_\text{free}$

$$
aH^3 + bH^2 + cH + d = 0
$$

with:

$$
\begin{align*}
a &= K_{HG} \cdot K_{H_2G} \\
b &= K_{HG} \cdot (2 \cdot K_{H_2G} \cdot G_0 - K_{H_2G} \cdot H_0 + 1) \\
c &= K_{HG} \cdot (G_0 - H_0) + 1 \\
d &= -H_0
\end{align*}
$$

**Note:** Calculation of $[H]$ does not always produce real positive roots during the optimization of the initial guess in the non-linear fit. Thus, a countermeasure was used: if no real positive root was found, the value was approximated as $[H] \approx 1 \cdot 10^{-10}$.

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty, \mathrm{HG}} \cdot G_0 \cdot K_{HG} \cdot H_\text{free} + 
2 \cdot \delta_{\infty, \mathrm{H2G}} \cdot G_0 \cdot K_{HG} \cdot K_{H_2G} \cdot H_\text{free}^2
}{
G_0 \cdot \left(1 + K_{HG} \cdot H_\text{free} + K_{HG} \cdot K_{H_2G} \cdot H_\text{free}^2\right)
}
$$

The 2:1 binding model extends the 1:1 model by allowing two guest molecules to bind to a single host, forming a sequentially populated complex: first (HG) and then (H₂G). Binding affinities are defined by the association constant $K_{\mathrm{HG}}$ and the secondary association constant $K_{\mathrm{H_2G}}$, reflecting the relative stability of the two bound states. The determination of free host concentration requires solving a cubic equation, analogous to the 1:2 model but with the roles of host and guest reversed. The smallest real positive root of this equation is selected to ensure a physically relevant result. The observed chemical shift is computed using a normalized function that considers the contributions from the free host, the singly bound complex, and the doubly bound complex.

---

### Dimerization Model

#### Equilibria

$$
\begin{align*}
2H \leftrightarrow H_2 \quad K_{H_2} = \frac{[H_2]}{[H]^2} \\
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]}
\end{align*}
$$

#### Quadratic equation for $H_\text{free}$

$$
-2 \cdot K_{H_2} \cdot H_\text{free}^2 - (K_{HG} \cdot G_0 + 1) \cdot H_\text{free} + H_0 = 0
$$

**Note:** Calculation of $[H]$ does not always produce real positive roots during the optimization of the initial guess in the non-linear fit. Thus, a countermeasure was used: if no real positive root was found, the value was approximated as $[H] \approx 1 \cdot 10^{-10}$.

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty, \mathrm{H2}} \cdot \frac{G_0}{1 + K_{HG} \cdot H_\text{free}} +
\delta_{\infty, \mathrm{HG}} \cdot K_{HG} \cdot H_\text{free} \cdot G_0
}{
\frac{G_0}{1 + K_{HG} \cdot H_\text{free}} +
K_{HG} \cdot H_\text{free} \cdot G_0
}
$$

The dimer-binding model accounts for the self-association of host molecules, where two free host molecules can interact to form a dimer ($H_2$). This process is governed by a dimerization equilibrium constant $K_{\mathrm{H_2}}$ that reflects the strength of interaction between the host molecules. The mathematical description of this system involves solving a quadratic equation to determine the free concentration of host species, ensuring that only real positive values are selected. The observed chemical shift is then calculated based on the relative concentrations of monomeric and dimeric species, using a weighted function that accounts for the individual contributions of each species to the NMR signal.

---

### Multi-Component Model (Dimer, HG, H₂G)

#### Equilibria

$$
\begin{align*}
2H \leftrightarrow H_2 \quad K_{H_2} = \frac{[H_2]}{[H]^2} \\
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]} \\
H_2 + G \leftrightarrow H_2G \quad K_{H_2G} = \frac{[H_2G]}{[H_2][G]}
\end{align*}
$$

#### Iterative solution

$$
H_0 = H_\text{free} + 2 \cdot K_{H_2} \cdot H_\text{free}^2 + K_{HG} \cdot H_\text{free} \cdot G_\text{free} + 2 \cdot K_{H_2G} \cdot K_{H_2} \cdot H_\text{free}^2 \cdot G_\text{free}
$$

$$
G_0 = G_\text{free} + K_{HG} \cdot H_\text{free} \cdot G_\text{free} + K_{H_2G} \cdot K_{H_2} \cdot H_\text{free}^2 \cdot G_\text{free}
$$

**Note:** Calculation of $[H]$ and $[G]$ does not always produce real positive roots during the optimization of the initial guess in the non-linear fit. Thus, a countermeasure was used: if no real positive root was found, the value was approximated as $[H] \approx 1 \cdot 10^{-10}$ and $[G] \approx 1 \cdot 10^{-10}$.

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty, \mathrm{H2}} \cdot K_{H_2} \cdot H_\text{free}^2 +
\delta_{\infty, \mathrm{HG}} \cdot K_{HG} \cdot H_\text{free} \cdot G_\text{free} +
\delta_{\infty, \mathrm{H2G}} \cdot K_{H_2G} \cdot K_{H_2} \cdot H_\text{free}^2 \cdot G_\text{free}
}{
K_{H_2} \cdot H_\text{free}^2 +
K_{HG} \cdot H_\text{free} \cdot G_\text{free} +
K_{H_2G} \cdot K_{H_2} \cdot H_\text{free}^2 \cdot G_\text{free}
}
$$

The multispecies binding model is a generalization that accommodates multiple equilibria simultaneously, allowing for the coexistence of different binding interactions within a single system. This model considers three key binding events: the formation of a 1:1 complex (HG), a dimerization equilibrium ($H_2$), and a 2:1 complex ($H_2G$), governed by three equilibrium constants: $K_{\mathrm{HG}}$, $K_{\mathrm{H_2}}$, and $K_{\mathrm{H_2G}}$. Since the free host and guest concentrations are interdependent and influenced by multiple equilibria, an iterative numerical approach is employed to solve for their values, ensuring convergence within a predefined tolerance. This iterative process refines the estimates for free species at each step, updating the concentrations until a stable solution is found. Once the free concentrations are determined, the observed chemical shift is computed as a weighted sum of the individual contributions from each species.

---

## Notes

- All nonlinear equations are solved with numerical or iterative methods.
- Units: δ in Hz, concentrations in mol/L.
- Δδ is typically computed by subtracting δ_obs(H₀=0).

---

[Return to Main Wiki](https://github.com/Deam0on/mysak_delta_iso/wiki)
