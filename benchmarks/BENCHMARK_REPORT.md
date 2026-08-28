# Method Benchmark Report — v0.5.3 review

## Goal
Version 0.5.3 attacks the strongest navigation failure mode identified in v0.5.2: a constant-velocity Kalman filter can become overconfident and lag badly after an unmodeled maneuver.

## Controlled maneuver benchmark
Conditions:
- 20 hybrid-selected pulsars;
- NG15 low-frequency proxy weighting;
- timing-noise scale: **20 µs**;
- sample spacing: **600 s**;
- 120 samples;
- maneuver at sample 50;
- instantaneous delta-v: **[+0.04, -0.03, +0.02] km/s**;
- 300 random seeds;
- WLS measurement covariance propagated from the same pulsar geometry.

Methods:
1. frame-by-frame WLS;
2. fixed-Q constant-velocity Kalman;
3. NIS-triggered adaptive Kalman.

Adaptive rule:
- normalized innovation squared (NIS) threshold = **18.47**;
- when exceeded, process covariance Q is inflated by **1e5** for the current adaptive update;
- the filter returns to nominal Q automatically when innovation normalizes.

## Maneuver results — median across 300 seeds

| Metric | WLS | Fixed Kalman | Adaptive Kalman |
|---|---:|---:|---:|
| RMS position error | 3.475 km | 21.632 km | **1.614 km** |
| P95 position error | 5.668 km | 64.183 km | **2.812 km** |
| Maximum position error | 7.569 km | 74.156 km | **4.784 km** |
| Recovery to <5 km for 3 samples | — | 25 samples | **0 samples** |

Key improvements:
- adaptive vs fixed-Kalman RMS reduction: **92.54%**;
- adaptive vs WLS RMS reduction: **53.54%**;
- adaptive vs fixed-Kalman P95 reduction: **95.62%**;
- adaptive vs fixed-Kalman maximum-error reduction: **93.55%**;
- median maneuver-detection delay: **0 samples**.

At 600 s per sample, the fixed filter needs a median of about **4.17 h** to regain <5 km error for three consecutive samples, whereas the adaptive filter satisfies that criterion immediately in the median benchmark.

## Nominal-cruise cost
Under the matched constant-velocity model:
- fixed Kalman median RMS: **1.401 km**;
- adaptive Kalman median RMS: **1.405 km**;
- adaptive penalty: **0.276%**;
- false-trigger step rate: **0.0639%**;
- fraction of 120-step runs with at least one false trigger: **6.0%**.

## Scientific interpretation
The fixed Kalman filter is excellent when its motion model is correct, but its temporal memory becomes harmful after a model-breaking delta-v. Innovation-based process-noise inflation gives the filter permission to forget its overconfident prediction and rapidly re-lock to pulsar-derived WLS measurements.

The adaptive rule is deliberately simple and transparent. It is not yet an optimal maneuver detector, IMM filter, or fully tuned adaptive covariance estimator.

## Acceptance decision
**PASS for controlled benchmark.**

The adaptive method earns inclusion because it:
1. removes >90% of the fixed-filter maneuver RMS degradation;
2. beats frame-by-frame WLS in the maneuver case;
3. adds <1% nominal RMS penalty;
4. has a very low false-trigger rate per sample.

## Next failure mode
The next question is whether the fixed threshold/inflation rule remains robust across:
- different maneuver magnitudes and directions;
- different pulsar counts/noise levels;
- gradual thrust rather than instantaneous delta-v;
- mission-like curved dynamics.

A future benchmark should sweep those dimensions before introducing a more complex IMM/UKF architecture.
