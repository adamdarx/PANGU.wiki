**English** | [中文](zh-reconstruction)

# Reconstruction and limiters

A finite-volume scheme stores cell averages $q_i$, while the Riemann solver needs left and right states at face $i+1/2$. PANGU selects DC, PLM, PPM, PPMC, or WENO-Z through a static registry.

## DC

$$
q^L_{i+1/2}=q_i,\qquad q^R_{i+1/2}=q_{i+1}.
$$

DC is first order and the most dissipative method.

## PLM with the MC limiter

Let $\Delta_-=q_i-q_{i-1}$ and $\Delta_+=q_{i+1}-q_i$. The implemented MC increment is

$$
\delta_i=
\begin{cases}
\dfrac{\Delta_-\Delta_+}{\Delta_-+\Delta_+}, & \Delta_-\Delta_+>0,\\
0, & \Delta_-\Delta_+\le0.
\end{cases}
$$

The increment is half the conventional MC slope, so $q_{i,L}=q_i-\delta_i$ and $q_{i,R}=q_i+\delta_i$. PLM requires at least two ghost cells.

## PPM

PPM first constructs the fourth-order shared-face candidate

$$
q_{i+1/2}^{(4)}=\frac{7}{12}(q_i+q_{i+1})-\frac{1}{12}(q_{i-1}+q_{i+2}),
$$

then clips it between adjacent cell values. If $(q_R-q_i)(q_i-q_L)\le0$, the parabola becomes constant; otherwise excessive curvature is limited. PPM requires three ghost cells.

## PPMC

The unlimited PPMC face value is

$$
q_{i+1/2}=\frac{q_i+q_{i+1}}{2}+\frac{\delta_i-\delta_{i+1}}{6}.
$$

Neighboring second differences then limit face curvature. A nonmonotone cell uses either a smooth-extremum correction or the $2:1$ edge-difference limiter. PPMC and PPM are distinct algorithms.

## WENO-Z

With smoothness indicators $\beta_k$,

$$
\tau_5=|\beta_0-\beta_2|,\qquad
\alpha_k=d_k\left[1+\left(\frac{\tau_5}{\beta_k+\epsilon}\right)^2\right],
$$

where $(d_0,d_1,d_2)=(0.1,0.6,0.3)$ and $\epsilon=10^{-42}$. Normalized weights $\omega_k=\alpha_k/\sum_j\alpha_j$ combine the three candidate polynomials.

| Input | Method | Minimum ghost cells | Typical use |
|---|---|---:|---|
| `dc` | DC | 2 | Debugging and FOFC fallback |
| `plm` | PLM with MC | 2 | Robust general-purpose baseline |
| `ppm`, `ppm4` | PPM | 3 | Smooth structure at high resolution |
| `ppmc` | PPMC | 3 | Smooth-extremum preservation |
| `wenoz` | WENO-Z | 3 | High-order smooth waves |

Configuration values are lowercase; algorithm names are uppercase. Hold the EOS, Riemann solver, CFL, time integrator, and grid fixed when comparing reconstructions.
