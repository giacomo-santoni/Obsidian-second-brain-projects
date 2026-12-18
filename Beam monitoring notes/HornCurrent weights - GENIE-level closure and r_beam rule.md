---
tags: [beam-monitoring, sand, flux, systematics, horncurrent, genie]
date: 2026-12-18
---

# HornCurrent weights: GENIE-level closure in SAND and the r_beam rule

**Result.** The HornCurrent h of `flux_variations_FD_and_PRISM_2023.root` must be read as a function of the **distance from the beam axis**, not of |x|:

$$\text{slice} = 4 + \lfloor r_\text{beam} - 0.6\ \text{m} \rfloor, \qquad w = 1 \pm h(E - 0.20\ \text{GeV})$$

with $r_\text{beam}$ computed in the DUNEND frame of GENIE (rotation −0.101 rad about x; hall (0, 0.05387, 6.66) m = beam (0, 0, 562.1179) m).
- Fit over all SAND, νμ FHC: offset −0.61 ± 0.05 m, δE = 0.203 ± 0.012 GeV.
- The same values come out in every |x|, |y| and r region.
- Exactly −0.5 m (hist 3 on axis) is disfavoured at ~2.4σ, but it is almost equivalent in normalisation.
- **Validated for νμ FHC only.**

## Why GENIE level

All of today's work starts from the **GENIE events** in SAND (nominal and HornCurrent ±1σ productions), not from the flux at chosen points. The aim is to be as close as possible to what the analysis really sees.

**Locations are no longer chosen by hand.** The earlier flux-level tests ([[HornCurrent weights - location tests and 0.25 GeV energy offset]], [[HornCurrent table vs dk2nu fluxes and SAND table]]) evaluated the flux at points or windows that I picked: on axis, slices in x with an arbitrary |y| window, a uniform SAND grid.
- The answer depended on that choice. In particular x and y are degenerate, because h depends mainly on r: narrowing |y| raises h, a shift in x lowers it.
- The best x offset (≈ 0.5 m) was therefore partly an artefact of the window.

**At GENIE level the vertices come from the simulation itself.** They follow the real SAND geometry and mass distribution (ECAL and yoke at large radius, STT inside) and the flux × cross-section weighting. The weight is tested exactly on the population of events that the analysis uses, with nothing put in by hand.

**This is what broke the x–y degeneracy** and showed that the right variable is r_beam.

## 1. GENIE nominal vs varied vs weighted
- Samples: SAND GENIE nominal and HornCurrent ±1σ, ~1000 files each, 1e15 POT per file. ~9.8M events per sample.
- FluxWeighter as it is: μ = 0.85 / 0.76 (−1σ / +1σ). With h(E − 0.25): 1.03 / 0.93.
- The x-shift variants (|x| + 0.5, signed "slice −3") cannot be told apart. The independent varied samples limit μ to ±5%.

(varied − weighted)/nominal for all the variants: without the E shift (blue, brown) the table overshoots the dip and the peak, while the shifted variants agree within the errors and are indistinguishable from each other.
![[2026-12-18_hc-genie-variants-numu.png]]

## 2. Closure on the same events (the real test)
- **New dk2nu flux grid** covering SAND in the hall frame: x and y in 0.25 m bins, z in 2.5 m bins, the table E bins, all dk2nu files.
  - Validation: grid R± applied to nominal GENIE reproduces the varied GENIE samples (χ² 20/17, 18/17).

Grid validation at −1σ: nominal × R(grid) against the varied GENIE sample, pulls within ±2σ.
![[2026-12-18_hc-grid-validation-neg.png]]

- **Same events for both weights.** h_true = (φ₊ − φ₋)/(2 φ_nom) is compared with h_table on the same 9.1M νμ events. The GENIE statistics cancel, and the precision on μ is ~0.2%.
- **Slices from |x|:** the best x shift depends on the region (+0.8 m at |x| < 1, ~0 at 2–3 m). It grows with |y_beam| from −0.6 to +1.4 m, so **the problem is r, not x**.
- **Slices from r_beam:** the best offset is ~−0.6 m in all 24 |x| × |y| bins, with μ = 0.97–1.01.

Event-averaged h, true (black) vs table, over all SAND, for the FluxWeighter mapping, the E shift only, |x| + 0.5, slice −3 and the best |x| shift; bottom: (table − true)/true. No mapping in |x| follows the true shape everywhere.
![[2026-12-18_hc-closure-residuals-all.png]]

**The key plot.** Left: μ (true/table) in bins of |y_beam| for each |x| range; slices from |x| (full points) drift from 1.06 to 0.86 with |y|, slices from r_beam without offset (open squares) are off by +5–15%. Right: best offset per bin; from |x| it grows with |y| (−0.6 → +1.4 m), from r_beam it is flat at −0.6 m in every bin.
![[2026-12-18_hc-closure-x-vs-r-ybins.png]]
- **2D scan** in (r offset, δE), slices from r_beam, one panel per region. The minimum (red star) is at −0.6 m, 0.20 GeV in every region; white contours are 1σ and 3σ (scaled by χ²min/ndf); the dotted line is −0.5 m.

![[2026-12-18_hc-closure-r2d-scan.png]]

- **What remains:** even at the minimum χ² ≈ 775/17. Shape residuals stay (wide table bins, non-linearity), but the normalisation is within 1–3% of the effect everywhere.

## 3. Checks with the new rule
- GENIE, all SAND, χ²/ndf (−1σ / +1σ, 18 bins):

| rule | χ²/ndf (−1σ / +1σ) |
|---|---|
| FluxWeighter | 49.9 / 54.1 |
| E shift only | 37.5 / 24.2 |
| **new rule** | **31.9 / 17.8** |

- The largest gain is at r_beam > 2.5 m.

FluxWeighter as it is (h(E), slice from |x|): the weighted ratio overshoots the effect at both ±1σ.
![[2026-12-18_hc-genie-fluxweighter-numu.png]]

New rule (h(E − 0.20), slice from r_beam − 0.6): weighted and varied agree within the GENIE statistics (the 8–9 GeV pull at −1σ is a nominal fluctuation, present with every rule).
![[2026-12-18_hc-genie-newrule-numu.png]]

- Flux at the ND point (0, 0, 574 m), where r = 0 and so hist 3 is used: pull χ² goes from 1045 to 138 at +1σ and from 704 to 52 at −1σ. Compare with [[HornCurrent weights - location tests and 0.25 GeV energy offset]] (same plot with slice 4, h(E)).

![[2026-12-18_hc-nd-pos-newrule.png]]
![[2026-12-18_hc-nd-neg-newrule.png]]

- μ(−1σ) − μ(+1σ) ≈ 0.1 remains in every case. This is non-linearity, which a symmetric $1 \pm h$ cannot describe.

## 4. Implementation and production
- **Analysis-level weight.** `genie_level_hc/hc_weight.py` computes the weight from E and the vertex, so the rule can be changed without rerunning jobs.
  - The CAF `rec.mc.nu.vtx` is verified to be the GENIE hall frame, to 2e-4 cm.
  - With mapping="fold", dr=0, dE=0 it reproduces caffluxsyst to 6e-8.
- **Production uses the standard table.** The SAND table is not used in production.
  - The installed caffluxsyst build had been loading `..._SAND.root` since 2026-12-04, so the `_SANDwgts` outputs used it.
  - Fixed on 2026-12-18 and the nominal resubmitted (cluster 23847834).
- **duneanafluxtools patch, only once the rule is final:**
  - r_beam in `CAFInterface.h`;
  - no `fabs` in `GetFocussingBin`;
  - HornCurrent only.
  After the patch, only caffluxsyst needs rerunning.

Details and paths: `flux-files-studies/HANDOFF_horncurrent_2026-12-18.md`.

## Open
- [ ] Check the first caffluxsyst output (cluster 23847834) with hc_weight (standard table).
- [ ] Validate the r_beam rule for ν̄μ, νe, RHC and the other Focussing parameters.

## Related
- [[HornCurrent reweight vs varied - synthesis]]
- [[HornCurrent weights - location tests and 0.25 GeV energy offset]]
- [[HornCurrent table vs dk2nu fluxes and SAND table]]
- [[Flux systematics weights]]
