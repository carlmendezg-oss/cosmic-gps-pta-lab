# Validation — v0.5.6 review

## Candidate
Continuous innovation-adaptive motion-Q scaling with retained fast NIS impulse gate.

## 200-seed key-scenario audit
- Nominal RMS: 1.414 km continuous vs 1.408 km Hybrid.
- Tiny/slow RMS: 1.542 km continuous vs 1.563 km Hybrid and 1.543 km fixed KF.
- Small gradual RMS: 1.687 km continuous vs 1.744 km Hybrid.
- Medium gradual RMS: 1.835 km continuous vs 1.863 km Hybrid.
- Large impulse RMS: 1.583 km continuous vs 1.606 km Hybrid.

## Tradeoff audit
The apparent tiny/slow gain is not robust across deadband resampling. In the 100-seed deadband sweep the candidate remains roughly 1.7–2.0% worse than fixed KF in the tiny/slow corner.

## Nominal behavior
Best 200-seed candidate was adaptively active in 83.5% of nominal runs.

## Acceptance decision
**REJECTED as next operational method.**

Reason: it does not materially/robustly solve the target failure mode and adds significant adaptive activity for only marginal secondary gains.

## Baseline status
**Hybrid Adaptive Kalman 2.0 (v0.5.5) remains accepted and the adaptive-Q branch is considered mature.**
