---
tags: [beam-monitoring, sand, flux, systematics, horncurrent, synthesis]
date: 2026-12-16
---

# HornCurrent reweight vs varied: synthesis

One consistent picture of the varied vs reweighted studies, up to 2026-12-16. Some intermediate conclusions in the detailed notes have been superseded; they are listed in [[#3. Superseded conclusions]].

Detailed notes:
- [[Flux systematics weights]]: how the weights are computed, first 1-file comparison
- [[HornCurrent reweight vs varied sample]]: event level (CAF), χ², μ fit, equivalence test
- [[HornCurrent table vs dk2nu fluxes and SAND table]]: flux level (dk2nu), SAND table
- [[HornCurrent weights - location tests and 0.25 GeV energy offset]]: location tests, energy offset
- [[Meeting with Zarko 2026-12-10]]: next directions

## The question

Does the nominal sample (300 kA), reweighted with the HornCurrent weights $1 \pm h(E, \text{slice})$, reproduce the samples produced with a varied flux (−1σ = 297 kA, +1σ = 303 kA; 1σ = 3 kA = 1% of the current)? If yes, the weights can replace simulating each variation through the whole chain.

Two levels, with very different precision:

| level | what is compared | per-bin error | sensitivity |
|---|---|---|---|
| **Events** (CAF, νμ CC in SAND FV, reco Eν) | varied vs reweighted nominal | ~1% | excludes only large errors |
| **Flux** (dk2nu, ~1e9 POT per sample, no GENIE/reco) | varied flux vs nominal flux × (1 ± h) | ~0.1% | sees 0.1–0.3% differences |

## 1. Event level: the weights pass, but the test is weak

- **No cuts:** +1.6% excess in the varied sample, not reproduced by the reweight. It is **not in the flux**: it disappears with the νμ CC + FV selection, and on axis the varied/nominal flux ratio is 0.994 per POT, as the table predicts. It is a production issue in events outside the FV (magnet, yoke, rock), not a weight issue.
- **With the selection:** the varied sample matches the −1σ reweight in normalisation (−1%) and shape (dip at 3.5–5 GeV). Full statistics: **μ = 1.10 ± 0.17**, effect seen at 6.6σ, compatible with 1.
- **Compatible ≠ equivalent.** Equivalence (TOST) is shown only within **~37% of the effect** (~58% shape only). Large errors are excluded (wrong sign, factor 2, wrong table); agreement at 10% is not shown. That would need ~8× the events.
- **With the SAND table:** μ = 1.45 ± 0.22 (FV), 1.23 ± 0.09 (whole volSAND). Not a wrong table: the +1σ test shows the **nominal** flux fluctuated by ~+0.2% in the FV (only 272–288 dk2nu files, reused 3–4 times). This flux noise is frozen in the events and not in the CAF fit error.

## 2. Flux level: the official table disagrees, because of an energy offset

At flux level, the official table `flux_variations_FD_and_PRISM_2023.root` does **not** reproduce the varied samples: residuals up to 1% with ~0.1% errors (χ² 500–1200 / 19 bins). Same pattern on axis, in the slice average, over the SAND face, at z = 574 and 594 m.

**Final explanation (2026-12-15/16):** the energy axis of h is shifted by **δE ≈ 0.22–0.25 GeV**: $h_\text{file}(E) \approx h_\text{true}(E + 0.25\ \text{GeV})$.
- A constant offset: not an energy scale and not a bin-index error (excluded by the wide bins).
- Seen in three independent ND slices for νμ, including the sawtooth below 2 GeV (real structure, misaligned).
- After correction: **μ = 1.00–1.05** on the area averages (slice [0,1) m and SAND grid), δ90 = 3–7%, residuals ~0.1% (slice) and ~0.3% (SAND).
- Most likely cause: an off-by-one on a 0.25 GeV fine grid before rebinning. The edge quirks (an extra empty bin, a zero-width bin from slice 12 on) point to a bookkeeping error in the file, not physics. The other Focussing parameters probably have the same problem.

The event level could not see the offset: its effect is ≲ 1% of the flux, event errors are ~1% per bin, and reco smearing averages out bin-to-bin differences.

## 3. Superseded conclusions

| written earlier | how to read it now |
|---|---|
| "the table overestimates the effect by 15–25%" (μ ≈ 0.80–0.91) | it was the offset: with h(E − 0.25), μ ≈ 1 |
| "h rises 0.15–0.2 GeV too early", "wrong slope", "h is a smeared slope" | the offset as well |
| "table noise ±0.3–0.4% below 2.5 GeV" | real structure, misaligned; the true precision of h is ~0.06–0.1% |
| "the table was built from the 293 kA set, with a 0.5 m x offset" | checked 2026-12-16 with δE free: built from **300 kA**, the 293 kA match was the energy offset; the **0.5 m x offset is confirmed** and explains most of the slice-to-slice differences |
| "mirror residuals ⇒ systematic" | withdrawn: noise in h would also give mirror residuals |

## 4. What still holds

- **The weight method is right in principle.** Nominal and varied differ only in the flux, and GENIE follows the flux (μ = 0.94 ± 0.05). If the weights reproduce the flux ratio, they hold for any observable. Hence **validate at flux level**, not at event level.
- **Linearity holds**, with a small curvature: μ(−1σ) − μ(+1σ) ≈ 0.05–0.07, ~3% of the effect per side, which a symmetric $1 \pm h$ cannot describe. "−1σ = mirrored +1σ" is fine.
- **Geometry matters little.** The shape of the disagreement does not depend on the location; the y extent only moves the common level of μ (by ~0.05).
- **The original table, in full:** built from the 300 kA set, slices in ND-LAr coordinates (0.5 m off the beam axis), energy axis offset by ~0.22 GeV. With both accounted for, the amplitude agrees within ~5–10% depending on slice and on the unknown y region. In SAND via caffluxweighter both defects apply; the SAND table has neither.
- **For SAND, use the SAND table** (300 kA, x = 0 on the beam axis, mass-weighted over volSAND). Checked on 2026-12-16 against an independent flux at SAND: **no energy offset** (δE = +0.01–0.05 GeV, against +0.20–0.28 for the original in the same test). Results obtained with it stand.

## Takeaways

1. **Main, reportable result:** the HornCurrent h in the official 2023 file have the energy axis shifted by ~0.25 GeV, and the slices are 0.5 m off the beam axis (ND-LAr convention). Once corrected, the amplitude is right to a few % on the central slice and on SAND. Report it to the `duneanafluxtools` / pweather maintainers: it affects every ND analysis using these weights.
2. **The weights can be used** (SAND table, or the official one corrected for the offset). Only HornCurrent is validated; the other parameters are not.
3. **The event-level test is a sanity check, not a validation.** It excludes large errors but goes no further than ~40% of the effect, limited by MC statistics and by the nominal flux noise (reused dk2nu files).
4. **Next productions:** nominal with distinct dk2nu files (≥ 1000, no reuse), events scaled accordingly, flux noise in the fit (bootstrap per file). Give Zarko a day's notice before big productions (g4lbnf tag), sort out the ROOT version with Alex.
5. **Natural next step** (Zarko): with weights reliable to a few %, a horn-current scan to find the smallest change SAND sees in 12 h / 1 day / 1 week, and a linearity check over several values.

## Open

- [x] Slices [1,2) and [2,3) m after the shift: μ = 1.08–1.10 → mostly the 0.5 m x offset (2026-12-16).
- [x] Check whether the SAND table inherits the offset → no (2026-12-16).
- [x] 293 kA test with δE free → 300 kA preferred, 0.5 m confirmed (2026-12-16).
- [ ] Redo the current scan with the shifted h.
- [ ] Rerun SAND-xy exactly with the shift.
- [ ] Production issues: the no-cut excess outside the FV; the TRUE matched anomaly (+12%) over the whole volume.
- [ ] Report the offset to the file maintainers; check the other Focussing parameters.

## Related
- [[Beam monitoring]]
- [[About statistical error propagation]]
- [[Error handling in CAFAna]]
- [[POT scan]]
