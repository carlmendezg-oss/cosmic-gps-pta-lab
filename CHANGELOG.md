# Changelog

## 0.5.6 review — 2026-08-27
### Adaptive branch convergence audit
- Tested continuous innovation-adaptive Q scaling.
- Tested motion-only covariance adaptation to avoid unnecessary clock-process inflation.
- Validated best candidate over 200 seeds on nominal, tiny/slow, gradual and impulsive scenarios.
- Performed deadband tradeoff audit.
- Candidate **REJECTED** because the tiny/slow improvement is marginal/non-robust and requires excessive nominal adaptive activity.
- Hybrid Adaptive Kalman 2.0 from v0.5.5 remains the accepted adaptive baseline.

## 0.5.5 review
- Added Hybrid Adaptive Kalman 2.0: fast NIS gate + slow CUSUM memory.
- Expanded gradual-maneuver envelope while preserving impulsive performance.

Earlier version history remains available in BENCHMARK_HISTORY.csv.
