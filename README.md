# Cosmic GPS / PTA Network Lab — v0.5.6

**Interactive browser laboratory for pulsar-navigation geometry, dynamic state estimation, PTA-inspired network correlations, modal analysis, reproducible data generation, and quantitative method benchmarking.**

**Live application:** https://carlmendezg-oss.github.io/cosmic-gps-pta-lab/

## Start here

Open `index.html` locally, or use the GitHub Pages application above.

For the scientific basis, assumptions, equations, benchmarks, limitations, and version traceability, read:

- **[Technical & Scientific Report v0.5.6 (PDF)](docs/TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.pdf)**
- [Technical report source (Markdown)](docs/TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.md)
- **[Literature & Novelty Review (PDF)](docs/LITERATURE_NOVELTY_REVIEW_v0.5.6.pdf)**
- [Literature review source (Markdown)](docs/LITERATURE_NOVELTY_REVIEW_v0.5.6.md)
- [Prior-art / novelty matrix](docs/NOVELTY_MATRIX_v0.5.6.csv)
- [BibTeX references](docs/REFERENCES_v0.5.6.bib)
- [Quantitative benchmark history](benchmarks/BENCHMARK_HISTORY.csv)

## What the software currently contains

### Precision Navigation
- 67-pulsar NANOGrav 15-year sky geometry.
- Equal or NG15-derived low-frequency proxy weighting.
- D-optimal, hybrid geometry × proxy, proxy-ranked, and random selection.
- Weighted least squares:
  `x_hat = (A^T W A)^(-1) A^T W y`.
- Formal covariance, PDOP / conditioning, uncertainty visualization, and pulsar-loss experiments.

### Mission Scenarios
- Interactive 3-D Earth→Moon and Earth→Mars illustrative mission scenes.
- True / WLS / Kalman navigation tracks.
- Mission-state and pulsar-measurement export in CSV/JSON.
- Reproducible synthetic noise through seeded runs.

### Dynamic estimation and adaptive navigation
Permanent navigation baselines:
1. WLS.
2. Fixed constant-velocity Kalman.
3. Threshold NIS Adaptive Kalman.
4. **Hybrid Adaptive Kalman 2.0 (NIS + CUSUM)** — current accepted adaptive-Q baseline.

v0.5.6 also records a continuous innovation-adaptive Q candidate that was **rejected** after convergence auditing because its tiny/slow improvement was marginal/non-robust relative to the added nominal adaptive activity.

### Network Modes
- Multichannel pulsar residual matrix.
- SVD/PCA-like spatial modes.
- Monopole and dipole-subspace similarity.
- FFT temporal baseline.
- Configurable Hankel-HODMD delay order and retained rank.
- Multi-frequency recovery and reconstruction-error benchmarks.

### PTA Network
Synthetic covariance mixture:
`Sigma = A_M^2 J + A_D^2 D + A_HD^2 Gamma_HD + A_N^2 I`,
using established monopole, dipole, Hellings–Downs, and independent-noise structures.

## Selected quantitative results

These values are **controlled synthetic benchmark results**, not flight XNAV performance claims.

| Development | Controlled result |
|---|---|
| Fixed Kalman vs frame WLS, matched constant velocity | ~68.75% RMS reduction |
| NIS adaptive vs fixed Kalman after impulsive Δv | ~92.54% RMS reduction |
| v0.5.4 instantaneous-maneuver robustness audit | 94/125 strict ROBUST operating points |
| Hybrid Adaptive 2.0 vs fixed KF, 25-case maneuver envelope | better in 92% of cases |
| Two-frequency Hankel-HODMD, r=4 | 100% valid recovery in 300 runs; median period-set error ~0.695% |
| HODMD r=4 reconstruction vs r=2 | ~47.87% lower clean-signal reconstruction error |
| Continuous adaptive-Q candidate | rejected in v0.5.6 convergence audit |

See `benchmarks/` and the technical report for definitions and complete conditions.

## Repository structure

```text
.
├── index.html                    # GitHub Pages application
├── README.md
├── CITATION.cff
├── LICENSE
├── METHODS.md
├── CHANGELOG.md
├── ROADMAP.md
├── DATA_DICTIONARY.md
├── docs/
│   ├── TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.pdf
│   ├── TECHNICAL_SCIENTIFIC_REPORT_v0.5.6.md
│   ├── LITERATURE_NOVELTY_REVIEW_v0.5.6.pdf
│   ├── LITERATURE_NOVELTY_REVIEW_v0.5.6.md
│   ├── NOVELTY_MATRIX_v0.5.6.csv
│   ├── REFERENCES_v0.5.6.bib
│   └── assets/
├── data/
│   └── ng15_pulsar_geometry_weights_v0.3.csv
├── benchmarks/
│   ├── BENCHMARK_HISTORY.csv
│   └── ...
└── validation/
    └── VALIDATION_v*.md
```

## Scientific positioning and limitations

This project **does not claim to invent pulsar navigation**. XNAV is an established research field and has been experimentally demonstrated. The current potentially distinctive contribution is the integrated, reproducible browser laboratory connecting pulsar PNT concepts, PTA-inspired network structure, SVD/Hankel-HODMD modal diagnostics, interactive mission visualization, data export, and explicit method accept/reject benchmarking.

The current navigation measurements are controlled synthetic observables. The NG15 weighting is a PTA-derived sensitivity proxy, not an operational X-ray detector precision model. Mission trajectories are illustrative rather than ephemeris-grade astrodynamics. See the technical report and literature review before using results in scientific work.

## Citation

Machine-readable citation metadata are in [`CITATION.cff`](CITATION.cff).

**Carlos Méndez. _Cosmic GPS / PTA Network Lab_, v0.5.6, 2026.**  
ORCID: https://orcid.org/0000-0003-3232-9188

An earlier Zenodo archive exists at DOI `10.5281/zenodo.22129222`; it should not be cited as the v0.5.6 GitHub tag unless/until that archive is updated to this release.

## License

MIT License. See `LICENSE`.
