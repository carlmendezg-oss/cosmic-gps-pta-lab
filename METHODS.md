# Methods — v0.5.6

## Multi-rank Hankel-HODMD
The leading temporal coefficient `a1(t)` is embedded in a Hankel matrix with delay order `d`. The Hankel covariance is diagonalized and the first `r` left singular directions form a retained delay subspace.

A shift-invariance operator is estimated between consecutive rows of that subspace. Its eigenvalues are obtained from the characteristic polynomial and complex roots. Oscillatory conjugate pairs give frequency, period, and growth/decay estimates.

- `r=2`: one oscillatory conjugate pair.
- `r=4`: up to two oscillatory conjugate pairs.
- larger `r`: more temporal degrees of freedom, but increased risk of fitting noise.

## Reconstruction metrics
The retained Hankel energy is the fraction of Hankel singular-value energy captured by rank `r`. The low-rank Hankel truncation error is

`epsilon_H = sqrt(1 - E_r/E_total)`.

For controlled synthetic benchmarks, diagonal averaging of the rank-r Hankel reconstruction is also compared against the known clean signal. This clean-signal reconstruction error is used only in benchmark files because real mission data do not provide a known noiseless truth.

## Frequency-set error
For a multi-frequency synthetic injection, estimated periods are matched to injected periods by the assignment with minimum mean absolute relative error.

## Important limitation
Lower reconstruction error is not automatically better at high rank: a large rank can reconstruct measurement noise. Therefore v0.5.2 reports both frequency accuracy and reconstruction/denoising behavior.


## Adaptive Kalman / maneuver detection — v0.5.3

The new navigation stress-test uses the normalized innovation squared

`NIS = nu^T S^(-1) nu`

with

`nu = z - H x_pred`

and innovation covariance

`S = H P_pred H^T + R`.

The baseline filter uses a constant-velocity model with nominal process covariance `Q_nom`.

The adaptive filter applies:

`Q = Q_nom` when `NIS <= 18.47`

and temporarily

`Q = 1e5 Q_nom`

when `NIS > 18.47`.

This intentionally simple covariance inflation lets the filter rapidly reduce confidence in a motion model that has just been invalidated by an unexpected delta-v.

### Controlled result
For the v0.5.3 maneuver benchmark, adaptive Kalman reduced median RMS position error from **21.632 km** (fixed Kalman) to **1.614 km**, a **92.54%** reduction.

### Limitation
The threshold and inflation factor are benchmark-tuned design parameters, not universal physical constants. The next robustness step is a parameter sweep over maneuver magnitude, measurement noise, pulsar count, and gradual-thrust profiles.


## Hybrid Adaptive Kalman 2.0 — v0.5.5

The v0.5.3 instantaneous NIS detector is retained as a fast maneuver channel.

A second CUSUM channel accumulates sustained sub-threshold innovation:

`g_k = max(0, g_(k-1) + NIS_k/4 - 1.4)`.

When `g_k > 5.0`, the slow channel temporarily uses `1e+03 Q_nom`.

The fast channel still uses the original NIS threshold `18.47` with `1e+05 Q_nom`.

This two-timescale architecture improves weak/gradual maneuver tracking without sacrificing the strong impulsive response.


## v0.5.6 continuous innovation-adaptive audit

A continuous EWMA/covariance-scaling candidate was evaluated as a possible successor to Hybrid Adaptive Kalman 2.0.

Although it improved several gradual/impulsive cases by roughly 1–3%, it did not robustly solve the tiny/slow boundary and introduced excessive nominal adaptive activity.

Therefore it is documented as a **rejected candidate**, not promoted to the operational navigation method.

The accepted adaptive method remains the v0.5.5 NIS + CUSUM hybrid.
