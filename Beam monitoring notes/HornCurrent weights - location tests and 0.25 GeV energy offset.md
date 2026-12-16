---
tags: [beam-monitoring, sand, flux, systematics, horncurrent, dk2nu]
date: 2026-12-15
---

# HornCurrent weights: location tests and the 0.25 GeV energy offset

**Question.** Take the nominal dk2nu sample (300 kA, OEDS21) and reweight it with $1 \pm h(E, \text{slice})$, where $h$ is the HornCurrent 1σ shift in `flux_variations_FD_and_PRISM_2023.root` (`FluxParameters/Focussing/HornCurrent/ND_nu_<sp>_<slice>`). Does the result reproduce the dedicated dk2nu samples at −1σ (297 kA) and +1σ (303 kA)?

This follows section 12 of [[HornCurrent table vs dk2nu fluxes and SAND table]]. There the original table already looked wrong in amplitude (μ ≈ 0.86–0.91) and in shape ("h rises ~0.15–0.2 GeV earlier than the real shift"). This note tests the same thing at three locations. Its main result is that **the energy axis of h is shifted by about +0.25 GeV**: $h_\text{file}(E) \approx h_\text{true}(E + 0.25\ \text{GeV})$.

## Setup (common to all tests)

- **Samples:** nominal 1007 files (1.01e9 POT); −1σ 1010 files; +1σ 1009 files. Same POT within 1%. The samples are statistically independent: the same run number holds different events.
- **Flux at a point:** a numpy port of `calcEnuWgt` (`hc_reweight_check.loc_weight`). Each entry is weighted by weight × `nimpwt` and normalised to POT.
- **Binning:** fine bins of 0.25 GeV over 0–20 GeV, rebinned afterwards to the edges of h. h has 0.25 GeV bins up to 4 GeV, then wide bins (for example 4–4.5, 4.5–5.75, 5.75–8.5, 8.5–13 GeV in slice [0,1) m).
- **Weighted** = nominal × (1 ± h). The FluxWeighter convention is used: `FindFixBin` in E, and weight 1 outside the histogram.
- **Errors:** MC statistics only. Varied and nominal are independent. For the weighted spectrum the per-event variance is used, in the wide binning (`AC`).
- **Plots:** each test has a percentage version and a pull version. The top two pads are the same in both: the spectra, then varied/nominal (red) and weighted/nominal = 1 ± h (blue). The bottom pad shows either (varied − weighted)/nominal in % or the pull $(\text{varied} - \text{weighted})/\sqrt{\sigma^2_\text{var} + \sigma^2_w}$. χ² is computed for E < 10 GeV (19 bins).
- **Code:** `beam_monitoring/flux-files-studies/`. The scripts are listed in the last section.

> [!note] h has no errors
> The histograms in the file are filled with `SetBinContent`, without Sumw2, and `fEntries` equals the number of filled bins. The ROOT "errors" are just √content. From the residual after the shift (see below), the real precision of h is about 0.06–0.1% per bin.

---

## 1. Test A: on-axis point

**Where:** one point at (x, y) = (0, 0), z = 574 m in beam coordinates. Every neutrino uses h of slice [0,1) m.

| | −1σ | +1σ |
|---|---|---|
| χ²/ndf (19 bins) | **685/19** | **1047/19** |

(varied − weighted)/nominal in %, errors ~0.06–0.15%:

| E (GeV) | −1σ | +1σ |
|---|---|---|
| 2.25–2.50 | +0.33 | −0.40 |
| 2.75–3.00 | +0.36 | −0.46 |
| 3.25–3.50 | +0.79 | −1.05 |
| 3.50–3.75 | +0.84 | −1.16 |
| 4.00–4.50 | −0.84 | +0.60 |
| 4.50–5.75 | −0.37 | +0.83 |

- **Up to ~1% residuals**, against statistical errors of ~0.1%. This is far outside statistics.
- **On the rising edge (2.25–3.75 GeV)**, 1 ± h is larger in size than the real shift (blue outside red). **At the peak (4–4.5 GeV)** it is smaller.
- **Below 2 GeV there is a sawtooth** of ±0.3–0.4%, alternating sign from bin to bin.
- **The two columns are mirror images.** This does not prove that the effect is systematic. h enters as +h in one column and −h in the other, so noise in h would give mirror residuals too.

![[2026-12-15_hc-onaxis.png]]
*On-axis point, νμ, −1σ (left) and +1σ (right). Bottom: (varied − weighted)/nominal [%].*

![[2026-12-15_hc-onaxis-pull.png]]
*Same, with pulls in the bottom pad (bars as wide as the bin, ±1σ and ±2σ bands).*

## 2. Test B: average over the first slice, [0,1) m

**Why:** h is defined as an average over a slice, not at a point. A point may have a sharper spectrum than the slice average, so this test compares like with like.

**Where:** a 4 × 6 grid at z = 574 m (ND-LAr), x = 0.125 … 0.875 m and y = 0.125 … 1.375 m (|y| < 1.5 m, with y → −y symmetry). The points have equal area, so the plain mean is the area average. All points use h of slice [0,1) m (histogram `ND_nu_numu_4`, because the off-axis axis starts at −4 m).

| | −1σ | +1σ |
|---|---|---|
| χ²/ndf | **701/19** | **1205/19** |

- **Averaging over the slice does not help:** the χ² is about the same as on axis.
- **The peak residual moves:** the slice average has a broader, lower peak than the on-axis point. The 4–4.5 GeV bin now goes the other way (weighted above varied at +1σ), and the 4.5–5.75 GeV bin is the largest residual (+6σ at +1σ).
- **The rising-edge residual (2.25–3.75 GeV, up to +10σ / −13σ) and the sawtooth below 2 GeV are unchanged.** So these do not come from point-vs-average geometry.

![[2026-12-15_hc-ndslice0.png]]
*Average over slice [0,1) m at z = 574 m, νμ. Bottom: residual [%].*

![[2026-12-15_hc-ndslice0-pull.png]]
*Same, with pulls.*

## 3. Test C: SAND, 10 × 10 x–y grid

**Why:** this is the case relevant for SAND. Neutrinos across the SAND face fall into different slices of h.

**Where:** z = 594 m. The grid has steps of 0.25 m with |x|, |y| < 2.5 m, using the x → −x and y → −y symmetries. Each grid point uses h of its own slice, with x back-propagated to the ND plane (z = 574 m). With |x| < 2.5 m, slices [−3,−2) … [2,3) m contribute.

| | −1σ | +1σ |
|---|---|---|
| χ²/ndf | **533/19** | **992/19** |

(varied − weighted)/nominal in % (errors ~0.05%):

| E (GeV) | −1σ | +1σ |
|---|---|---|
| 2.75–3.00 | +0.45 | −0.56 |
| 3.25–3.50 | +0.35 | −0.56 |
| 3.75–4.00 | +0.26 | −0.55 |
| 4.00–4.50 | +0.26 | −0.44 |
| 4.50–5.75 | −0.14 | +0.30 |

![[2026-12-15_hc-sandxy.png]]
*SAND (z = 594 m), average over the 10 × 10 grid, νμ. Bottom: residual [%].*

![[2026-12-15_hc-sandxy-pull.png]]
*Same, with pulls.*

### Why the SAND-xy plots look so similar to the other two

The SAND grid has a different z (594 m), covers a 5 × 5 m area and mixes five slices of h. Still, its residuals have the same shape as in tests A and B:
- a mirror pattern between −1σ and +1σ;
- weighted larger than varied on the rising edge (2.25–4 GeV);
- the same sawtooth below 2 GeV.

The reasons:

1. **The cause is in h, not in the geometry.** All three tests compare the same samples with the same h, which has the same energy misalignment in every slice (section 4). If the true h(E) is read at the wrong energy, the error is
   $$\Delta(E) \simeq \delta E \cdot \frac{dh}{dE}.$$
   This depends only on the *shape of h in energy*: it is large where h changes fast (the rising edge and the falling edge of the peak), and it changes sign below 2 GeV where h zig-zags. All slices have their rising edge at 2.5–4 GeV, so the residual looks the same wherever you average.
2. **The geometry hardly matters.** SAND at z = 594 m and ND-LAr at 574 m see almost the same angles. Moving the on-axis point from 574 to 594 m changes nothing: in the 2.25–4.5 GeV band the shift is +0.40% vs +0.42% at −1σ, and χ² is 685 vs 706. A slice-by-slice test at ND-LAr (`HornCurrent-ND-slice-by-slice-numu.png`) gives the same disagreement in every slice.
3. **The residual is smaller in SAND-xy (±0.5% instead of ±1%) because averaging over 5 m smooths the peak.** The on-axis spectrum has a narrow peak at 4–4.5 GeV that a slice-averaged h with 0.25–0.5 GeV bins cannot follow. The SAND average is broad, like the slice average that h describes. What is left in SAND-xy is mostly the rising-edge term δE·dh/dE.
4. **The per-point map confirms it.** In the 2.25–4.5 GeV band, the real shift is almost uniform over the grid: −1.06 to −1.11% at −1σ, +0.90 to +0.98% at +1σ. The weighted shift is a step function by slice: −1.53 / −1.35 / −1.20%. In other words, h looks 40% too large in that band. That is not a geometry effect: integrating a misaligned h over a rising edge gives too large a value, and more so where the edge is steeper (slice [0,1) m).

![[2026-12-15_hc-sandxy-discrepancy-map.png]]
*Per grid point, 2.25–4.5 GeV, no shift. Left: real shift (uniform). Middle: 1 ± h (steps at the slice edges, dotted). Right: difference and pull.*

### Conclusions from the three location tests (before the shift)

- The reweight with the original h does **not** reproduce the varied samples at flux level, at any location. χ² ranges from 530 to 1200 for 19 bins, with residuals up to 1% against ~0.1% errors.
- **It is not geometry.** On axis, the slice average, the SAND grid, and moving z from 574 to 594 m all give the same pattern.
- **It is not nominal noise or non-linearity.** The non-linear part $s = (\phi_+ + \phi_-)/(2\phi_\text{nom}) - 1$ is only 0.05–0.1% RMS. It does explain the small asymmetry in the band (−1.07% vs +0.94%), which a symmetric 1 ± h cannot describe, but not the main disagreement.
- **The disagreement has the shape δE·dh/dE.** This is what led to the energy-offset test below.

---

## 4. The 0.25 GeV energy offset

### How I got there

1. **Measuring h directly from dk2nu ("method B").** Instead of comparing spectra, compare h itself with
   $$h_\text{dk2nu} = \frac{\phi_+ - \phi_-}{2\,\phi_\text{nom}},$$
   computed from the three dk2nu samples for each slice at z = 574 m. Its statistical error is 0.01–0.06% per bin. h_file has no errors, so this is the cleanest comparison possible.
2. **The sawtooth below 2 GeV is real.** It shows up with the same shape in h_file and in h_dk2nu, which come from independent productions. Noise would not reproduce itself. But **the two curves are one bin apart**: the sawtooth of h_file is one bin to the left of that of h_dk2nu.
3. **The same lag is on the rising edge.** h_file rises earlier than h_dk2nu. Section 12 of the table note had already seen this ("~0.15–0.2 GeV too early"), but read it as a wrong slope.
4. **Test:** compare $h_\text{file}(E)$ with $h_\text{dk2nu}(E + 0.25)$, computing h_dk2nu in windows [E_lo + 0.25, E_hi + 0.25) from the fine bins. I chose 0.25 GeV because it is the **step of the fine grid**: the smallest shift that can be computed exactly without new jobs. It was not fitted at first.

| νμ, slice | χ²/ndf, h_file vs h_dk2nu(E) | vs h_dk2nu(E + 0.25) |
|---|---|---|
| [0,1) m | 3729/19 | **149/19** |
| [1,2) m | 2516/19 | **353/19** |
| [2,3) m | 2328/20 | **443/20** |

Below 2 GeV, with the shift, χ² ≈ 50/8 in all slices.

![[2026-12-15_hc-h-dk2nu-vs-file-numu.png]]
*Top: h_file (black), h_dk2nu (red), h_dk2nu(E + 0.25) (orange), non-linear part s (green). Middle: differences. Bottom: pulls. The orange points (with the shift) follow h_file, including the sawtooth.*

### It is an energy shift, not a bin-index shift

The obvious bug would be values written one bin off. That would mean $h_\text{file}[i] = h_\text{dk2nu}[i+1]$ in the file's own binning. Below 4 GeV this is the same as a 0.25 GeV shift, because the bins are 0.25 GeV wide there. Above 4 GeV the bins are wide (0.5–4.5 GeV), so the two hypotheses give different predictions:

| νμ, slice | same bin | next bin (index shift) | energy shift (continuous fit) |
|---|---|---|---|
| [0,1) m | 3234/19 | 2032/19 | 205/18 |
| [1,2) m | 2011/20 | 1501/20 | 347/18 |
| [2,3) m | 1784/20 | 944/20 | 424/18 |

With the index shift, the pulls in the wide bins reach +20 to +39 (for example h_file[4.5–5.75] = 2.93% against h_dk2nu[5.75–8.5] = 0.60%). Above 4 GeV the *same* bin agrees better. So the content is not in the wrong bin. **The whole energy axis is offset by ~0.25 GeV.** In wide bins an offset of 0.25 GeV is diluted, and you barely see it.

### Continuous fit of δE (2026-12-16)

`hc_dE_fit.py` computes h_dk2nu in windows [lo + δ, hi + δ) for any δ. It interpolates the cumulative sums of $(\phi_+ - \phi_-)/2$ and $\phi_\text{nom}$, which keeps integrals exact at multiples of 0.25. Three interpolants (linear, cubic, Akima) estimate the systematic.

**Closure test:** I merged the data into 0.5 GeV bins and built a fake h_file with a known +0.25 offset, half a coarse bin, which is the worst case. The fit gives 0.23–0.24 (cubic and Akima) and 0.26–0.29 (linear). So the interpolation bias is up to ±0.02–0.04 GeV.

| νμ, slice (cubic) | 0.25–2 GeV | 2–4 GeV | 4–13 GeV | all |
|---|---|---|---|---|
| [0,1) m | 0.225 ± 0.016 | 0.222 ± 0.012 | 0.20 ± 0.08 | 0.221 (205/18) |
| [1,2) m | 0.215 ± 0.018 | 0.223 ± 0.031 | 0.04 ± 0.12 | 0.209 (347/18) |
| [2,3) m | 0.220 ± 0.023 | 0.268 ± 0.069 | 0.03 ± 0.12 | 0.234 (424/18) |

Errors are scaled by √(χ²/ndf). The three interpolants agree within ~0.01 GeV.

- **δE ≈ 0.22–0.23 GeV below 4 GeV**, consistent across slices and energy ranges. This is compatible with 0.25 within the interpolation systematic.
- **A constant offset, not an energy scale.** $E' = E(1+k)$ gives χ² 820–980/18. A constant offset gives 205–424/18, and adding b·E hardly helps (b = −0.002 in slice [0,1) m).
- **Above 4 GeV δE cannot be measured** (3 wide bins).
- **The total χ² is still well above 1**, so the offset is the main effect but not the only one.
- **ν̄μ is inconclusive** (minima scattered between −0.1 and +0.7 GeV, closure off). νe and ν̄e have too little statistics.

![[2026-12-16_hc-dE-fit-numu.png]]
*Top: χ²/ndf vs δE per energy range, cubic interpolation. Dotted lines: δE = 0, 0.25, 0.5 (exact points). Bottom: fitted δE per range and interpolant; grey dashed line: 0.25.*

### What could cause it

There is no physical reason for a constant 0.25 GeV offset. A change of horn current moves the flux peak, but that is already contained in the *shape* of h, not in its energy axis. Candidates, from most to least likely:

1. **An off-by-one on a fine 0.25 GeV grid, before rebinning.** Suppose h was first built on 0.25 GeV bins and then merged into the final variable binning, and somewhere a fine-bin index was off by one (ROOT counts bins from 1, numpy arrays from 0, `np.digitize` returns i+1). Every fine bin would then be labelled 0.25 GeV too low. After the merge this shows up as an energy offset, not an index offset. That is exactly what is observed: 0.25 GeV is the fine-bin width, the offset is constant in E, and it is diluted in wide bins.
2. **Mixing up lower and upper bin edges** when energies were assigned to bins during the production.
3. **A different beam configuration from OEDS21.** If the file was made with a beam whose peak is ~0.25 GeV lower, h would be offset for a physical reason, and the file would simply not apply to these samples. The fit disfavours this, because an energy scale is much worse than a constant offset, and a different beam would more likely change the shape as a whole. It cannot be ruled out from the file, though: **the file contains no nominal flux** and no metadata (titles `huncert<i>` / `FDuncert`, no axis titles, nothing in the README or in the 2 git commits of `duneanafluxtools`).

**Clues for a sloppy edge construction** (all Focussing parameters):
- Every histogram has **one bin more than values**: `fEntries` = N for N+1 bins, the last bin [X, 119.5) is always empty, and the last edge is always 119.5.
- From slice 12 on, the **first bin has zero width** (edges `[0, 0, 0.25, …]`). `FindFixBin` never reaches it, so its value is lost (for example +0.10% in `ND_nu_numu_20`). This is a separate small bug for PRISM positions beyond 8 m.

These quirks do not prove the offset, but they make a bookkeeping error more plausible than a physics one. FluxWeighter reads h in the standard way (`FindFixBin` + `GetBinContent`, `FluxWeighter.cxx:467–565`), as my scripts do, and the underflow bin of the file is empty. So the problem is in the file, not in how it is read.

---

## 5. The three location tests again, with h(E − 0.25)

Weighted = nominal × (1 ± h(E − 0.25 GeV)): each neutrino gets the h value 0.25 GeV *lower* than its energy. The shift is a multiple of the fine bin, so the calculation is exact for the on-axis point and for the slice average.

For SAND-xy the shifted version is rebuilt from the per-point spectra, with h taken from the slice of x_SAND instead of the back-propagated x_ND. Without the shift this rebuild differs from the exact result by at most 3e-5. The exact rerun with the shift is listed under open points.

| χ²/ndf (19 bins) | −1σ, h(E) | −1σ, h(E − 0.25) | +1σ, h(E) | +1σ, h(E − 0.25) |
|---|---|---|---|---|
| A. on-axis point (574 m) | 685 | **190** | 1047 | **153** |
| B. slice [0,1) m average | 701 | **98** | 1205 | **64** |
| C. SAND 10 × 10 grid (594 m) | 533 | **108** | 992 | **72** |

χ² drops by a factor of 4–19 in every test. The best agreement is with the **area averages** (B and C), which is what h is supposed to describe.

### A. On-axis point, shifted

- From 2 to 3.75 GeV the residual is now within ±0.1% (for example −0.03, −0.10, +0.07, −0.08% at −1σ).
- What is left is the **narrow on-axis peak** at 3.75–4.5 GeV (−0.66 / −1.14% at −1σ, +0.40 / +0.90% at +1σ). A slice-averaged h with 0.25–0.5 GeV bins cannot follow a single-point peak. This is the point-vs-area effect, not the offset.
- The **first bin, 0–0.25 GeV, cannot be corrected**: E − 0.25 < 0 has no h, so the weight stays 1.

![[2026-12-15_hc-onaxis-hshift0.25.png]]
*On-axis point with h(E − 0.25 GeV). Bottom: residual [%].*

![[2026-12-15_hc-onaxis-pull-hshift0.25.png]]
*Same, with pulls.*

### B. Slice [0,1) m average, shifted

- χ² 98/19 and 64/19: **the best agreement of all**, because this is exactly what h of that slice is defined on.
- The residual pulls are a few σ. With a real h precision of ~0.06–0.1% this is about what to expect, since h has no errors of its own and they are not in the χ².

![[2026-12-15_hc-ndslice0-hshift0.25.png]]
*Average over slice [0,1) m with h(E − 0.25 GeV). Bottom: residual [%].*

![[2026-12-15_hc-ndslice0-pull-hshift0.25.png]]
*Same, with pulls.*

### C. SAND grid, shifted

- The residuals are within **±0.3% over the whole spectrum**. At +1σ most bins are within ±2σ; the worst is 4–4.5 GeV (−0.22%, −2.9σ).
- At −1σ there is a small leftover at 3.25–4 GeV (−0.25 to −0.29%, ~−4σ). It is the same order as the non-linear part s at those energies (−0.1 to −0.15%) plus the precision of h.
- Note that the rising-edge residual that made SAND-xy look like tests A and B is gone. That residual was the offset.

![[2026-12-15_hc-sandxy-hshift0.25.png]]
*SAND grid with h(E − 0.25 GeV). Bottom: residual [%].*

![[2026-12-15_hc-sandxy-pull-hshift0.25.png]]
*Same, with pulls.*

### Conclusions

1. **The h histograms of the 2023 file have their energy axis offset by δE ≈ 0.22–0.25 GeV**: $h_\text{file}(E) \approx h_\text{true}(E + \delta E)$. It is a constant offset, not a scale and not a bin-index error. This is established for νμ in three independent ND slices.
2. With h(E − 0.25), the reweight reproduces the dk2nu ±1σ samples to **~0.1% (area averages) and ~0.3% (SAND grid)**. The remaining differences are the precision of h (~0.06–0.1%), the narrow on-axis peak, and a small non-linearity.
3. **Earlier conclusions that need revisiting:**
   - "h overestimates the effect by 10–20%" (μ ≈ 0.86–0.91, section 12) and "h overestimates by 40%" in the 2.25–4.5 GeV band: both are at least partly the offset.
   - "h rises 0.15–0.2 GeV too early": this is the offset.
   - "the noise of the table is ±0.3–0.4% below 2.5 GeV": that sawtooth is real structure that was misaligned. The true noise of h is ~0.06–0.1%.
   - "no current reproduces h, h is a smeared slope" and "the table was built from the 293 kA set": to redo with the shifted h.
4. Withdrawn intermediate claims: "mirror residuals ⇒ systematic" (noise in h would also give mirror residuals); "σ_h ≈ 0.25%" (that came from the offset).
5. **Impact:** every ND analysis that uses HornCurrent weights from this file gets an h shifted by one fine bin. The other Focussing parameters probably have the same problem, because they share the edge quirks.

## Open points

- [ ] **Report the offset** to the maintainers of `duneanafluxtools` / the pweather file, and ask:
  - which beam configuration and dk2nu set were used;
  - the fine binning and how it was merged;
  - how the edges were built (the extra empty bin, and the zero-width bin from slice 12 on).
- [ ] Check the other Focussing parameters, where ±1σ dk2nu samples exist.
- [ ] Redo the amplitude μ fit and the current scan of section 12 with h(E − 0.25).
- [ ] Understand the residual in slices [1,2) and [2,3) m after the shift (−0.3 / −0.4% at 3.5–4.5 GeV, +0.2% above 5 GeV): y extent (I use |y| < 1.5 m), z, or a real difference.
- [ ] Rerun SAND-xy exactly with the shift (nominal only, 200 jobs, `batch/hc_sandxy.sub`), so it no longer depends on the x_SAND-slice approximation.
- [ ] Check the effect of the `potnum` correlation on the errors: sum the weights per (file, potnum, bin) before squaring.
- [ ] Decide whether the SAND table ([[HornCurrent table vs dk2nu fluxes and SAND table#9. SAND version of the HornCurrent table]]) inherits the offset or was built independently.

## Scripts (`beam_monitoring/flux-files-studies/`)

| script | what it does |
|---|---|
| `hc_reweight_plot_pm_hist.py [pull] [shift=0.25]` | test A: on-axis point. Note that `SAND = (0,0,57400)` in `hc_reweight_check.py` is z = 574 m, not 594 m. |
| `hc_nd_slice_check.py` / `_merge.py`, `hc_nd_slice_plot_pm_hist.py <slice> [pull] [shift=0.25]` | test B: slice average (batch jobs, `pkls/hc_ndslice_s*_{nom,neg,pos}.pkl`) |
| `hc_sand_xy_check.py`, `hc_sand_xy_plot_pm_hist.py [pull] [shift=0.25]` | test C: SAND grid |
| `hc_sand_xy_map_discrepancy.py` | per-point map, 2.25–4.5 GeV |
| `hc_h_dk2nu.py [pdg]` | method B: h_dk2nu, s_dk2nu, h_file vs h_dk2nu(E) and (E + 0.25) |
| `hc_dE_fit.py [pdg] [sigma_file%]` | continuous fit of δE, constant vs scale vs a + bE, closure test |
| `hc_pull_style.py` | common style of the pull pads |

Working notes, in Italian: `flux-files-studies/HANDOFF_horncurrent_2026-12-16.md`.

## Related
- [[HornCurrent table vs dk2nu fluxes and SAND table]]
- [[HornCurrent reweight vs varied sample]]
- [[About statistical error propagation]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
