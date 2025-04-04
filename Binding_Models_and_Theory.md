# Binding Models and Theory

This page documents the mathematical foundation and model definitions used in the Binding Isotherm Analysis Tool. Each model represents a different chemical equilibrium scenario in NMR titration studies.

---

### General Notation

- $H_0$: Total concentration of host  
- $G_0$: Total concentration of guest  
- $H_\text{free}, G_\text{free}$: Free (unbound) host and guest concentrations  
- $K_a$: Association constant of first binding event  
- $K_d$: Association constant of second binding event  
- $K_{HG}, K_{H_2G}$: Stepwise association constants  
- $\delta_\text{obs}$: Observed chemical shift  
- $\delta_\text{free}$: Chemical shift of free species  
- $\delta_\infty$: Limiting shift(s) of bound species  
- $\Delta \delta = \delta_\text{obs} - \delta_\text{obs}(H_0 = 0)$: Normalized observed shift  

---

### 1:1 Binding Model

#### Equilibrium

$$
H + G \leftrightarrow HG \quad K_a = \frac{[HG]}{[H][G]}
$$

#### Complex concentration

$$
[HG] = \frac{1}{2} \left( H_0 + G_0 + \frac{1}{K_a} - \sqrt{(H_0 + G_0 + \frac{1}{K_a})^2 - 4 H_0 G_0} \right)
$$

#### Observed shift

$$
\delta_\text{obs} = \delta_\text{free} \cdot \frac{[HG] - G_0}{G_0} + \delta_\infty \cdot \frac{[HG]}{G_0}
$$

---

### 1:2 Binding Model (Host:Guest)

#### Equilibria

$$
\begin{align*}
H + G \leftrightarrow HG \quad K_a = \frac{[HG]}{[H][G]} \\
HG + G \leftrightarrow HG_2 \quad K_d = \frac{[HG_2]}{[HG][G]}
\end{align*}
$$

#### Cubic equation for $G_\text{free}$

$$
aG^3 + bG^2 + cG + d = 0
$$

with:

$$
\begin{align*}
a &= K_a K_d \\
b &= K_a (2K_d H_0 - K_d G_0 + 1) \\
c &= K_a(H_0 - G_0) + 1 \\
d &= -G_0
\end{align*}
$$

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty,1} \cdot G_0 K_a G_\text{free} + 
\delta_{\infty,2} \cdot G_0 K_a K_d G_\text{free}^2
}{
1 + K_a G_\text{free} + K_a K_d G_\text{free}^2
}
$$

---

### 2:1 Binding Model (Host:Guest)

#### Equilibria

$$
\begin{align*}
H + G \leftrightarrow HG \quad K_a = \frac{[HG]}{[H][G]} \\
HG + H \leftrightarrow H_2G \quad K_d = \frac{[H_2G]}{[HG][H]}
\end{align*}
$$

#### Cubic equation for $H_\text{free}$

$$
aH^3 + bH^2 + cH + d = 0
$$

with:

$$
\begin{align*}
a &= K_a K_d \\
b &= K_a (2K_d G_0 - K_d H_0 + 1) \\
c &= K_a(G_0 - H_0) + 1 \\
d &= -H_0
\end{align*}
$$

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty,1} \cdot G_0 K_a H_\text{free} + 
2 \cdot \delta_{\infty,2} \cdot G_0 K_a K_d H_\text{free}^2
}{
G_0 \cdot \left(1 + K_a H_\text{free} + K_a K_d H_\text{free}^2\right)
}
$$

---

### Dimerization Model

#### Equilibria

$$
\begin{align*}
2H \leftrightarrow H_2 \quad K_d = \frac{[H_2]}{[H]^2} \\
H + G \leftrightarrow HG \quad K_a = \frac{[HG]}{[H][G]}
\end{align*}
$$

#### Quadratic equation for $H_\text{free}$

$$
-2K_d H_\text{free}^2 - (K_a G_0 + 1) H_\text{free} + H_0 = 0
$$

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_{\infty,1} \cdot \frac{G_0}{1 + K_a H_\text{free}} +
\delta_{\infty,2} \cdot K_a H_\text{free} G_0
}{
\frac{G_0}{1 + K_a H_\text{free}} +
K_a H_\text{free} G_0
}
$$

---

### Multi-Component Model (Dimer, HG, H₂G)

#### Equilibria

$$
\begin{align*}
2H \leftrightarrow H_2 \quad K_d = \frac{[H_2]}{[H]^2} \\
H + G \leftrightarrow HG \quad K_{HG} = \frac{[HG]}{[H][G]} \\
H_2 + G \leftrightarrow H_2G \quad K_{H_2G} = \frac{[H_2G]}{[H_2][G]}
\end{align*}
$$

#### Iterative solution

Solve iteratively for $H_\text{free}$ and $G_\text{free}$ using:

$$
H_0 = H_\text{free} + 2 K_d H_\text{free}^2 + K_{HG} H_\text{free} G_\text{free} + 2 K_{H_2G} K_d H_\text{free}^2 G_\text{free}
$$

$$
G_0 = G_\text{free} + K_{HG} H_\text{free} G_\text{free} + K_{H_2G} K_d H_\text{free}^2 G_\text{free}
$$

#### Observed shift

$$
\delta_\text{obs} = \frac{
\delta_G \cdot K_d H_\text{free}^2 +
\delta_{HG} \cdot K_{HG} H_\text{free} G_\text{free} +
\delta_{H_2G} \cdot K_{H_2G} K_d H_\text{free}^2 G_\text{free}
}{
K_d H_\text{free}^2 +
K_{HG} H_\text{free} G_\text{free} +
K_{H_2G} K_d H_\text{free}^2 G_\text{free}
}
$$

---

---

## Notes

- All nonlinear equations are solved with numerical or iterative methods.
- Units: δ in Hz, concentrations in mol/L.
- Δδ is typically computed by subtracting δ_obs(H₀=0).

---

[Return to Main Wiki](https://github.com/Deam0on/mysak_delta_iso/wiki)