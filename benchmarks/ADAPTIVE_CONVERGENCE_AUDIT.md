# Adaptive Branch Convergence Audit — v0.5.6 review

## Purpose

v0.5.6 is deliberately an **audit version**, not another accepted algorithm.

The question was:

> Can a continuous innovation-adaptive process covariance improve the residual tiny/slow maneuver boundary left by Hybrid Adaptive Kalman 2.0 (v0.5.5) without sacrificing nominal cruise or the already-good gradual/impulsive envelope?

## Candidate tested

The most promising continuous candidate used:

- fast impulse gate retained at `NIS > 18.47`;
- motion-process covariance only (clock process covariance left nominal);
- EWMA of normalized innovation;
- `alpha = 0.12`;
- continuous scale approximately `10^(4 * excess)`;
- deadband = `1.25`;
- maximum continuous scale = `1e3`.

The fast impulsive channel still allows `Q_motion × 1e5`.

## 200-seed validation

| Scenario | Fixed KF | Hybrid v0.5.5 | Continuous candidate |
|---|---:|---:|---:|
| Nominal cruise | 1.399 km | 1.408 km | **1.414 km** |
| Tiny/slow: dv=0.0025 over 40 | 1.543 km | 1.563 km | **1.542 km** |
| Small gradual: dv=0.005 over 40 | 1.865 km | 1.744 km | **1.687 km** |
| Medium gradual: dv=0.020 over 24 | 6.186 km | 1.863 km | **1.835 km** |
| Large impulse: dv=0.040 over 1 | 16.096 km | 1.606 km | **1.583 km** |

## What improved

Relative to Hybrid Adaptive 2.0:
- small gradual: **3.25%** RMS reduction;
- medium gradual: **1.53%** RMS reduction;
- large impulse: **1.48%** RMS reduction.

These are real but modest gains.

## Why the candidate is rejected

The method existed specifically to solve the tiny/slow corner.

For the 200-seed validation:
- Hybrid v0.5.5 tiny/slow RMS: **1.563 km**;
- Continuous candidate: **1.542 km**;
- apparent gain vs Hybrid: **1.34%**;
- gain vs fixed KF: only **0.05%**.

A separate 100-seed deadband sweep showed that this tiny advantage is not robust:
- depending on deadband, the continuous candidate is **~1.7–2.0% worse than fixed KF** in the tiny/slow case;
- lowering the deadband increases nominal adaptation activity dramatically;
- raising the deadband suppresses the tiny/slow benefit.

At the selected candidate, continuous adaptation was active in **83.5% of nominal runs**, despite only a ~1% nominal RMS degradation. This is undesirable complexity/activity for a negligible boundary gain.

## Decision

**REJECT continuous innovation-adaptive Q as the next accepted method.**

The v0.5.5 Hybrid Adaptive 2.0 remains the accepted adaptive baseline.

This is an important project result: the adaptive-Q branch has reached a practical convergence point. More threshold/EWMA tuning is unlikely to resolve the remaining tiny/slow corner cleanly because the mismatch is approaching the measurement/model-identifiability floor.

## Mature adaptive baseline

Accepted navigation baselines are now:

1. WLS;
2. fixed constant-velocity KF;
3. threshold Adaptive KF;
4. **Hybrid Adaptive Kalman 2.0 — accepted adaptive baseline**.

## Next methodological branch

The next justified step is no longer another Q-tuning rule.

The remaining tiny/slow behavior should be attacked by adding maneuver dynamics to the state/model itself, e.g.:
- acceleration-state KF;
- Singer-type correlated-acceleration model;
- later IMM if one model cannot cover cruise + impulse + gradual maneuver.

That next method must still be benchmarked against all four permanent baselines.
