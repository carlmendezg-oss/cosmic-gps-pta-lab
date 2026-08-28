# Robustness Report — v0.5.4 review

## Sweep
125 conditions = 5 pulsar counts × 5 timing-noise levels × 5 maneuver magnitudes, with 40 stochastic realizations per condition.

Classification: ROBUST requires ≥50% RMS improvement vs fixed KF, adaptive ≤ WLS RMS, and ≥95% maneuver-detection rate. ACCEPTABLE improves fixed KF and stays within 20% of WLS. DEGRADED improves fixed KF but remains >20% worse than WLS. FAILURE does not improve fixed KF.

## Global
- ROBUST: 94/125 (75.2%)
- ACCEPTABLE: 31/125
- DEGRADED: 0/125
- FAILURE: 0/125
- Adaptive beats WLS in 100.0% of conditions.
- Median improvement vs fixed KF: 79.3%.
- Median improvement vs WLS: 52.8%.

## Main interpretation
The simple NIS-triggered rule has a measurable operating envelope. Robustness improves as pulsar information improves and as the maneuver becomes easier to distinguish from timing noise. Small maneuvers at high measurement noise are the principal weak region.

## Parameter audit
At 20 pulsars, 20 µs and delta-v=0.04 km/s, the best tested simple score used NIS threshold 25 and Q inflation 1e+05, with maneuver RMS 1.616 km and 89.98% improvement vs fixed KF.


## Gradual-thrust pilot
A secondary pilot held total delta-v fixed while spreading it over 1, 6, 12, 24 and 40 samples. For the reference 20-pulsar, 20-us case, the adaptive method remained strongly beneficial for moderate/large total delta-v.

The weakest tested case was total delta-v = 0.005 km/s spread over 40 samples:
- fixed-KF RMS: about 1.87 km;
- adaptive-KF RMS: about 1.84 km;
- improvement vs fixed: only about 1.4%;
- maneuver detection rate: about 66–70%, depending on sample set.

This is a genuine boundary: a small, slow maneuver can be absorbed by the fixed model sufficiently well that aggressive adaptation brings little benefit.

## Threshold trade-off for small slow maneuvers
For delta-v=0.005 km/s spread over 40 samples, lowering the NIS threshold increases detections but can over-adapt:
- threshold 9.49: 100% detection but adaptive RMS becomes ~15.6% worse than fixed KF;
- threshold 13.28: 100% detection and essentially neutral performance vs fixed KF;
- threshold 18.47: ~66% detection and ~1.4% improvement;
- threshold 25: ~14% detection and ~0.4% improvement;
- threshold 35: 0% detection and identical performance to fixed KF.

Therefore there is no single threshold that is simultaneously best for impulsive maneuvers, nominal false alarms, and very small gradual thrust. This result motivates a multi-model or continuously adaptive maneuver model rather than endless threshold tuning.
