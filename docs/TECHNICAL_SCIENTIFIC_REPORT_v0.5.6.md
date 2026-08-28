---
title: "Cosmic GPS / PTA Network Lab"
subtitle: "Technical and Scientific Design, Mathematical Formulation, Verification, Benchmarking, and State-of-the-Art Positioning - v0.5.6 Review"
author: "Carlos Méndez"
date: "27 August 2026"
geometry: margin=0.85in
fontsize: 10pt
papersize: a4
colorlinks: true
linkcolor: blue
urlcolor: blue
toc: true
toc-depth: 3
numbersections: true
header-includes:
  - |
    \usepackage{booktabs}
    \usepackage{longtable}
    \usepackage{array}
    \usepackage{microtype}
    \usepackage{graphicx}
    \usepackage{float}
    \usepackage{amsmath,amssymb}
---

# Executive summary

**Cosmic GPS / PTA Network Lab** is an open, browser-based scientific and educational laboratory that places two historically separate uses of pulsars inside one computational environment:

1. **pulsar-based position, navigation, and timing (PNT)**, represented by geometric time-delay measurements, weighted least squares (WLS), uncertainty propagation, pulsar selection, Kalman filtering, and maneuver-adaptive filtering; and
2. **pulsar timing array (PTA) network analysis**, represented by monopolar, dipolar, and Hellings-Downs spatial correlations, synthetic covariance generation, singular-value decomposition (SVD), and delay-embedded / Hankel higher-order dynamic mode decomposition (HODMD).

The software is designed as a **transparent method-development laboratory**, not as an operational X-ray navigation flight system and not as a substitute for a full PTA Bayesian likelihood. The current review build uses the sky geometry of 67 pulsars associated with the NANOGrav 15-year data set and a deliberately documented low-frequency PTA sensitivity proxy for exploratory weighting. The proxy is **not** an X-ray detector accuracy model.

The central engineering philosophy is that a new algorithm is not accepted merely because it is more sophisticated. Every methodological addition is required to have:

- a reference baseline;
- a controlled numerical benchmark;
- a quantitative performance metric;
- an operating-envelope test;
- an explicit failure mode; and
- a documented acceptance or rejection decision.

This rule produced several useful outcomes. In a controlled constant-velocity benchmark, Kalman filtering reduced RMS position error by about **68.75%** relative to frame-by-frame WLS. Under an unmodeled impulsive maneuver, however, a fixed constant-velocity Kalman filter became substantially worse than WLS. A normalized-innovation-squared (NIS) adaptive filter reduced the median maneuver RMS from **21.632 km to 1.614 km**, a **92.54%** reduction relative to the fixed Kalman filter. A later two-timescale NIS+CUSUM adaptive method improved most gradual-maneuver cases while preserving impulse performance. Finally, a continuous innovation-adaptive covariance candidate was tested and **rejected** because the remaining tiny/slow maneuver gain was marginal and not robust.

On the network-analysis side, SVD correctly recovered injected monopolar and dipolar spatial structures at very high template similarity in synthetic tests. A multi-rank Hankel-HODMD benchmark showed that, for a controlled two-frequency signal, rank 4 was the minimal parsimonious order that recovered both oscillatory pairs: it achieved a median period-set error of **0.695%**, compared with **2.906%** for a two-peak FFT reference, while higher ranks increasingly reconstructed noise.

A broad literature review conducted for this report shows that many individual ingredients are established prior art: pulsar navigation itself, open XNAV simulation, pulsar-selection metrics, Kalman and adaptive Kalman filters, PTA monopole/dipole/Hellings-Downs separation, SVD/Hankel pulsar signal processing, and HODMD as a general method. Therefore, the strongest defensible contribution of the current project is **not** a claim to have invented these components. The potentially distinctive contribution is their integration into a reproducible browser laboratory that connects navigation geometry, mission simulation, PTA spatial signatures, multichannel network modal analysis, downloadable datasets, and versioned accept/reject benchmarking in one environment.

The current software is plausibly publishable first as a **research-software / methods / educational-computational paper**, provided that the public release is harmonized and the scientific claims remain scoped correctly. A stronger navigation-algorithm paper would require a higher-fidelity X-ray measurement model, realistic detector/TOA statistics, ephemeris-grade dynamics, and comparison with SEXTANT/NICER or OpenXNAV-like event simulations.

# 1. Project scope, intended use, and non-claims

## 1.1 Intended use

The software has four intended uses:

- interactive explanation of pulsar-based navigation geometry;
- generation of reproducible synthetic navigation and pulsar-network datasets;
- controlled comparison of estimation and filtering methods;
- exploratory analysis of coherent network structure using SVD and HODMD.

The application is deliberately self-contained in the browser so that it can be used in a classroom, a thesis project, a method-development study, or a reproducibility exercise without requiring a large software stack.

## 1.2 Explicit non-claims

The current v0.5.6 review build does **not** claim that:

- pulsar navigation is a new concept;
- the 67 NANOGrav radio pulsars constitute an operational X-ray navigation constellation;
- NANOGrav timing residuals are direct spacecraft XNAV measurements;
- the Moon/Mars visual trajectories are ephemeris-grade mission designs;
- the timing-noise parameter in the synthetic navigator is a complete photon-counting detector model;
- the simplified PTA least-squares decomposition is equivalent to NANOGrav's full Bayesian or MCOS analyses;
- NIS adaptation, CUSUM, SVD, Hankel embeddings, or HODMD are newly invented algorithms;
- synthetic benchmark accuracy numbers should be read as flight-qualified navigation performance.

Those distinctions are essential to the scientific integrity of the project.

# 2. Software architecture

The v0.5.6 review build has the following conceptual layers:

| Layer | Function | Main methods |
|---|---|---|
| Pulsar network | Direction vectors and metadata | 67-pulsar sky geometry, PTA-derived proxy weights |
| Static PNT | Instantaneous state recovery | WLS, D-optimal / hybrid selection, covariance, PDOP |
| Mission navigation | Time-dependent state recovery | WLS measurement fixes, constant-velocity Kalman filter |
| Adaptive navigation | Model-mismatch handling | NIS gate, CUSUM slow-memory adaptation |
| PTA network | Spatially correlated residual generation | monopole, dipole, Hellings-Downs, Cholesky simulation |
| Modal analysis | Coherent spatiotemporal structure | SVD, template similarity, FFT, Hankel-HODMD |
| Benchmarking | Quantitative method governance | Monte Carlo ensembles, error metrics, operating envelopes |
| Reproducibility | External analysis | CSV/JSON exports, seed-controlled synthetic runs |

The browser interface preserves a 3-D/touch-driven visual layer, but the scientific outputs are also exposed numerically and can be downloaded for independent analysis.

# 3. Pulsar geometry and the 67-source working network

## 3.1 Direction vectors

For ecliptic longitude $\lambda_a$ and latitude $\beta_a$, pulsar $a$ is represented by the unit direction vector

$$
\hat{\mathbf p}_a =
\begin{bmatrix}
\cos\beta_a\cos\lambda_a \\
\cos\beta_a\sin\lambda_a \\
\sin\beta_a
\end{bmatrix}.
$$

The current network uses 67 pulsars from the NANOGrav 15-year geometry used in the prior project analysis. The geometry is valuable because it is a real, heterogeneous sky distribution rather than an artificial isotropic constellation.

## 3.2 PTA-derived exploratory sensitivity proxy

The navigation weighting mode called the **NG15 low-frequency PTA proxy** is derived from a previous weak-signal pair-weight calculation rather than from an X-ray detector model. The pair influence at frequency $f$ was proportional to

$$
w_{ab}(f) \propto \frac{T_{\mathrm{overlap},ab}}{S_a(f)S_b(f)},
$$

where $T_{\mathrm{overlap},ab}$ is pair overlap time and $S_a,S_b$ are pulsar noise power spectral densities. Pair weights incident on a given pulsar were accumulated and normalized to mean one. The navigation interface uses the second NANOGrav frequency bin,

$$
f_2 \simeq 3.953653\;\mathrm{nHz},
$$

and applies the regularization

$$
w_i^{\mathrm{reg}}=\max(w_i^{\mathrm{raw}},0.05).
$$

The floor prevents a weak PTA source from becoming an effectively infinite-noise navigation measurement.

**Interpretation:** this weight is an exploratory *network sensitivity proxy*. It is not a calibrated relationship between radio PTA quality and onboard X-ray time-of-arrival precision.

## 3.3 Geometry versus sensitivity

The software intentionally compares geometry-only and sensitivity-driven selections. For 12 selected pulsars, representative zero-noise validation values were:

| Selection | Rank | Normal-matrix condition | Zero-noise state error |
|---|---:|---:|---:|
| D-optimal / equal | 4 | 3.435640 | $2.42\times10^{-13}$ |
| Hybrid weighted | 4 | 20.201113 | $3.42\times10^{-10}$ |
| Proxy-ranked | 4 | 40.370860 | $8.93\times10^{-10}$ |

The lesson is important:

$$
\boxed{\text{highest individual sensitivity} \neq \text{best navigation geometry}}.
$$

This tradeoff is established in both GNSS-like geometry and prior XNAV selection literature; the software makes it directly explorable on the real 67-pulsar sky distribution.

# 4. Static pulsar-navigation measurement model

## 4.1 Linearized timing equation

For pulsar $a$,

$$
r_a = \Delta t + \frac{\hat{\mathbf p}_a\cdot\Delta\mathbf r}{c}+\epsilon_a,
$$

where $\Delta t$ is the observer clock offset, $\Delta\mathbf r$ is the observer position correction, $c$ is the speed of light, and $\epsilon_a$ is measurement noise.

Multiplying by $c$ gives a range-like form,

$$
y_a = c\Delta t+\hat{\mathbf p}_a\cdot\Delta\mathbf r+\eta_a.
$$

Define

$$
\mathbf x=
\begin{bmatrix}
c\Delta t & \Delta x & \Delta y & \Delta z
\end{bmatrix}^T,
$$

and one row of the design matrix

$$
\mathbf A_a=
\begin{bmatrix}
1 & p_{ax} & p_{ay} & p_{az}
\end{bmatrix}.
$$

Stacking all selected pulsars gives

$$
\mathbf y=\mathbf A\mathbf x+\boldsymbol\eta.
$$

## 4.2 Weighted least squares

With diagonal weight matrix $\mathbf W$,

$$
\hat{\mathbf x}=(\mathbf A^T\mathbf W\mathbf A)^{-1}
\mathbf A^T\mathbf W\mathbf y.
$$

For equal weights, $\mathbf W=\mathbf I$. For the exploratory NG15 mode, $\mathbf W=\mathrm{diag}(w_i^{\mathrm{reg}})$.

## 4.3 Formal covariance

If the reference range-noise scale is $\sigma_{\mathrm{range}}$,

$$
\mathbf C_x=\sigma_{\mathrm{range}}^2
(\mathbf A^T\mathbf W\mathbf A)^{-1}.
$$

The $3\times3$ spatial block is

$$
\mathbf C_r=\mathbf C_x[\Delta x,\Delta y,\Delta z].
$$

Its eigendecomposition

$$
\mathbf C_r\mathbf v_i=\lambda_i\mathbf v_i
$$

defines the formal 1-sigma uncertainty ellipsoid with principal semi-axes

$$
a_i=\sqrt{\lambda_i}.
$$

The browser renders this ellipsoid for interactive uncertainty interpretation.

## 4.4 Geometry metrics

The application reports a weighted PDOP-like quantity based on the position block of the inverse normal matrix and a condition metric for the normal equations. A generic weighted position dilution metric is

$$
\mathrm{PDOP}_W=\sqrt{\mathrm{tr}\left(
[(\mathbf A^T\mathbf W\mathbf A)^{-1}]_{rr}
\right)}.
$$

Large PDOP or a large spectral condition number indicates poor geometry / numerical sensitivity.

# 5. Pulsar selection strategies

The current software exposes four selection strategies.

## 5.1 D-optimal geometry

A D-optimal subset seeks to maximize information volume, equivalently

$$
\max_{\mathcal S}\;\log\det(\mathbf A_{\mathcal S}^T\mathbf A_{\mathcal S}).
$$

The implementation uses an initial pivoted-QR style seed and greedy log-determinant improvement.

## 5.2 Hybrid geometry x proxy sensitivity

For weighted selection,

$$
\max_{\mathcal S}\;\log\det(
\mathbf A_{\mathcal S}^T\mathbf W_{\mathcal S}\mathbf A_{\mathcal S}).
$$

The top 12 hybrid ordering in the current data is:

1. J2043+1711
2. J1640+2224
3. J1600-3053
4. J0645+5158
5. J2317+1439
6. J0740+6620
7. J1909-3744
8. J1024-0719
9. J2010-1323
10. J0613-0200
11. J1713+0747
12. J1614-2230

## 5.3 Proxy-only and random baselines

The proxy-only strategy ranks sources by the PTA sensitivity proxy. A random strategy provides a deliberately weak baseline for geometric comparison and failure studies.

# 6. Pulsar-loss experiments

The application can remove pulsars according to several policies:

- random dropout;
- loss of the strongest proxy-weighted sources;
- loss of the best geometry contributors.

A sweep records formal 3-D position uncertainty against number of lost sources. This separates two qualitatively different failure mechanisms:

1. losing individually informative measurements; and
2. destroying directional geometry.

The second is often more damaging than simple source count would imply.

# 7. Dynamic navigation model

## 7.1 State vector

The dynamic state is

$$
\mathbf x_k=
\begin{bmatrix}
x & y & z & v_x & v_y & v_z & c\Delta t & c\dot{\Delta t}
\end{bmatrix}^T.
$$

For sample interval $\Delta t_s$, the constant-velocity / constant-clock-drift transition is

$$
\mathbf x_{k+1}=\mathbf F\mathbf x_k+\mathbf w_k,
$$

with

$$
\mathbf F=
\begin{bmatrix}
1&0&0&\Delta t_s&0&0&0&0\\
0&1&0&0&\Delta t_s&0&0&0\\
0&0&1&0&0&\Delta t_s&0&0\\
0&0&0&1&0&0&0&0\\
0&0&0&0&1&0&0&0\\
0&0&0&0&0&1&0&0\\
0&0&0&0&0&0&1&\Delta t_s\\
0&0&0&0&0&0&0&1
\end{bmatrix}.
$$

## 7.2 Process covariance used in the controlled benchmarks

For each position/velocity axis, a white-acceleration discretization is used:

$$
\mathbf Q_{pv}=\sigma_a^2
\begin{bmatrix}
\Delta t_s^4/4 & \Delta t_s^3/2\\
\Delta t_s^3/2 & \Delta t_s^2
\end{bmatrix}.
$$

A corresponding clock-offset / clock-drift block is used with its own process scale.

In the main maneuver benchmarks,

$$
\sigma_a=10^{-7},
$$

in the internal state units and $\Delta t_s=600$ s. These are controlled benchmark parameters, not mission-certified process-noise constants.

## 7.3 WLS as the measurement layer

At each time step, pulsar measurements are first combined into an instantaneous WLS estimate

$$
\mathbf z_k=
\begin{bmatrix}
\hat x_{WLS} & \hat y_{WLS} & \hat z_{WLS} & c\widehat{\Delta t}_{WLS}
\end{bmatrix}^T.
$$

The Kalman measurement model is

$$
\mathbf z_k=\mathbf H\mathbf x_k+\mathbf v_k,
$$

where $\mathbf H$ selects $x,y,z,c\Delta t$ from the eight-state vector. The measurement covariance $\mathbf R$ is propagated from the WLS normal matrix.

This architecture is computationally convenient for a browser and provides a clean hierarchy:

$$
\boxed{\text{pulsar delays} \rightarrow \text{WLS fix} \rightarrow \text{temporal filter}}.
$$

# 8. Fixed Kalman filter

The standard prediction/update is

$$
\hat{\mathbf x}_k^- = \mathbf F\hat{\mathbf x}_{k-1}^+,
$$

$$
\mathbf P_k^- = \mathbf F\mathbf P_{k-1}^+\mathbf F^T+\mathbf Q,
$$

$$
\boldsymbol\nu_k=\mathbf z_k-\mathbf H\hat{\mathbf x}_k^-,
$$

$$
\mathbf S_k=\mathbf H\mathbf P_k^-\mathbf H^T+\mathbf R,
$$

$$
\mathbf K_k=\mathbf P_k^-\mathbf H^T\mathbf S_k^{-1},
$$

$$
\hat{\mathbf x}_k^+=\hat{\mathbf x}_k^-+\mathbf K_k\boldsymbol\nu_k.
$$

In a matched constant-velocity benchmark, the median RMS position error decreased from

$$
3.4398\;\mathrm{km}\quad (WLS)
$$

to

$$
1.0749\;\mathrm{km}\quad (Kalman),
$$

which is a **68.75% RMS reduction**.

The benchmark also exposed a central limitation: temporal memory helps only while the dynamic model remains credible.

# 9. Adaptive Kalman branch

## 9.1 v0.5.3: instantaneous NIS adaptation

The normalized innovation squared is

$$
\mathrm{NIS}_k=\boldsymbol\nu_k^T\mathbf S_k^{-1}\boldsymbol\nu_k.
$$

The v0.5.3 controlled rule is

$$
\mathrm{NIS}_k>18.47
\quad\Rightarrow\quad
\mathbf Q_k=10^5\mathbf Q_{nom}
$$

for the adaptive update.

### Controlled impulse benchmark

Conditions:

- 20 hybrid-selected pulsars;
- NG15 proxy weights;
- timing-noise scale $\sigma=20\,\mu$s;
- $\Delta t_s=600$ s;
- 120 samples;
- maneuver at sample 50;
- $\Delta\mathbf v=[+0.04,-0.03,+0.02]$ km/s;
- 300 random seeds.

![Impulsive maneuver benchmark.](assets/navigation_maneuver_benchmark.png)

| Metric | WLS | Fixed KF | NIS adaptive KF |
|---|---:|---:|---:|
| Median RMS position error | 3.475 km | 21.632 km | **1.614 km** |
| Median P95 error | 5.668 km | 64.183 km | **2.812 km** |
| Median maximum error | 7.569 km | 74.156 km | **4.784 km** |

Relative to the fixed KF, the adaptive method reduced:

- RMS error by **92.54%**;
- P95 error by **95.62%**;
- maximum error by **93.55%**.

Relative to WLS, the adaptive method reduced RMS by **53.54%**.

The fixed filter required a median of 25 samples, or approximately 4.17 h at 600 s/sample, to regain less than 5 km error for three consecutive samples. The adaptive filter met that recovery criterion immediately in the median benchmark.

### Nominal cost

In a no-maneuver benchmark:

- fixed KF median RMS: 1.401 km;
- adaptive KF median RMS: 1.405 km;
- adaptive penalty: 0.276%;
- false-trigger step rate: 0.0639%.

Thus the adaptive rule gave a large model-mismatch benefit at small matched-model cost.

## 9.2 v0.5.4: robustness map

The single-case result was not treated as sufficient evidence. The method was swept over

$$
N_{psr}=4,8,12,20,40,
$$

$$
\sigma=5,10,20,50,100\;\mu s,
$$

and

$$
|\Delta v|=0.005,0.010,0.020,0.040,0.080\;\mathrm{km/s}.
$$

This gives 125 operating points, with 40 realizations per condition.

A strict **ROBUST** point required all of:

1. at least 50% RMS reduction relative to fixed KF;
2. adaptive RMS no worse than WLS; and
3. at least 95% maneuver detection.

Results:

- 94/125 = **75.2% ROBUST**;
- 31/125 ACCEPTABLE;
- zero DEGRADED;
- zero FAILURE under the instantaneous-maneuver grid;
- adaptive KF beat WLS in 100% of the instantaneous conditions tested.

The dominant variable was maneuver magnitude. Strict robust fractions were approximately:

- $|\Delta v|=0.005$ km/s: 0%;
- 0.010 km/s: 76%;
- $\ge 0.020$ km/s: 100%.

![Representative robustness map for 20 pulsars.](assets/robustness_map_n20.png)

The gradual-thrust pilot exposed a genuine limitation: small velocity changes spread over many samples may never produce a decisive instantaneous innovation excursion.

## 9.3 v0.5.5: Hybrid Adaptive Kalman 2.0

To preserve impulse detection while adding memory for gradual mismatch, v0.5.5 retained the fast NIS channel and added a CUSUM-like slow channel:

$$
g_k=\max\left(0,g_{k-1}+\frac{\mathrm{NIS}_k}{4}-1.40\right).
$$

If

$$
g_k>5,
$$

then the slow channel applies

$$
\mathbf Q_k=10^3\mathbf Q_{nom}
$$

for the adaptive update and resets the accumulator. The fast channel remains

$$
\mathrm{NIS}>18.47 \Rightarrow \mathbf Q_k=10^5\mathbf Q_{nom}.
$$

![Adaptive method progression.](assets/adaptive_method_progression.png)

### Key 300-seed results

| Scenario | WLS RMS | Fixed KF | Threshold adaptive | Hybrid adaptive |
|---|---:|---:|---:|---:|
| Nominal | 3.475 | **1.401** | 1.405 | 1.405 |
| Tiny/slow: 0.0025 km/s over 40 | 3.475 | **1.533** | 1.558 | 1.558 |
| Small gradual: 0.005 km/s over 40 | 3.475 | 1.860 | 1.846 | **1.747** |
| Medium gradual: 0.020 km/s over 24 | 3.475 | 6.181 | 1.919 | **1.862** |
| Large impulse: 0.040 km/s over 1 | 3.475 | 16.096 | **1.602** | 1.603 |

For the small gradual case, Hybrid Adaptive 2.0 improved RMS by:

- **5.39%** relative to the threshold-only adaptive method;
- **6.07%** relative to fixed KF;
- **49.74%** relative to WLS.

Across a 25-case magnitude-duration envelope with 80 seeds per condition, the hybrid method:

- beat threshold-only adaptive in **84%** of cases;
- beat fixed KF in **92%**;
- beat WLS in **100%**;
- had a median improvement of **55.70%** relative to fixed KF.

The remaining failure corner was a very small, very slow maneuver, where the fixed model remained slightly better.

## 9.4 v0.5.6: continuous innovation-adaptive candidate - rejected

A continuous innovation-adaptive method was tested to determine whether the last tiny/slow corner could be solved without changing the dynamic state model. A normalized innovation EWMA was used:

$$
\bar I_k=(1-\alpha)\bar I_{k-1}+\alpha\frac{\mathrm{NIS}_k}{4},
$$

with $\alpha=0.12$ for the best candidate. Motion-process covariance was scaled continuously above a deadband, while the fast impulse gate was retained.

The candidate did improve several gradual/impulsive scenarios by about 1-3% relative to the hybrid method. However, its target tiny/slow improvement was only about 0.05% relative to fixed KF in a 200-seed audit, changed sign under an independent deadband sweep, and required adaptive activity in 83.5% of nominal runs.

The decision was therefore:

$$
\boxed{\text{CONTINUOUS INNOVATION-ADAPTIVE CANDIDATE: REJECTED}}.
$$

The accepted adaptive-Q baseline remains **Hybrid Adaptive Kalman 2.0**.

This rejection is part of the scientific result. It identifies a practical convergence point at which additional $Q$ tuning produces diminishing returns and the remaining limitation is more plausibly a state-model problem (missing acceleration dynamics) than a threshold problem.

# 10. Mission scenarios and data generation

## 10.1 Visual mission modes

The application contains illustrative Earth-to-Moon and Earth-to-Mars scenarios. Three views are designed for complementary interpretation:

- solar-system / transfer view;
- spacecraft-centered chase view;
- pulsar-navigation sky view.

The celestial sphere remains visible as a conceptual external reference. Selected pulsars are highlighted, and animated signal traces show how independent directions contribute to a navigation state update.

## 10.2 Mission caveat

The mission paths are intentionally schematic and use compressed visual scales. They are not numerical Lambert transfers or integrated ephemerides. The scientific purpose is to visualize how pulsar-derived measurements can update a moving state estimate, not to claim a mission-design solution.

## 10.3 Reproducible data exports

Each mission run can generate downloadable datasets. The state-history table includes, among other fields:

- run and sample identifiers;
- mission and phase;
- elapsed mission time;
- true position and velocity;
- WLS position;
- Kalman position;
- true/WLS/Kalman clock offset;
- WLS and Kalman position error;
- formal Kalman 3-D uncertainty;
- distance to target;
- active pulsar count;
- PDOP and condition metric;
- timing-noise setting;
- weighting mode;
- random seed.

The long-form pulsar-measurement table records one pulsar per time sample and contains:

- pulsar identifier;
- direction-vector components;
- ecliptic longitude/latitude;
- weight and synthetic sigma;
- observed delay;
- noise-free model delay;
- injected measurement noise.

The complete JSON export includes metadata, state history, pulsar measurements, and the 67-source catalog.

A reproducible pseudo-random seed is included so that identical settings can regenerate the same synthetic realization.

# 11. PTA network simulator

## 11.1 Synthetic covariance model

The PTA module uses a deliberately transparent covariance mixture

$$
\boldsymbol\Sigma
=A_M^2\mathbf J
+A_D^2\mathbf D
+A_{HD}^2\boldsymbol\Gamma_{HD}
+A_N^2\mathbf I.
$$

For pulsar pair $(a,b)$:

- monopole: $J_{ab}=1$;
- dipole: $D_{ab}=\cos\zeta_{ab}=\hat{\mathbf p}_a\cdot\hat{\mathbf p}_b$;
- Hellings-Downs: $\Gamma_{HD}(\zeta_{ab})$;
- independent noise: identity contribution.

For distinct pulsars, the standard Hellings-Downs angular function is

$$
\Gamma_{HD}(\zeta)=\frac{3}{2}x\ln x-\frac{1}{4}x+\frac{1}{2},
$$

where

$$
x=\frac{1-\cos\zeta}{2}.
$$

The diagonal convention is handled separately in covariance construction.

## 11.2 Joint simulation

Correlated samples are generated by a Cholesky factorization

$$
\boldsymbol\Sigma=\mathbf L\mathbf L^T,
$$

followed by

$$
\mathbf r(t)=\mathbf L\mathbf z(t),\qquad
\mathbf z\sim\mathcal N(0,\mathbf I).
$$

All pulsars therefore receive a simultaneous network realization rather than independent deterministic waveforms.

The application can generate 16-512 simultaneous samples and compute empirical covariance/correlation for all

$$
\binom{67}{2}=2211
$$

unique pulsar pairs.

## 11.3 Spatial-component fit

The educational simulator can fit the off-diagonal empirical pair structure against monopole, dipole, and HD templates. This is a useful visual and regression diagnostic but is **not** a replacement for modern PTA optimal-statistic or Bayesian pipelines, which include pulsar-specific noise, spectral covariance, timing-model marginalization, and uncertainty propagation.

# 12. Network modal analysis

## 12.1 Residual matrix

For $N_p$ active pulsars and $N_t$ samples, network residuals are arranged as

$$
\mathbf R\in\mathbb R^{N_p\times N_t},
$$

where each row corresponds to one pulsar and each column to a common epoch/sample.

## 12.2 Singular-value decomposition

The decomposition

$$
\mathbf R=\mathbf U\boldsymbol\Sigma\mathbf V^T
$$

separates spatial patterns from temporal coefficients.

Mode-$j$ energy fraction is

$$
E_j=\frac{\sigma_j^2}{\sum_i\sigma_i^2}.
$$

The interface also reports the number of modes required to reach a target cumulative energy such as 90%.

## 12.3 Physical template similarities

Let $\boldsymbol\phi_1$ be the leading normalized spatial mode.

A monopole unit template is proportional to

$$
\mathbf m=[1,1,\ldots,1]^T.
$$

Monopole similarity is a normalized absolute projection,

$$
S_M=\frac{|\boldsymbol\phi_1^T\mathbf m|}
{\|\boldsymbol\phi_1\|\,\|\mathbf m\|}.
$$

For dipolar structure, define the $N_p\times3$ geometry matrix

$$
\mathbf G=
\begin{bmatrix}
p_{1x}&p_{1y}&p_{1z}\\
\vdots&\vdots&\vdots\\
p_{N_px}&p_{N_py}&p_{N_pz}
\end{bmatrix}.
$$

The projector into the dipole subspace is

$$
\mathbf P_D=\mathbf G(\mathbf G^T\mathbf G)^{-1}\mathbf G^T,
$$

and a normalized dipole similarity can be written

$$
S_D=\frac{\|\mathbf P_D\boldsymbol\phi_1\|}
{\|\boldsymbol\phi_1\|}.
$$

These quantities are **similarities/projections, not probabilities** and do not need to sum to one.

Synthetic checks at relative noise $\sigma=0.5$ produced median similarities of approximately:

- 99.82% for an injected monopole;
- 99.48% for an injected X-dipole;
- 99.65% to the dipole subspace for a rotating dipole.

## 12.4 Temporal coefficient

The leading modal time series is

$$
a_1(t)=\boldsymbol\phi_1^T\mathbf R(t).
$$

A conventional FFT provides a transparent reference frequency estimate.

# 13. Hankel-HODMD formulation

## 13.1 Delay embedding

Given a scalar modal coefficient sequence $a_k$, a delay/Hankel matrix of order $d$ is constructed, schematically,

$$
\mathbf H=
\begin{bmatrix}
a_1&a_2&\cdots&a_m\\
a_2&a_3&\cdots&a_{m+1}\\
\vdots&\vdots&\ddots&\vdots\\
a_d&a_{d+1}&\cdots&a_{m+d-1}
\end{bmatrix}.
$$

The HODMD implementation uses the dominant SVD subspace of this delay matrix and estimates a reduced shift operator between consecutive embedded coordinates.

If $\lambda_k$ is an eigenvalue of the reduced shift operator, then for sample interval $\Delta t$

$$
\delta_k=\frac{\ln|\lambda_k|}{\Delta t},
$$

$$
\omega_k=\frac{\arg\lambda_k}{\Delta t},
$$

and the oscillation period is

$$
T_k=\frac{2\pi}{|\omega_k|}.
$$

Complex-conjugate eigenpairs represent oscillatory modes.

## 13.2 Rank as model order

The software allows retained rank

$$
r=2,4,6,8.
$$

A real oscillation generally corresponds to one complex-conjugate pair, so a two-frequency signal requires at least two such pairs, motivating $r=4$ as the minimal matched order in the controlled benchmark.

## 13.3 Two-frequency benchmark

Injected periods:

$$
T_1=30.5\;\text{samples},\qquad T_2=17.3\;\text{samples},
$$

with secondary amplitude ratio 0.45, $N_t=192$, delay order $d=32$, relative noise $\sigma=0.5$, and 300 random seeds.

Results:

| Method/order | Valid two-frequency recovery | Median period-set error |
|---|---:|---:|
| Hankel-HODMD $r=2$ | 0% | not applicable |
| Hankel-HODMD $r=4$ | **100%** | **0.695%** |
| Two-peak FFT | applicable | 2.906% |

Thus rank-4 HODMD reduced the median period-set error by approximately **76.1%** relative to the two-peak FFT reference.

## 13.4 Reconstruction and overfitting

The clean-signal benchmark computes

$$
\epsilon_{rec}=
\frac{\|s-\hat s_r\|_2}{\|s\|_2}.
$$

Median values were:

| Representation | Median clean-signal reconstruction error |
|---|---:|
| Raw noisy signal | 64.15% |
| Rank 2 | 41.575% |
| **Rank 4** | **21.674%** |
| Rank 6 | 28.512% |
| Rank 8 | 33.744% |

![Rank selection and reconstruction error.](assets/hodmd_rank_reconstruction.png)

Rank 4 reduced reconstruction error by **47.87%** relative to rank 2 and **66.21%** relative to the unfiltered noisy signal. Higher rank captured more algebraic degrees of freedom but increasingly reconstructed noise.

The methodological conclusion is

$$
\boxed{\text{more retained modes} \neq \text{better physical model}}.
$$

# 14. Benchmark governance and version traceability

A core contribution of the software-development process is a persistent benchmark history. Selected milestones are summarized below.

| Version | Method | Benchmark | Main result | Decision |
|---|---|---|---|---|
| v0.3 | WLS | zero-noise static | near machine-precision recovery | baseline accepted |
| v0.4 | Kalman | matched constant velocity | 68.75% RMS reduction vs WLS | accepted |
| v0.5 | SVD | monopole/dipole synthetic | >99% template similarity | accepted |
| v0.5.1 | Hankel-HODMD r2 | one-frequency noisy | 0.962% median period error | accepted as enhanced temporal estimator |
| v0.5.2 | HODMD r4 | two frequencies | 100% valid, 0.695% period-set error | accepted |
| v0.5.3 | NIS adaptive KF | impulsive $\Delta v$ | 92.54% RMS reduction vs fixed KF | accepted |
| v0.5.4 | robustness audit | 125 operating points | 75.2% strict ROBUST | method domain mapped |
| v0.5.5 | NIS+CUSUM hybrid | gradual envelope | beats fixed KF in 92% of 25 cases | accepted adaptive baseline |
| v0.5.6 | continuous adaptive Q | tiny/slow target | marginal/non-robust gain; high nominal activity | **rejected** |

The full machine-readable history is retained in `BENCHMARK_HISTORY.csv` together with per-seed benchmark files.

# 15. Verification and validation philosophy

The software uses several levels of verification.

## 15.1 Mathematical/numerical checks

- rank-4 observability of the static linear system;
- zero-noise WLS recovery;
- positive-definite covariance construction for synthetic PTA draws;
- controlled-template recovery for monopole/dipole modes;
- injected-frequency recovery for HODMD;
- independent Monte Carlo ensembles for performance metrics.

## 15.2 Browser implementation checks

During development, a discrepancy between offline and browser HODMD results exposed an insufficient eigensolver for larger Hankel matrices. The browser implementation was upgraded to a more accurate cyclic Jacobi eigensolver for the Hankel subspace. This incident is retained as a useful example of why algorithm validation must include the actual deployed numerical implementation rather than only an offline reference code.

## 15.3 Negative results are retained

The v0.5.6 continuous adaptive candidate is deliberately preserved as a rejected method. Retaining negative findings prevents repeated rediscovery of the same parameter tradeoff and provides a clearer audit trail for future contributors.

# 16. Current scientific limitations

## 16.1 Navigation measurement fidelity

The navigation layer currently begins from synthetic time/range delays with prescribed noise. A flight-grade XNAV analysis would need to model or ingest:

- X-ray photon event streams;
- detector collecting area and background;
- pulse-profile templates;
- barycentric time transformations;
- pulse phase / TOA estimation uncertainty;
- source timing-model errors;
- clock and ephemeris errors;
- relativistic corrections.

## 16.2 Mission dynamics

Moon and Mars trajectories are explanatory visualizations rather than numerically integrated high-fidelity astrodynamics. A navigation-performance paper should use JPL ephemerides / SPICE-like states and gravitational/perturbation dynamics appropriate to the mission phase.

## 16.3 PTA inference fidelity

The PTA module is a covariance laboratory. Scientific PTA inference requires a more complete treatment of pulsar-specific red/white noise, timing-model fits, spectral covariance, pair covariance, and joint uncertainty. Modern MCOS/Bayesian approaches should be the comparison standard before any claim of new astrophysical inference.

## 16.4 Radio PTA versus X-ray navigation

A real NANOGrav timing data product is generated from terrestrial radio observations and transformed with Earth/SSB timing models. It is not equivalent to an onboard spacecraft X-ray measurement. The current shared network is therefore a **cross-domain geometry/test network**, not a statement that the same detector observes the same data product.

## 16.5 Current documentation harmonization

The v0.5.6 package inherits some internal Markdown headings from earlier releases (for example, older version labels in README/METHODS). Before a public tagged release, all version metadata, `CITATION.cff`, README, methods, data dictionary, and benchmark filenames should be harmonized and checked automatically in CI.

# 17. Literature review methodology

A broad state-of-the-art search was conducted on 27 August 2026 across scholarly indexes and general web search, prioritizing primary papers, NASA/JPL documentation, journal publishers, and project documentation.

Search themes included:

- `X-ray pulsar navigation`, `XNAV`, `pulsar navigation Kalman`, `adaptive Kalman pulsar navigation`;
- `pulsar selection`, `PDOP`, `weighted DOP`, `XNAV geometry`;
- `OpenXNAV`, `PLANTS`, `pulsar navigation simulator`, `hardware in the loop`;
- `pulsar timing array monopole dipole Hellings-Downs`, `multiple correlation optimal statistic`;
- `SVD pulsar`, `Hankel pulsar`, `dynamic mode decomposition pulsar`, `HODMD pulsar timing array`;
- recent 2025-2026 XNAV phase-delay, adaptive filtering, experimental validation, and selection studies.

Exact scholarly queries for `"dynamic mode decomposition" pulsar` and `"HODMD" "pulsar timing array"` returned no directly matching records in the searches performed. This is **not proof that no such work exists**; it is only evidence that a directly comparable HODMD-on-PTA-network paper was not identified in this search.

This review is broad but is **not a registered systematic review**. Novelty claims should therefore be phrased conservatively.

# 18. State of the art and overlap with prior work

## 18.1 Pulsar navigation is established prior art

The concept is decades old. Downs (1974) analyzed interplanetary navigation with pulsating radio sources. Chester and Butman (1981) developed an X-ray pulsar navigation concept for three-dimensional spacecraft positioning. Sheikh and collaborators developed detailed XNAV measurement and recursive estimation frameworks in the 2000s and summarized the broader navigation/timing concept in 2011.

SEXTANT/NICER then demonstrated autonomous X-ray pulsar navigation in orbit in 2017, reaching less than 10 km RSS error within about 7.5 h in the first autonomous demonstration.

**Implication:** Cosmic GPS must not claim novelty for the concept of GPS-like pulsar navigation, absolute spacecraft position from pulsar timing, or Kalman-based state estimation.

## 18.2 Open pulsar-navigation simulation already exists

The Johns Hopkins Applied Physics Laboratory's **OpenXNAV** is an open-source modular toolkit for high-fidelity X-ray pulsar event simulation, with pulsar querying, mission planning, timing/event generation, and optional hardware-in-the-loop capability. Its predecessor PLANTS was published in IEEE/ION PLANS 2023.

**Implication:** the project is not novel merely because it is an open pulsar-navigation simulator or because it contains a mission planner/trajectory visualization.

## 18.3 Pulsar selection and DOP are established

Prior XNAV work has explicitly studied visibility, source quality, geometry, Cramer-Rao limits, and weighted dilution of precision. A 2026 Acta Astronautica study integrates pulsed flux, geometry spread, visibility, timing stability, NICER-derived noise, and EKF navigation in LEO and an Earth-Jupiter scenario.

**Implication:** D-optimal/PDOP selection by itself is not a publishable novelty. The exploratory use of a NANOGrav low-frequency network-sensitivity proxy *combined with* navigation geometry is more unusual, but must be justified as a cross-domain experiment rather than an X-ray sensor model.

## 18.4 Adaptive navigation filters are mature prior art

Examples include:

- an adaptive EKF for Mars XNAV (Wei et al., 2013);
- EMD-based adaptive measurement-noise estimation (Li et al., 2017);
- VMD-based adaptive cubature Kalman filtering (Yang et al., 2022);
- Q-learning EKF covariance selection for deep-space cruise (Tao et al., 2024);
- adaptive UKF with state-based process-noise detection (Zhang et al., 2025).

**Implication:** NIS-triggered covariance inflation is not inherently a new XNAV idea. The project contribution is better framed as a transparent **method-comparison and operating-envelope benchmark**, especially the retained negative result and convergence audit.

## 18.5 Hankel/SVD pulsar signal processing now has direct prior art

Xie et al. (2026) published an X-ray pulsar phase-delay estimator based on Hankel embedding, SVD subspace reconstruction, and phase-domain estimation, validated with NICER and XPNAV-1 data.

**Implication:** a claim such as "first use of Hankel-SVD for pulsars" would be incorrect. Our distinct use is the application of SVD/HODMD to a **multichannel network residual matrix** for shared spatial-temporal modes, rather than single-pulsar pulse-profile phase-delay estimation.

## 18.6 HODMD itself is established

Le Clainche and Vega (2017) introduced Higher Order Dynamic Mode Decomposition for periodic, quasiperiodic, transient, and time-lagged dynamics.

**Implication:** the algorithm is prior art. The potentially distinctive research question is whether HODMD provides useful, interpretable decomposition of a pulsar residual network after spatial-mode separation.

## 18.7 Monopole/dipole/Hellings-Downs separation is established PTA practice

PTA literature has long recognized:

- terrestrial time-standard errors as monopolar correlations;
- Solar-System-barycenter/ephemeris errors as dipolar correlations;
- gravitational-wave backgrounds as Hellings-Downs/quadrupolar pair correlations.

Madison et al. demonstrated simultaneous extraction of clock, ephemeris, and GW components. The noise-marginalized optimal statistic compared monopole/dipole/HD signatures, and the multiple-correlation optimal statistic (MCOS) was introduced to fit several spatial correlations simultaneously. NANOGrav's 15-year analyses explicitly used such multiple-correlation tools.

**Implication:** the PTA module's M/D/HD decomposition is educational/methodological, not a novel astrophysical statistic.

## 18.8 PTA pulsar ranking also has relevant prior art

Speri et al. studied PTA pulsar ranking using SNR and spatial-correlation decoupling, including monopolar, dipolar, and HD signatures. This is conceptually close to the project's theme that individual pulsar quality and network geometry are not identical optimization objectives.

**Implication:** the project's cross-domain navigation-versus-PTA selection comparison is interesting, but a paper must explicitly distinguish it from prior PTA subset optimization.

# 19. Novelty matrix

| Project element | Prior art status | Current novelty assessment | What would make it publishable |
|---|---|---|---|
| Pulsar-based PNT geometry | mature | not novel | use as foundation only |
| WLS position+clock solution | mature | not novel | reproducible baseline |
| PDOP / geometry selection | mature | not novel | cross-domain comparison only |
| Open interactive mission simulator | OpenXNAV/PLANTS precedent | limited novelty | browser accessibility + integrated analytics + reproducibility |
| NG15 PTA proxy as navigation weight | no direct equivalent identified | **potentially distinctive exploratory idea** | justify mapping, sensitivity study, compare with X-ray-realistic weights |
| WLS -> KF -> adaptive benchmark chain | filtering prior art | **distinctive benchmarking framework**, not algorithm invention | reproducible operating envelopes and baselines |
| NIS+CUSUM Hybrid Adaptive 2.0 | related adaptive methods exist | possibly incremental | compare against AEKF/UKF/Singer/IMM on X-ray-realistic data |
| M/D/HD network simulator | mature PTA prior art | not novel | educational integration |
| SVD spatial network modes | generic SVD/PCA mature | potentially useful integration | compare to MCOS/harmonic methods on realistic PTA simulations |
| Hankel-SVD for pulsar signals | direct 2026 prior art | not novel generically | emphasize network residual use, not pulse-profile phase delay |
| HODMD on multichannel pulsar residual network | no direct match identified in search | **potentially distinctive** | formal synthetic+real-data study, uncertainty, comparison against FFT/AR/SSA |
| Browser PNT + PTA + HODMD + data export | no direct equivalent identified | **strong software-integration novelty** | polish, tests, API/data schema, documentation, external use case |
| Versioned accept/reject benchmark governance | generic software practice but unusual in XNAV demos | **strong methodological/reproducibility contribution** | automate CI benchmarks, archived releases, external reproduction |

# 20. Is the work sufficiently innovative and publishable?

## 20.1 Short answer

**Yes, potentially publishable - but the strongest present case is a research-software / computational-methods contribution, not a claim of a fundamentally new XNAV estimator.**

## 20.2 Strongest defensible publication thesis now

A defensible paper thesis would be approximately:

> We present an open browser-based laboratory that unifies pulsar-navigation geometry and dynamic state estimation with PTA-inspired correlated-network diagnostics and modal analysis. The platform exposes reproducible data products and uses a versioned benchmark-governance process to quantify algorithmic gains, operating envelopes, and rejected candidates.

The paper could then demonstrate:

1. geometry-versus-sensitivity subset tradeoffs on a real 67-pulsar sky distribution;
2. WLS/Kalman/adaptive failure and recovery under controlled maneuvers;
3. spatial-template recovery of injected monopole/dipole network modes;
4. multi-frequency Hankel-HODMD recovery and rank-selection/overfitting behavior;
5. end-to-end data export and reproducibility.

## 20.3 Claims that are not yet strong enough

The current evidence is insufficient for claims such as:

- "new operational XNAV architecture outperforming state of the art";
- "new PTA detection statistic";
- "new HODMD algorithm";
- "first Hankel-SVD pulsar method";
- "realistic Moon/Mars pulsar-navigation accuracy".

## 20.4 What is needed for a stronger navigation paper

Before targeting a navigation journal on algorithmic performance, add:

1. a physically realistic X-ray photon/TOA measurement layer, preferably interoperable with OpenXNAV or validated against NICER-like event statistics;
2. ephemeris-grade dynamics and realistic maneuver profiles;
3. comparison against published adaptive EKF/UKF approaches and at least an acceleration-state/Singer baseline;
4. source-selection comparison using actual X-ray flux/profile/background parameters;
5. calibration against SEXTANT/NICER published performance or public observations;
6. uncertainty consistency tests (NIS/NEES coverage), not only RMSE;
7. computational-cost metrics appropriate to onboard implementation.

## 20.5 What is needed for a stronger PTA/modal paper

Before claiming a new PTA inference method:

1. apply the modal pipeline to realistic PTA residuals with pulsar-specific noise;
2. compare against MCOS and/or harmonic-basis spatial analyses;
3. propagate uncertainty in SVD/HODMD frequencies and spatial loadings;
4. test finite-sky leakage among monopole/dipole/HD components;
5. separate deterministic/common network modes from stochastic HD covariance correctly;
6. validate on public NANOGrav-like simulations before real-data interpretation.

# 21. Recommended publication pathway

## Stage A - software/methods release

The current project is closest to a publishable **research-software / computational laboratory** contribution. Appropriate venue classes include research-software journals, astronomy-computing journals, and reproducibility-oriented computational-methods venues.

Two venue types are especially relevant:

- **JOSS-like research-software review:** current 2026 JOSS guidance requires open-source, feature-complete research software with demonstrated research impact, tests, sustained public development history (the current screening guidance specifies more than six months), and good open-development practice. JOSS also warns that web tools need a testable scientific core or unusually rigorous software architecture/testing. Therefore JOSS should be considered a **future target after open development and refactoring**, not an immediate submission target.
- **Astronomy and Computing-like venue:** this scope is naturally aligned with astronomical software, simulation, visualization, data analysis, and computational methods. A longer technical/methods paper could fit this profile better than a short software note once the astronomical validation is strengthened.

A software paper should focus on:

- architecture and reproducibility;
- scientific use cases;
- benchmark governance;
- data-export schema;
- validation tests;
- relationship to OpenXNAV and PTA analysis software;
- explicit limitations.

Before a software-journal submission, the current single-page implementation should ideally separate the numerical/scientific core from the presentation layer into testable modules, add automated CI benchmarks, expose regression tests for the saved benchmark cases, and accumulate public research use and external feedback.

## Stage B - navigation research paper

After realistic X-ray event/TOA and mission dynamics are added, a separate paper can ask whether the proposed selection and adaptive-filter framework improves autonomous XNAV under model mismatch.

## Stage C - PTA/modal research paper

After realistic PTA simulations and statistical comparisons are added, a separate paper can evaluate SVD/HODMD as a network diagnostic for coherent temporal structures and finite-array spatial leakage.

Keeping those papers separated is preferable to forcing all topics into one novelty claim.

# 22. Roadmap after the v0.5.6 convergence point

The adaptive-$Q$ branch is considered mature. Permanent navigation baselines should remain:

1. WLS;
2. fixed constant-velocity KF;
3. threshold NIS adaptive KF;
4. Hybrid Adaptive Kalman 2.0.

The continuous adaptive candidate remains a documented rejection.

The next justified dynamics branch is to model acceleration explicitly rather than continuing to tune $Q$:

- acceleration-state Kalman filter;
- Singer correlated-acceleration model;
- IMM if a single model cannot cover cruise, impulses, and gradual maneuvers.

Every candidate should be evaluated against the same saved baselines and benchmark history.

For the modal branch, the next high-value steps are:

- multiple spatial modes, not only the leading mode;
- uncertainty/confidence intervals for modal frequencies;
- automated but conservative rank/order selection;
- realistic PTA noise and MCOS comparison;
- only later, classification/ML based on interpretable modal features.

# 23. Reproducibility package and repository integration

For repository discoverability, the public package should eventually contain a stable structure such as:

```text
/
  index.html
  README.md
  CITATION.cff
  LICENSE
  CHANGELOG.md
  ROADMAP.md
  docs/
    TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.md
    TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.pdf
    LITERATURE_NOVELTY_REVIEW_v0.5.6.md
    REFERENCES_v0.5.6.bib
  data/
    pulsar_catalog.csv
    benchmark_history.csv
  benchmarks/
    ... per-seed CSV files ...
```

Recommended metadata keywords include:

`pulsar navigation`, `XNAV`, `pulsar timing array`, `NANOGrav`, `Hellings-Downs`, `Kalman filter`, `adaptive filtering`, `HODMD`, `dynamic mode decomposition`, `scientific visualization`, `deep-space navigation`, `research software`.

A release should include a stable software DOI, semantic version, exact benchmark data, and a reproducible citation record. The public DOI should be updated only when the selected release is frozen.

# 24. Conclusion

Cosmic GPS / PTA Network Lab has evolved from an interactive pulsar-geometry visualization into a reproducible method-development environment. The scientifically important achievement is not a single headline algorithm. It is the construction of a common framework in which navigation geometry, state estimation, correlated network structure, modal analysis, data generation, and controlled benchmark governance can be inspected together.

The literature makes clear that the project must be positioned carefully. Pulsar navigation, adaptive Kalman filtering, open XNAV testbeds, PTA correlation templates, and Hankel/SVD pulsar processing all have substantial precedent. The current project's strongest potentially original aspect is the **integrated cross-domain laboratory and its network-modal / reproducibility workflow**, especially when HODMD is applied to multichannel residual-network structure rather than single-source pulse estimation.

The benchmark history also provides a credible research narrative: methods are added, stressed, mapped, and sometimes rejected. The v0.5.6 rejection of continuous adaptive covariance is therefore not a setback; it is evidence that the project has reached a meaningful convergence point for one algorithmic branch and can now advance to a physically different model class with a preserved quantitative baseline.

# References

1. Downs, G. S. (1974). *Interplanetary navigation using pulsating radio sources*. JPL Technical Report 32-1594 / NASA-CR-140398. https://ntrs.nasa.gov/citations/19740026037
2. Chester, T. J., & Butman, S. A. (1981). *Navigation Using X-Ray Pulsars*. The Telecommunications and Data Acquisition Progress Report 42-63. https://ntrs.nasa.gov/citations/19810018591
3. Sheikh, S. I., Pines, D. J., Ray, P. S., Wood, K. S., Lovellette, M. N., & Wolff, M. T. (2006). Spacecraft Navigation Using X-Ray Pulsars. *Journal of Guidance, Control, and Dynamics*, 29(1), 49-63.
4. Sheikh, S. I., & Pines, D. J. (2006). Recursive Estimation of Spacecraft Position and Velocity Using X-Ray Pulsar Time of Arrival Measurements. *NAVIGATION*, 53(3), 149-166.
5. Sheikh, S. I., Hanson, J. E., Graven, P. H., & Pines, D. J. (2011). Spacecraft Navigation and Timing Using X-ray Pulsars. *NAVIGATION*, 58, 165-186. https://doi.org/10.1002/j.2161-4296.2011.tb01799.x
6. Winternitz, L. M. B., Hassouneh, M. A., Mitchell, J. W., et al. (2018). SEXTANT X-Ray Pulsar Navigation Demonstration: Initial On-Orbit Results. NASA/NTRS. https://ntrs.nasa.gov/citations/20180001252
7. Wang, Y., Zheng, W., Zhang, S., et al. (2023). Review of X-ray pulsar spacecraft autonomous navigation. *Chinese Journal of Aeronautics*, 36(10), 44-63. https://doi.org/10.1016/j.cja.2023.03.002
8. Hasnain, S., Berkson, M., Maguire, S., Sun, E., & Zaback, K. (2023). Pulsar-Leveraged Autonomous Navigation Testbed System (PLANTS): A Low-Cost Software-Hardware Hybrid Testbed for Pulsar-Based Autonomous Navigation (XNAV) PNT Solutions. *IEEE/ION PLANS 2023*, 1286-1292. https://doi.org/10.1109/PLANS53410.2023.10139942
9. Johns Hopkins University Applied Physics Laboratory. *OpenXNAV - open-source modular toolkit for high-fidelity X-ray pulsar event simulation*. https://jhuapl.github.io/OpenXNAV/
10. Wei, E., Jin, S., Zhang, Q., Liu, J., Li, X., & Yan, W. (2013). Autonomous navigation of Mars probe using X-ray pulsars: Modeling and results. *Advances in Space Research*, 51(5), 849-857. https://doi.org/10.1016/j.asr.2012.10.009
11. Liang, H., Zhan, Y., & Yin, H. (2015). Research on Pulsars Selection for X-ray Pulsar Navigation System. *Journal of Electronics & Information Technology*. https://doi.org/10.11999/JEIT150328
12. Yang, J., Gao, S., Li, G., & Gao, Z. (2022). An adaptive cubature Kalman filtering algorithm based on variational mode decomposition for pulsar navigation. *IET Communications*, 16, 1982-1992. https://doi.org/10.1049/cmu2.12453
13. Tao, W., Zhang, J., Hu, H., et al. (2024). Intelligent navigation for the cruise phase of solar system boundary exploration based on Q-learning EKF. *Complex & Intelligent Systems*, 10, 2653-2672. https://doi.org/10.1007/s40747-023-01286-y
14. Zhang, W., Ma, X., Wang, S., Cui, P., & Ning, X. (2025). Adaptive unscented Kalman filter based on sequential state difference for spacecraft autonomous navigation during the approach phase. *Measurement*, 243, 116330. https://doi.org/10.1016/j.measurement.2024.116330
15. Chen, et al. (2026). Pulsar selection criteria and performance evaluation of autonomous X-ray pulsar navigation systems. *Acta Astronautica*, 246, 592-612. https://doi.org/10.1016/j.actaastro.2026.04.039
16. Xie, T., Ma, X., Cui, P., & Ning, X. (2026). X-ray pulsar phase-delay estimation: A Hankel-singular value decomposition subspace reconstruction approach. *Physical Review D*, 113, 063058. https://doi.org/10.1103/r6wb-vkqg
17. Le Clainche, S., & Vega, J. M. (2017). Higher Order Dynamic Mode Decomposition. *SIAM Journal on Applied Dynamical Systems*, 16(2), 882-925. https://doi.org/10.1137/15M1054924
18. Hellings, R. W., & Downs, G. S. (1983). Upper limits on the isotropic gravitational radiation background from pulsar timing analysis. *The Astrophysical Journal Letters*, 265, L39-L42.
19. Madison, D. R., Zhu, X.-J., Hobbs, G., et al. (2016). Versatile directional searches for gravitational waves with Pulsar Timing Arrays. *Monthly Notices of the Royal Astronomical Society*, 455, 3662-3673. https://doi.org/10.1093/mnras/stv2534
20. Vigeland, S. J., Islo, K., Taylor, S. R., & Ellis, J. A. (2018). Noise-marginalized optimal statistic: A robust hybrid frequentist-Bayesian statistic for the stochastic gravitational-wave background in pulsar timing arrays. *Physical Review D*, 98, 044003. https://doi.org/10.1103/PhysRevD.98.044003
21. Speri, L., Porayko, N. K., Falxa, M., Chen, S., Gair, J. R., Sesana, A., & Taylor, S. R. (2023). Quality over quantity: Optimizing pulsar timing array analysis for stochastic and continuous gravitational wave signals. *Monthly Notices of the Royal Astronomical Society*, 518, 1802-1817. https://doi.org/10.1093/mnras/stac3237
22. Sardesai, S. C., Vigeland, S. J., Gersbach, K. A., & Taylor, S. R. (2023). Generalized optimal statistic for characterizing multiple correlated signals in pulsar timing arrays. *Physical Review D*, 108, 124081. https://doi.org/10.1103/PhysRevD.108.124081
23. Agazie, G., et al. / NANOGrav Collaboration (2023). The NANOGrav 15-year Data Set: Evidence for a Gravitational-Wave Background. *The Astrophysical Journal Letters*, 951, L8. https://doi.org/10.3847/2041-8213/acdac6
24. Johnson, A. D., et al. / NANOGrav Collaboration. The NANOGrav 15-year gravitational-wave background methods. arXiv:2306.16223.
25. Allen, B., & Romano, J. D. (2025). Optimal Reconstruction of the Hellings and Downs Correlation. *Physical Review Letters*, 134, 031401. https://doi.org/10.1103/PhysRevLett.134.031401
26. Journal of Open Source Software. (2026). *Submitting a paper to JOSS - scope, significance, and pre-review screening criteria*. https://github.com/openjournals/joss/blob/main/docs/submitting.md
27. Astronomy and Computing editorial. (2013). *Astronomy and Computing: A new journal for the astronomical computing community*. *Astronomy and Computing*. https://www.sciencedirect.com/science/article/pii/S2213133712000029

# Appendix A. Benchmark file inventory

The v0.5.6 review package contains machine-readable benchmark files including:

- `BENCHMARK_HISTORY.csv`
- `BENCHMARK_ADAPTIVE_KALMAN_MANEUVER_300RUNS.csv`
- `BENCHMARK_ADAPTIVE_KALMAN_NOMINAL_300RUNS.csv`
- `ADAPTIVE_V2_KEY_SCENARIOS_300RUNS.csv`
- `ADAPTIVE_V2_MANEUVER_ENVELOPE_80RUNS.csv`
- `ROBUSTNESS_CUBE_v0.5.4.csv`
- `ROBUSTNESS_GRADUAL_THRUST_GRID.csv`
- `ROBUSTNESS_THRESHOLD_INFLATION_SWEEP_v0.5.4.csv`
- `CONTINUOUS_ADAPTIVE_AUDIT_200RUNS.csv`
- `CONTINUOUS_ADAPTIVE_DEADBAND_TRADEOFF_100RUNS.csv`

These files should be archived with any release that cites the numerical percentages in this report.

# Appendix B. Minimal reproducibility statement

A reproducible publication should report at least:

- software version / commit hash;
- selected pulsar set and weighting mode;
- measurement-noise scale;
- random seed or seed ensemble;
- sample interval and number of samples;
- dynamic model and process covariance;
- maneuver type, magnitude, direction, start, and duration;
- filter thresholds/adaptation parameters;
- SVD/HODMD delay order and retained rank;
- exact performance metric definition;
- number of Monte Carlo realizations.

# Appendix C. Suggested scientific claim language

Recommended:

> "We present an integrated, browser-based method-development laboratory for pulsar-navigation geometry, dynamic state estimation, PTA-inspired network correlations, and modal decomposition, with reproducible data export and versioned quantitative benchmarks."

Recommended for the HODMD component:

> "In the literature search performed for this work, we did not identify a directly comparable application of HODMD to a multichannel PTA-like pulsar residual network. We therefore treat this integration as potentially distinctive rather than claiming priority."

Avoid:

> "We invented pulsar GPS."

Avoid:

> "This is the first Hankel-SVD pulsar method."

Avoid:

> "The synthetic Moon/Mars errors are realistic flight accuracy."

Avoid:

> "Our simplified M/D/HD regression replaces PTA optimal-statistic/Bayesian inference."
