# Cosmic GPS / PTA Network Lab - Literature and Novelty Review (v0.5.6)

**Search date:** 27 August 2026  
**Purpose:** establish prior art, identify defensible novelty, and assess publication potential for the Cosmic GPS / PTA Network Lab.

## 1. Search strategy

The review used broad scholarly-index and web searches emphasizing primary literature, publisher pages, NASA/JPL technical records, and official software project pages. Query families covered:

- XNAV / pulsar navigation foundations and flight demonstrations;
- open-source XNAV simulation and testbeds;
- pulsar subset selection, geometry, DOP/WDOP, visibility and timing stability;
- EKF/UKF/CKF and adaptive covariance methods in pulsar/deep-space navigation;
- NIS, innovation adaptation, process-noise detection and learning-based covariance selection;
- PTA monopole/dipole/Hellings-Downs separation and simultaneous correlated-component estimation;
- PTA pulsar ranking / subset optimization;
- SVD/PCA/Hankel processing of pulsar signals;
- DMD/HODMD and pulsar/PTA combinations.

This is a broad state-of-the-art survey, not a registered systematic review. Failure to find an exact match is not proof that none exists.

## 2. Strong prior-art areas

### 2.1 Pulsar navigation and GPS-like positioning

Pulsars as navigation beacons were proposed decades ago. Downs (1974) studied interplanetary navigation using pulsating radio sources. Chester and Butman (1981) explicitly proposed three-dimensional X-ray pulsar navigation. Sheikh and collaborators developed modern XNAV time/position formulations and recursive estimators in the 2000s and summarized the field in 2011.

**Novelty implication:** Cosmic GPS cannot claim invention of pulsar navigation, absolute position from pulsar timing, clock estimation, or GPS-like celestial PNT.

### 2.2 Flight demonstration

NASA's NICER/SEXTANT experiment demonstrated fully autonomous onboard X-ray pulsar navigation in November 2017, reaching less than 10 km RSS error after roughly 7.5 hours in the first demonstration using four pulsars.

**Novelty implication:** a software demonstration of the *concept* is not sufficient novelty by itself.

### 2.3 Open simulation/testbeds

JHU/APL's OpenXNAV is an open-source modular toolkit for high-fidelity X-ray pulsar event simulation along flight trajectories. Its PLANTS predecessor was published at IEEE/ION PLANS 2023 and includes mission plans, timing models, event/light-curve generation, and optional hardware-in-the-loop.

**Novelty implication:** an open XNAV simulator, mission timeline, or pulsar-event testbed is not new by itself. Cosmic GPS must distinguish itself by browser accessibility, cross-domain PTA integration, modal network analysis, and benchmark governance.

### 2.4 Pulsar selection and geometry

XNAV selection studies have used visibility, Cramer-Rao quality, geometry and WDOP. A 2026 Acta Astronautica paper integrates pulsed flux, geometry spread, visibility, timing stability and NICER-derived measurement noise, and tests EKF navigation in LEO and an Earth-Jupiter transfer.

**Novelty implication:** DOP/D-optimal selection is prior art. The NANOGrav-derived sensitivity proxy may be an unusual cross-domain exploratory weighting, but it requires careful interpretation and comparison with realistic X-ray weights.

### 2.5 Adaptive Kalman filtering

Adaptive XNAV/deep-space filtering has substantial precedent:

- adaptive EKF for Mars XNAV (2013);
- EMD-based estimation of varying measurement noise (2017);
- VMD-based adaptive CKF (2022);
- Q-learning EKF process/measurement covariance selection (2024);
- adaptive UKF with process-noise detection by state-based chi-square testing (2025).

**Novelty implication:** NIS-triggered or covariance-adaptive filtering is not intrinsically new. Cosmic GPS's stronger contribution is the transparent benchmark sequence: matched-model gain, maneuver failure, adaptive recovery, robustness envelope, gradual-maneuver tradeoff, hybrid two-timescale adaptation, and documented rejection of a continuous-adaptive candidate.

### 2.6 Hankel/SVD pulsar processing

Xie et al. (Physical Review D, 2026) use Hankel embedding and SVD principal-subspace reconstruction for X-ray pulsar phase-delay estimation and validate on NICER and XPNAV-1 data.

**Novelty implication:** "first Hankel-SVD method for pulsars" would be incorrect. The distinctive aspect of Cosmic GPS is applying SVD/HODMD to a **multi-pulsar residual network**, not to one folded pulse profile.

### 2.7 PTA spatial correlations

Monopolar clock errors, dipolar ephemeris/SSB errors, and Hellings-Downs gravitational-wave correlations are standard PTA concepts. Madison et al. demonstrated simultaneous extraction of clock/ephemeris/GW components. Noise-marginalized optimal statistics compare monopole/dipole/HD; MCOS fits multiple correlation patterns simultaneously and is used in modern NANOGrav analyses.

**Novelty implication:** Cosmic GPS's M/D/HD simulator is educational and diagnostic, not a new PTA detection statistic.

### 2.8 PTA subset optimization

Speri et al. (2023) rank pulsars using signal-to-noise objectives and spatial-correlation decoupling between monopole, dipole and HD patterns.

**Novelty implication:** "quality versus geometry" is not new in PTA analysis either. The cross-domain navigation/PTA comparison on one 67-source network may still be scientifically useful.

## 3. Areas with potentially distinctive integration

### 3.1 One browser laboratory spanning PNT and PTA

No directly comparable project was identified that combines, in one interactive browser application:

- pulsar sky geometry;
- position + clock WLS;
- uncertainty ellipsoid and pulsar dropout;
- dynamic mission state estimation;
- adaptive-navigation stress tests;
- PTA monopole/dipole/HD covariance scenarios;
- multichannel SVD spatial modes;
- Hankel-HODMD temporal modes;
- downloadable mission and per-pulsar measurements;
- versioned Monte Carlo benchmark history.

This combination is the strongest current **software novelty**.

### 3.2 HODMD on a multi-pulsar residual network

Exact scholarly searches for `dynamic mode decomposition + pulsar` and `HODMD + pulsar timing array` returned no directly comparable records in the performed searches.

This supports the cautious statement:

> We did not identify a directly comparable published application of HODMD to a multichannel PTA-like pulsar residual network.

It does **not** justify a priority claim without a more formal systematic review.

### 3.3 Cross-domain NANOGrav proxy weighting for navigation studies

Using a PTA low-frequency pair-sensitivity influence as an exploratory per-pulsar navigation weight appears unusual. However, its scientific meaning is limited because radio PTA sensitivity is not an onboard X-ray measurement uncertainty.

This could become a publishable design question if framed as:

> How does a real heterogeneous astronomical timing-network quality metric compete with pure geometric dilution for selecting celestial navigation references?

To make that strong, compare against realistic X-ray source/detector weights and demonstrate which conclusions survive the change of weighting physics.

### 3.4 Benchmark governance as a research-software contribution

The version chain is unusually explicit:

- introduce method;
- benchmark against baseline;
- map operating envelope;
- identify failure;
- introduce targeted correction;
- reject a later method if target improvement is non-robust.

The v0.5.6 rejection is especially valuable for research software because it demonstrates that version growth is evidence-driven rather than feature-driven.

## 4. Publication-potential assessment

### 4.1 Current status: publishable as software/methods

**Assessment: GOOD potential**, if positioned as research software and method-development infrastructure.

Strong paper ingredients already present:

- real 67-pulsar sky geometry;
- transparent mathematics;
- interactive reproducible experiments;
- downloadable data;
- controlled Monte Carlo benchmarks;
- negative-result retention;
- integrated navigation + PTA/network perspective;
- no dependence on black-box ML for core claims.

### 4.2 Current status: not yet strong as a flight-XNAV algorithm paper

**Assessment: NOT YET.**

Missing elements:

- photon event / detector model;
- pulse-profile and TOA estimation;
- X-ray source brightness/background realism;
- barycentric timing and relativistic corrections;
- high-fidelity mission dynamics;
- comparison with NICER/SEXTANT or OpenXNAV outputs;
- published adaptive-filter baselines under the same measurement model;
- NEES/NIS consistency and computational-cost analysis.

### 4.3 Current status: promising but not yet a new PTA inference paper

**Assessment: PROMISING RESEARCH DIRECTION, NOT YET.**

Needed:

- realistic pulsar-specific PTA noise;
- comparison with MCOS/harmonic approaches;
- finite-array leakage study;
- uncertainties on SVD/HODMD modes;
- use of public realistic simulations and only later real data.

## 5. Recommended paper decomposition

### Paper 1 - Research software / integrated methods

**Core claim:** an open, reproducible browser laboratory connecting pulsar PNT, PTA-inspired network signatures, modal analysis and benchmark governance.

This is the most mature paper.

### Paper 2 - Navigation methods

After X-ray measurement and mission-fidelity upgrades:

**Core question:** how robustly do geometry-aware selection and adaptive dynamic estimation improve autonomous pulsar navigation under model mismatch?

### Paper 3 - Pulsar-network modal analysis

After realistic PTA simulation:

**Core question:** can SVD/HODMD provide a useful complementary diagnostic for coherent temporal structures and spatial-template leakage in finite pulsar networks?

## 6. Priority literature that must be cited in any manuscript

1. Downs (1974) - interplanetary pulsar navigation.
2. Chester & Butman (1981) - X-ray pulsar navigation.
3. Sheikh et al. (2006/2011) - modern XNAV navigation/timing formulation.
4. SEXTANT/NICER on-orbit demonstration.
5. Wang et al. (2023) XNAV review.
6. OpenXNAV / PLANTS (Hasnain et al., 2023).
7. Wei et al. (2013) adaptive Mars XNAV.
8. Liang et al. (2015) pulsar selection / WDOP.
9. Yang et al. (2022), Tao et al. (2024), Zhang et al. (2025) adaptive/intelligent filter prior art.
10. Xie et al. (2026) Hankel-SVD pulsar phase-delay estimation.
11. Le Clainche & Vega (2017) HODMD.
12. Madison et al. (2016), Vigeland et al. (2018), Sardesai et al. (2023) PTA spatial-component analysis.
13. NANOGrav 15-year evidence/methods papers.
14. Speri et al. (2023) PTA subset optimization.

## 7. Recommended novelty statement

A conservative manuscript-ready statement is:

> The novelty of Cosmic GPS / PTA Network Lab does not lie in the invention of pulsar navigation, adaptive Kalman filtering, PTA spatial-correlation templates, or HODMD individually. Instead, the platform integrates these established ingredients into a reproducible browser-based environment in which a common pulsar network can be examined simultaneously as a navigation reference geometry and as a correlated timing network. The platform further couples spatial SVD/template projections with delay-embedded HODMD and maintains a versioned quantitative benchmark history in which candidate methods can be accepted or rejected according to controlled operating-envelope tests. In the literature search performed for this work, we did not identify a directly comparable HODMD analysis of a multichannel PTA-like pulsar residual network; this aspect is therefore treated as potentially distinctive rather than as a priority claim.



## 8. Current software-journal eligibility note (2026)

JOSS is a plausible **future** venue, but its current screening requirements materially affect this project. The guidelines require sustained public development history (more than six months), demonstrated research use/impact, tests and CI, and good open-source development practices. They also note that web-based research tools need either a clearly exposed/testable core library or unusually rigorous domain modeling and testing.

For Cosmic GPS / PTA Network Lab this implies that the strongest next repository-engineering steps are:

- separate numerical algorithms from the HTML presentation layer;
- add automated regression/benchmark tests;
- add CI;
- maintain a real public commit/release history;
- document at least one research/teaching/thesis use case;
- invite external issue/feedback activity.

Astronomy and Computing is also structurally relevant because its scope explicitly includes astronomical software, simulation, visualization, data analysis, and technical computational work. It is likely a better conceptual fit for a longer technical paper if the astronomy/XNAV validation is strengthened.
