# Validation — v0.5.3 review

## Static checks
- Based on validated v0.5.2 visual/mission/modal code: PASS
- Adaptive benchmark files generated: PASS
- 300 nominal seeds: PASS
- 300 maneuver seeds: PASS

## Controlled benchmark acceptance
- Adaptive vs fixed KF maneuver RMS reduction: **92.54%**
- Adaptive vs WLS maneuver RMS reduction: **53.54%**
- Adaptive vs fixed KF P95 reduction: **95.62%**
- Adaptive vs fixed KF maximum-error reduction: **93.55%**
- Median detection delay: **0 samples**
- Median adaptive recovery to <5 km for 3 samples: **0 samples**
- Median fixed-KF recovery: **25 samples (4.17 h)**
- Nominal adaptive RMS penalty: **0.276%**
- Nominal false-trigger step rate: **0.0639%**

## Acceptance
PASS for the stated synthetic delta-v benchmark.

## Caveat
The NIS threshold and covariance-inflation factor are design parameters. Robustness across maneuver magnitudes, gradual thrust, pulsar count and timing-noise levels remains to be benchmarked.
