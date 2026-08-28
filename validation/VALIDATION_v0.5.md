# Validation — v0.5 review

## Static checks
- JavaScript syntax: PASS (`node --check`).
- 67-pulsar geometry retained: PASS.
- Network Modes tab present: PASS.
- Dynamic Filtering removed from visible tab bar: PASS.
- Mission Scenarios retained: PASS.
- CSV/JSON mission export retained: PASS.
- Modal CSV/JSON export added: PASS.

## Numerical method checks
Synthetic 24-pulsar, 128-sample tests were evaluated independently with the same mathematics used by the browser implementation.

### Pure periodic monopole
- Mode-1 energy ≈ 98.96%.
- Monopole similarity ≈ 99.99%.

### Pure periodic X-dipole
- Mode-1 energy ≈ 96.93%.
- Dipole-subspace similarity ≈ 99.97%.

### Rotating dipole
- First two SVD modes carry the dominant energy (≈60.3% and 38.5%).
- Dipole-subspace similarity of mode 1 ≈ 99.98%.

### Mixed clock + rotating dipole
For an injected dominant period of 32 samples:
- FFT dominant period = 32.0 samples.
- HODMD(2)/delay-DMD dominant period ≈ 30.0 samples in a noisy realization.

These are diagnostic validation tests, not claims about real PTA data.
