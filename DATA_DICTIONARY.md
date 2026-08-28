# Cosmic GPS v0.4.2 — Data Dictionary

The browser can export two analysis-ready tables.

## State history
One row per saved mission sample: mission phase/progress, true position/velocity/clock, WLS state, Kalman state, errors, Kalman uncertainty, target distance, active-pulsar count, PDOP, conditioning, noise, weighting and seed.

## Pulsar measurements
Long format: one row per active pulsar per sample. Fields include pulsar name, unit direction, ecliptic coordinates, estimator weight, formal sigma, observed delay, true model delay and injected measurement noise.

## Scientific note
The NG15 weight is a PTA-derived low-frequency proxy, not an operational XNAV precision model. Mission paths are illustrative/compressed.
