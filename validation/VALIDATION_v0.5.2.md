# Validation — v0.5.2 review

## Build / browser checks
- JavaScript syntax with Node `--check`: **PASS**.
- Full application startup in Chromium after document injection: **PASS**.
- Existing 3D visual engine retained: **PASS**.
- Network Modes canvas rendered: **PASS**.
- Mobile viewport check at 390×844: **PASS**.
- Mission canvas retained at mobile viewport: **PASS**.
- Mission data-download controls retained: **PASS**.
- Method Benchmarks rank chart rendered: **PASS**.
- Public GitHub/Zenodo state: **unchanged**.

## Browser-side method sanity check
Controlled two-frequency common-mode case:
- T = 192 samples;
- periods = 30.5 and 17.3 samples;
- secondary amplitude ratio = 0.45;
- d = 32;
- r = 4;
- noise sigma = 0.5 in the interactive network generator.

A representative Chromium run recovered approximately **30.51** and **17.31** samples, with two oscillatory mode pairs recognized and frequency-set error around **0.05%** for that realization.

This single browser realization is a functional sanity check only; the versioned benchmark below uses 300 random seeds.

## Versioned numerical benchmark — two-frequency case
Controlled scalar benchmark:
- T = 192;
- periods = 30.5 and 17.3 samples;
- amplitude ratio = 0.45;
- d = 32;
- noise sigma = 0.50;
- 300 random seeds.

### Frequency separation
- r=2 valid two-frequency recovery: **0%**.
- r=4 valid two-frequency recovery: **100%**.
- r=4 median matched period-set error: **0.695%**.
- two-peak FFT median matched period-set error: **2.906%**.
- r=4 period-set error reduction vs FFT: **76.1%**.

### Clean-signal reconstruction / denoising
Median relative L2 error against the known clean signal:
- raw noisy signal: **64.15%**;
- r=2: **41.58%**;
- r=4: **21.67%**;
- r=6: **28.51%**;
- r=8: **33.74%**.

Thus r=4 lowers clean-signal reconstruction error by **47.87% vs r=2** and **66.21% vs the raw noisy signal**.

## Important interpretation
Higher rank is not automatically better. r=6 and r=8 capture more total Hankel energy but worsen clean-signal reconstruction in this two-frequency noisy benchmark, consistent with beginning to fit noise. v0.5.2 therefore treats rank selection as a measurable model-order problem.
