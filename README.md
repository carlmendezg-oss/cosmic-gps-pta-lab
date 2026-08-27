# Cosmic GPS / PTA Network Lab

## Citation and preservation

Stable software releases are archived on Zenodo for long-term preservation
and citation. The live application remains available through GitHub Pages.

Live app:
https://carlmendezg-oss.github.io/cosmic-gps-pta-lab/
**Version 0.2.0**

## 🌐 Live application

**Try the interactive laboratory online:**

https://carlmendezg-oss.github.io/cosmic-gps-pta-lab/

No installation is required. A modern web browser is sufficient.

An offline, single-file interactive laboratory that connects two ideas:

1. **Pulsar-based position, navigation and timing (PNT)** — recover a virtual observer's 3D displacement and clock offset from pulsar timing residuals.
2. **Pulsar Timing Array (PTA) spatial signatures** — explore monopolar, dipolar, Hellings–Downs and independent-noise covariance patterns across a 67-pulsar network.

The embedded sky geometry uses the 67 pulsars employed in the NANOGrav 15-year gravitational-wave-background analysis, derived from public timing models.

## Run locally

Open `index.html` in a modern browser. No server, build step, package manager or internet connection is required.

## Scientific model

### Navigation mode

For pulsar direction `p_a`,

```text
r_a ≈ Δt + p_a · Δr / c + ε_a
```

The demo solves the overdetermined linear system for clock range and 3D displacement.

### PTA network mode

The synthetic covariance is

```text
Σ = A_M² J + A_D² D + A_HD² Γ_HD + A_N² I
```

where:

- `J_ab = 1` is the monopole template,
- `D_ab = cos ζ_ab` is the dipole template,
- `Γ_HD(ζ_ab)` is the Hellings–Downs angular correlation,
- `I` is independent pulsar noise.

The app jointly simulates all 67 pulsars, estimates empirical pair correlations, and fits the three off-diagonal spatial templates.

## Scope

This is an educational/method-development tool, not an operational XNAV receiver and not a replacement for a full PTA likelihood, optimal-statistic or PFOS pipeline.

## Data attribution

Pulsar sky geometry is derived from the public **NANOGrav 15-year Pulsar Timing Data Release v2.1.0**:

- Zenodo: https://zenodo.org/records/16051178

Upstream data retain their original terms and attribution. The code in this repository is released under the MIT License.

## Community deployment

See `DEPLOYMENT.md` for GitHub Pages, Hugging Face Spaces and Zenodo archiving.
