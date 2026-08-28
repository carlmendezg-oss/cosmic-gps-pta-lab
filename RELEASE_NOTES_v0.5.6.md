# Release notes — v0.5.6

Release date: 2026-08-27

## Public release focus

v0.5.6 freezes the current integrated browser laboratory together with a full scientific documentation package.

### Included
- Interactive 67-pulsar navigation geometry and mission visualization.
- WLS / fixed Kalman / adaptive Kalman benchmark chain.
- Hybrid Adaptive Kalman 2.0 retained as the accepted adaptive-Q baseline.
- v0.5.6 convergence audit documenting rejection of a continuous innovation-adaptive Q candidate.
- PTA synthetic spatial-correlation laboratory.
- SVD + configurable multi-rank Hankel-HODMD modal analysis.
- Reproducible CSV/JSON data generation.
- Full Technical & Scientific Report PDF/Markdown.
- Literature & Novelty Review PDF/Markdown.
- Machine-readable novelty matrix, bibliography, benchmarks, and validation trail.

## Important interpretation

The numerical navigation results in this repository are controlled synthetic benchmarks and should not be interpreted as flight XNAV precision. Mission scenes are illustrative and the NG15-derived weighting is a PTA sensitivity proxy.

## Next research branch

Adaptive-Q tuning is treated as converged at v0.5.6. A future navigation-method branch should test explicit maneuver dynamics (e.g. acceleration-state / Singer-type models) against the permanent WLS and Kalman baselines before increasing algorithmic complexity.
