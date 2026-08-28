# Validation — v0.5.5 review

## Controlled statistical validation
- 300 seeds: nominal cruise
- 300 seeds: tiny slow maneuver
- 300 seeds: small gradual maneuver
- 300 seeds: medium gradual maneuver
- 300 seeds: large impulsive maneuver
- 25 duration/magnitude combinations × 80 seeds

## Acceptance metrics
- Small gradual RMS: 1.846 km threshold-only → **1.747 km hybrid**
- Improvement vs threshold-only: **5.39%**
- Improvement vs fixed KF: **6.07%**
- Large impulse hybrid vs threshold-only change: **-0.07%**
- Nominal hybrid penalty vs fixed KF: **0.28%**
- Hybrid beats threshold-only in **84.0%** of 25 envelope cases.
- Hybrid beats fixed KF in **92.0%** of cases.
- Hybrid beats WLS in **100.0%** of cases.

## Remaining boundary
dv=0.0025 km/s distributed over 40 samples remains a fixed-KF-favored corner.

## Status
PASS for inclusion as a transparent two-timescale adaptive method.
