# Adaptive Kalman 2.0 Benchmark — v0.5.5 review

## Motivation
v0.5.4 showed that one instantaneous NIS threshold cannot simultaneously optimize:
- impulsive maneuvers;
- small gradual maneuvers;
- nominal false-trigger behavior.

v0.5.5 therefore keeps the strong instantaneous detector and adds a second slow-memory channel.

## Hybrid adaptive rule
### Fast channel
If

`NIS > 18.47`

then

`Q = 1e+05 Q_nom`

for the current update.

### Slow channel
For samples that do not cross the fast gate, accumulate

`g_k = max(0, g_(k-1) + NIS/4 - kappa)`

with

`kappa = 1.4`.

If

`g_k > 5.0`

then

`Q = 1e+03 Q_nom`

for the current update and reset `g`.

This is a transparent two-timescale innovation detector:
- NIS gate → abrupt maneuver;
- CUSUM → sustained weak model mismatch.

## 300-seed controlled scenarios

| Scenario | WLS RMS | Fixed KF | Threshold adaptive | Hybrid adaptive |
|---|---:|---:|---:|---:|
| Nominal cruise | 3.475 | **1.401** | 1.405 | 1.405 |
| Tiny slow: dv=0.0025 over 40 | 3.475 | **1.533** | 1.558 | 1.558 |
| Small gradual: dv=0.005 over 40 | 3.475 | 1.860 | 1.846 | **1.747** |
| Medium gradual: dv=0.020 over 24 | 3.475 | 6.181 | 1.919 | **1.862** |
| Large impulse: dv=0.040 over 1 | 3.475 | 16.096 | **1.602** | 1.603 |

## Key improvements
Small gradual maneuver:
- threshold-only adaptive: **1.846 km**
- hybrid adaptive: **1.747 km**
- reduction vs threshold-only: **5.39%**
- reduction vs fixed KF: **6.07%**
- reduction vs WLS: **49.74%**

Large impulsive maneuver:
- threshold-only adaptive: **1.602 km**
- hybrid adaptive: **1.603 km**
- change: **-0.07%**
The fast NIS channel therefore preserves essentially all of the v0.5.3 impulse benefit.

Nominal cruise:
- fixed KF: **1.401 km**
- hybrid: **1.405 km**
- nominal penalty: **0.28%**
- hybrid false-trigger runs: **7.7%**
- false-trigger samples: **0.083%**

## 25-case maneuver envelope
The grid combines:
- delta-v = [0.0025, 0.005, 0.010, 0.020, 0.040] km/s
- duration = [1, 6, 12, 24, 40] samples
- 80 seeds per condition.

Hybrid Adaptive 2.0:
- beats threshold-only adaptive in **84.0%** of cases;
- beats fixed KF in **92.0%** of cases;
- beats WLS in **100.0%** of cases;
- median improvement vs fixed KF = **55.70%**.

## Remaining failure boundary
The smallest and slowest tested maneuver remains unresolved:

`delta-v = 0.0025 km/s over 40 samples`

- fixed KF: **1.533 km**
- threshold adaptive: **1.558 km**
- hybrid adaptive: **1.558 km**

The hybrid method is still **1.64% worse than fixed KF** in this extreme corner, although it remains much better than WLS.

## Acceptance
**PASS as Adaptive Kalman 2.0**, because it expands the gradual-maneuver envelope while essentially retaining impulsive performance and keeping nominal penalty near 0.3%.

It is not universal. The residual tiny/slow boundary is a genuine model-identifiability problem, not something that should be hidden by further threshold tuning.
