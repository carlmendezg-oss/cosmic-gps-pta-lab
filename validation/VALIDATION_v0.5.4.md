# Validation — v0.5.4 review

## Robustness cube
- 5 pulsar counts × 5 timing-noise levels × 5 instantaneous delta-v magnitudes: PASS
- 125 operating conditions, 40 stochastic realizations each: PASS
- ROBUST: 94/125 (75.2%)
- ACCEPTABLE: 31/125
- DEGRADED: 0/125
- FAILURE: 0/125
- Adaptive beats WLS in 100% of instantaneous-maneuver conditions tested.
- Median gain vs fixed KF: 79.3%.

## Boundary identified
- delta-v = 0.005 km/s: 0% strict ROBUST fraction, although all tested cases remain ACCEPTABLE.
- delta-v >= 0.020 km/s: 100% strict ROBUST fraction across the tested pulsar/noise grid.

## Gradual-thrust pilot
- total delta-v = 0.005 km/s over 40 samples: only ~1.4% improvement vs fixed KF and ~66–70% detection at NIS=18.47.
- Lower thresholds increase detection but can over-adapt; at NIS=9.49 the adaptive filter becomes ~15.6% worse than fixed KF in that slow-maneuver case.

## Browser/package checks
- JavaScript syntax: PASS via Node --check.
- Robustness Map section and embedded data: PASS by static inspection.
- Headless Chromium execution was unavailable in the container policy environment, so device-level rendering should still be visually smoke-tested before public publication.

## Acceptance decision
PASS as a review build and robustness study. Not a universal guarantee.
