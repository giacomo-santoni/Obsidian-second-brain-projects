---
tags: [beam-monitoring, sand, flux, systematics, cafana, statistics, kinematics]
date: 2026-12-01
---

# Other possible less sensitive observables

Besides reco Enu, which observables are sensitive to a HornCurrent shift in SAND? Tested: reco Enu vs vertex X (reasoning only), muon p_T vs p_L (2D), reco Enu vs inelasticity y (2D), muon p and E (1D). Same comparison as in [[HornCurrent reweight vs varied sample]]: `horn_current_neg` varied sample vs nominal reweighted at −1σ.

**Conclusion.** None of them beats the shape of reco Enu in 1D. In both 2D maps the −1σ effect is a vertical band (it depends only on the energy variable), which is what a flux effect should look like. The 2D maps are useful as a check of the *pattern* of the effect, not to gain sensitivity.

## Setup

- Samples, POT and selection as in [[HornCurrent reweight vs varied sample#All statistics (2026-11-30)]]: `sandreco_v1.2.1`, νμ CC + SAND FV, POT varied/nominal = 0.97978, events after POT scaling varied/nominal = 0.98932.
- 2D spectra in CAFAna: `HistAxis(labelX, binsX, varX, labelY, binsY, varY)`. Internally a 2D spectrum is a flattened 1D histogram with NX·NY bins (`ToTH1()`), so `MakeCompHists` / `Chi2Tests` work unchanged on it; `ToTH2()` gives the map.
- The 2D code was removed from `my_analysis_syst.C` after these tests (last committed version: `15e7419e`). Copy of the macro with both 2D tests: `/exp/dune/app/users/gsantoni/beam_monitoring/my_analysis_syst_with_2D_pTpL_Enuy.C` (blocks marked `[pT-pL]` and `[Enu-y]`).

## Summary of the χ² tests

| Observable | Bins | Δχ² full | Δχ² shape only | H1 shape only, p |
|---|---|---|---|---|
| **Reco Enu, 2–8 GeV (1D, reference)** | 15 | 43.0 (~6.6σ) | **19.7 (~4.4σ)** | 0.81 |
| Reco Enu vs y (2D) | 50 | 41.5 (~6.4σ) | 21.6 (~4.6σ) | 0.44 |
| Muon p_T vs p_L (2D, 48 bins) | 48 | 26.1 (~5.1σ) | 8.4 (~2.9σ) | 0.65 |
| Muon p_T vs p_L (2D, first binning) | 180 | 27.1 (~5.2σ) | 6.0 (~2.5σ) | 0.90 |
| Muon p (1D, 0–20 GeV) | 50 | 23.6 (~4.9σ) | 4.6 (~2.1σ) | 0.76 |
| Muon E (1D, 0–20 GeV) | 50 | 23.6 (~4.9σ) | 4.6 (~2.1σ) | 0.73 |

How to read it:
- **Most of the sensitivity is normalisation** (full vs shape only). The total event count depends on the POT accounting and on the absolute flux normalisation, which in real data have uncertainties of several %. The robust number for beam monitoring is the shape-only one.
- **Δχ² fluctuates a lot.** For two simple hypotheses (H0 vs H1, no free parameters), if H1 is true Δχ² has mean S (the expected separation) and standard deviation ≈ 2√S. With S ≈ 5–20 this is ±4.5–9. So 4.6 vs 8.4 (p_μ 1D vs p_T–p_L) or 19.7 vs 21.6 (Enu 1D vs Enu–y) are **not** significant differences.
- **√Δχ² as "σ".** Reasonable here because the weight is linear in the dial: `w = w0 + σ (w1 − w0)`. √Δχ² ≈ 5 means a fit of the dial would measure it with an uncertainty of ≈ 1/5 = 0.2σ.
- **Like for like.** In the same run the reco vertex Z / X spectra used `kNuMuCC` (no FV cut), so their full Δχ² (≈ 95) is not comparable with the rows above: larger sample, and only normalisation (shape only ≈ 1–2).

## Reco Enu vs vertex X (not pursued)

Plotting reco vertex X alone shows almost no difference between varied and nominal. This is mostly physics, not the cut:
- SAND sits ~574 m from the target. The FV cut keeps `|x| < 159 cm` (inner volume) or `< 169 cm` (front ECAL), i.e. a ~3.2 m window, which is ±1.6 m / 574 m ≈ **±0.16° off-axis**.
- Over such a small angle the transverse beam profile is almost flat, and the horn current barely changes it. A spectrum that changes visibly with position needs tens of metres (DUNE-PRISM moves by ~30 m, ~3°).
- The horn current changes the event rate and the energy spectrum, not the position distribution inside SAND.
- The FV cut is the same for both samples, so it cannot create or cancel a difference; it only narrows the range.

So a 2D Enu vs vertex X has little to show in SAND. Checks if needed: remove the FV cut, compare area-normalised shapes, restrict the axis to ±200 cm with ~20 bins.

## Muon p_T vs p_L

### Why look at the muon angle

p_T / p_L = tan θ_μ. Pros and cons:
- **Well measured**: the angle comes from the track direction, almost independent of the energy scale (unlike `Enu.calo` or E_μ).
- **Carries some energy information**: in CC interactions the muon is more forward at higher Eν, so a shift of the flux peak changes the angular distribution.
- **Weaker effect**: the link to Eν is indirect, at fixed Eν the angle is set mostly by the interaction kinematics.
- **Mixes with cross section**: p_T is very sensitive to nuclear effects, which can mimic a change.

The expectation: a flux change moves events along p_L (small angle, high momentum), nuclear effects act mostly on p_T. The 2D separates the two better than the angle alone.

### Beam frame: why the rotation is needed

ND hall coordinates: z horizontal, y up. The LBNF beam points **down** by a ≈ 0.101 rad ≈ 5.8° w.r.t. the horizontal. The beam direction in hall coordinates is

```latex
\hat b = (0,\ -\sin a,\ \cos a), \qquad |\hat b|^2 = \sin^2 a + \cos^2 a = 1
```

Longitudinal component = scalar product with the beam direction:

```latex
p_L = \vec p \cdot \hat b = -p_y \sin a + p_z \cos a
```

Transverse component: second axis perpendicular to the beam in the y–z plane, `ŷ' = (0, cos a, sin a)` (check: `b̂ · ŷ' = −sin a cos a + cos a sin a = 0`). x is unchanged (rotation around x):

```latex
p_{y'} = p_y \cos a + p_z \sin a, \qquad p_T = \sqrt{p_x^2 + p_{y'}^2} = \sqrt{p^2 - p_L^2}
```

As a matrix:

```latex
\begin{pmatrix} p_x \\ p_{y'} \\ p_L \end{pmatrix} =
\begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos a & \sin a \\ 0 & -\sin a & \cos a \end{pmatrix}
\begin{pmatrix} p_x \\ p_y \\ p_z \end{pmatrix}
```

**Numerical check** (a = 0.101, sin a = 0.1008, cos a = 0.9949), 4 GeV muon exactly along the beam, p = 4 b̂ = (0, −0.4033, 3.9796) GeV:
- p_L = 0.0407 + 3.9593 = 4.000 GeV, p_y' = −0.4012 + 0.4012 = 0 → p_T = 0, θ = 0°.
- With raw hall components: p_T = 0.403 GeV, θ = atan(0.403 / 3.980) ≈ 5.8°.
- Symmetric case: a muon horizontal along hall z, p = (0, 0, 4), has p_L = 3.98 GeV, p_T = 0.403 GeV → 5.8° from the beam.

**Raw p_z is the approximation, p_L the exact one.** On p_z the error is small (p_z ≈ 0.995 p_L for forward muons). On p_T it is large: a fake p_T ≈ p sin a ≈ 0.1 p, i.e. ~0.4 GeV for a 4 GeV muon, the same size as a typical CC p_T.

**Why "6° instead of 0°" matters.** For a pure nominal vs varied comparison it is not wrong (same frame for both), but it costs sensitivity and makes the variable hard to read:
- It is not a constant shift: the hall angle depends on the muon azimuth φ around the beam. A muon at θ from the beam ends up anywhere between |θ − 6°| and θ + 6°. Forward and less forward muons get mixed in the same bins (a ±6° smearing).
- The horn-current effect lives in the most forward muons (higher Eν → smaller θ), and typical CC angles are a few to 10–20°: the smearing is the same size as the structure.
- On p_T it is worse: the fake p_T grows with p, so it creates an energy-dependent p_T–p_L correlation that moves together with the effect we look for.
- Beam-frame variables are comparable with generators and with other analyses.

**Sign check.** The signed vertical transverse component p_y' must average to ~0 if the rotation is right (muons symmetric around the beam), and to ~±2 sin a ⟨p_L⟩ if the sign is wrong. Result (nominal):

| | ⟨p_y'⟩ |
|---|---|
| Rotation used | −0.0049 ± 0.0010 GeV |
| Opposite sign | −0.473 ± 0.001 GeV |
| Expected for the wrong sign | ±0.42 GeV (⟨p_L⟩ = 2.08 GeV) |

The rotation and `kBeamAngle = 0.101` are right. (A first check on ⟨p_T⟩ alone was not conclusive: ⟨p_T⟩ = 0.59 GeV is also what the wrong sign would give, since the true p_T and the fake offset add up.)

### Results

Binning: p_L edges 0, 1, 2, 3, 4, 5, 6, 8, 10 GeV; p_T 6 bins over 0–1.5 GeV; bins with < 200 nominal events masked in the ratio maps. (First version: 15 × 12 bins, too noisy.)

- **Nominal**: peak at p_L ≈ 0.5–1.5 GeV, p_T ≈ 0.3–0.6 GeV.
- **Universe −1σ / nominal**: vertical band at p_L ≈ 3–5 GeV, ≈ −3%, almost independent of p_T. The effect is all along p_L, i.e. along the energy.
- **Varied / nominal**: at p_L < 3 GeV bin-to-bin fluctuations of ±2–3%, the same size as the effect. Mostly blue at 3–5 GeV, consistent with the universe. A few ≈ +5% bins at p_L 6–10 GeV, low p_T (pulls ≈ +2).
- **Pulls vs H1**: almost all within ±2, no structure.
- χ²: table above. Shape-only Δχ² 8.4, compatible with p_μ 1D (4.6) within the fluctuations.

**Interpretation.** p_T adds no flux sensitivity: the information is in the projection on p_L, which is essentially p_μ. The 2D is a pattern check (flux-like = vertical band).

## Reco Enu vs y

### Definition and check

```latex
y = 1 - \frac{E_\mu}{E_\nu}
```

with E_ν = `Enu.calo` and E_μ the energy of the primary reco muon in `part.sandreco` (the selection requires exactly one primary muon). Check on the nominal sample:
- 97.9% of events with 0 ≤ y ≤ 1; the ~2% outside is compatible with resolution. So `Enu.calo` includes the muon energy and this definition is right (otherwise one would need `y = E_had / (E_had + E_μ)`).
- 0 events without a muon or with E_ν ≤ 0.
- ⟨y⟩ = 0.434, in the range expected for νμ CC.

Binning: Enu edges 0, 1, …, 8, 10, 20 GeV; y 5 bins over 0–1 (50 bins). χ² on the full 0–20 GeV range (the 1D Enu test uses 2–8 GeV).

### Results

- **Universe −1σ / nominal**: vertical band at Enu ≈ 3–6 GeV, deepest at 4–5 GeV (≈ −3%), uniform in y.
- **Varied / nominal**: the 4–5 GeV column is blue for all y; the effect is clearly visible. 8–10 GeV alternates ±5%: statistics.
- **Pulls**: almost all within ±2. The 4–5 GeV column tends negative (varied slightly deeper than the −1σ reweight), the same hint seen on the falling edge in the 1D Enu, see [[HornCurrent reweight vs varied sample#Pulls on reco energy (rerun, 2026-11-30)]]. Not significant.
- **Nominal panel**: the 10–20 GeV column looks very populated only because the bin is 10× wider (colour = events per bin, not density).
- χ²: table above. Shape-only Δχ² 21.6 vs 19.7 for Enu 1D: same within the fluctuations (±9).

### Interpretation

- **y adds no sensitivity to the horn current**, as expected: the horn current changes the flux, i.e. how many neutrinos arrive at each energy. At fixed Eν the y distribution is set only by the cross section, which does not change. Hence the vertical band.
- **But it is a useful consistency check**: H1 also describes the varied sample in y (shape only p = 0.44). The flux reweight reproduces the full reduced-current simulation in the energy–inelasticity correlation too, not only in the energy spectrum.
- **Potential use: flux vs cross section.** A cross-section systematic (e.g. a GENIE dial acting on y) should give a pattern that depends on y (horizontal or diagonal), while the horn current gives a vertical band. If that is confirmed, Enu vs y can tell a beam change from a cross-section mismodelling, which is the key question for beam monitoring.

## Next

- [ ] Compare the Enu vs y pattern of HornCurrent with a cross-section systematic (needs xsec weights in the CAFs).
- [ ] If the 2D maps are reused: show the nominal panel as events / bin area.
- [ ] Use the same selection (with or without FV) for all variables when comparing Δχ² full.

## Related
- [[HornCurrent reweight vs varied sample]]
- [[Error handling in CAFAna]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
