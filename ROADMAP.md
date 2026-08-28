# Roadmap after v0.5.6

## Adaptive-Q branch: CLOSED / MATURE BASELINE

Accepted permanent baselines:
1. WLS.
2. Fixed constant-velocity KF.
3. Threshold Adaptive KF.
4. Hybrid Adaptive Kalman 2.0 (v0.5.5).

v0.5.6 tested continuous innovation-adaptive Q and rejected it as the next accepted method.

## Why close this branch
The unresolved tiny/slow maneuver corner is now close to the model/measurement identifiability floor.
Additional threshold, EWMA or covariance-inflation tuning provides marginal gains while increasing nominal adaptation activity.

## Next justified branch
Model the maneuver rather than only adapting covariance:
- acceleration-state KF;
- Singer correlated-acceleration KF;
- IMM only if a single dynamic model cannot cover the full envelope.

## Acceptance rule remains unchanged
No new method enters without:
- baseline comparison;
- controlled benchmark;
- quantitative improvement;
- failure mode;
- operating-envelope audit.
