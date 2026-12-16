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
   - "h overestimates the effect by 10–20%" (μ ≈ 0.86–0.91, section 12) and "h overestimates by 40%" in the 2.25–4.5 GeV band: both are the offset. With h(E − 0.25), μ = 1.00–1.05 for the area averages (section 6).
   - "h rises 0.15–0.2 GeV too early": this is the offset.
   - "the noise of the table is ±0.3–0.4% below 2.5 GeV": that sawtooth is real structure that was misaligned. The true noise of h is ~0.06–0.1%.
   - "no current reproduces h, h is a smeared slope" and "the table was built from the 293 kA set": to redo with the shifted h. Done for 293 kA in section 7b: with δE free the 300 kA set is preferred.
4. Withdrawn intermediate claims: "mirror residuals ⇒ systematic" (noise in h would also give mirror residuals); "σ_h ≈ 0.25%" (that came from the offset).
5. **Impact:** every ND analysis that uses HornCurrent weights from this file gets an h shifted by one fine bin. The other Focussing parameters probably have the same problem, because they share the edge quirks.

## 6. Amplitude fit μ, with and without the shift (2026-12-16)

This is the same fit as in [[HornCurrent table vs dk2nu fluxes and SAND table#3. Flux computation from the dk2nu files|section 3]] and section 12 of the table note. For each bin of h:
$$R - 1 = \mu\,(P - 1)$$
- R = varied/nominal per POT, and e is its statistical error;
- P = weighted/nominal, which is 1 ± h, or 1 ± ⟨h(E − 0.25)⟩ (flux-weighted inside the bin) with the shift;
- $\hat\mu = \sum(xy/e^2)/\sum(x^2/e^2)$ and $\sigma_\mu = 1/\sqrt{\sum x^2/e^2}$, with x = P − 1 and y = R − 1;
- δ90 = |μ̂ − 1| + 1.645 σ_μ (TOST margin at 90%).

μ = 1 means h has the right amplitude.

Two χ² are given:
- χ²_min, the shape after rescaling the amplitude (ndf = n − 1);
- χ²(μ = 1), h as it is (ndf = n). Over 0–10 GeV this χ²(μ = 1) is exactly the χ² of the plots in sections 1–5.

As in the table note, the bins are those with centre in 2–8 GeV, i.e. 2–8.5 GeV, 11 bins. Only the error on R is included, not the precision of h, so the χ² are inflated.

**Check:** without the shift, the on-axis point gives 0.913 / 0.847, against 0.912 / 0.847 in section 12. The slice average gives 0.853 / 0.793, against 0.857 / 0.799 there (that grid had 12 points, this one 24).

νμ, 2–8 GeV:

| location | h | σ | μ̂ | (μ̂ − 1)/σ_μ | δ90 | χ²_min/ndf | χ²(μ=1)/ndf |
|---|---|---|---|---|---|---|---|
| on-axis point (574 m) | h(E) | −1 | 0.913 ± 0.013 | −6.6 | 0.108 | 365/10 | 408/11 |
| | h(E) | +1 | 0.847 ± 0.014 | −11.0 | 0.175 | 446/10 | 567/11 |
| | h(E − 0.25) | −1 | 1.137 ± 0.016 | +8.6 | 0.163 | 79/10 | 153/11 |
| | h(E − 0.25) | +1 | 1.082 ± 0.017 | +4.8 | 0.110 | 76/10 | 100/11 |
| slice [0,1) m average (574 m) | h(E) | −1 | 0.853 ± 0.010 | −14.4 | 0.164 | 221/10 | 427/11 |
| | h(E) | +1 | 0.793 ± 0.011 | −19.3 | 0.225 | 351/10 | 723/11 |
| | h(E − 0.25) | −1 | **1.047 ± 0.012** | +3.8 | 0.067 | 45/10 | 59/11 |
| | h(E − 0.25) | +1 | **0.996 ± 0.013** | −0.3 | 0.026 | 14/10 | 14/11 |
| SAND 10 × 10 grid (594 m) | h(E) | −1 | 0.884 ± 0.010 | −11.4 | 0.132 | 145/10 | 275/11 |
| | h(E) | +1 | 0.815 ± 0.011 | −17.6 | 0.203 | 235/10 | 545/11 |
| | h(E − 0.25) | −1 | **1.048 ± 0.012** | +4.0 | 0.068 | 58/10 | 74/11 |
| | h(E − 0.25) | +1 | **0.981 ± 0.012** | −1.5 | 0.040 | 16/10 | 19/11 |

Over 0–10 GeV (19 bins) the picture is the same. With the shift: slice average 1.039 / 0.999, SAND grid 1.043 / 0.984, on-axis point 1.123 / 1.085. Without it: 0.84 / 0.77, 0.87 / 0.80 and 0.89 / 0.81.

![[2026-12-16_hc-mu-fit-numu.png]]
*Top: χ²(μ)/(n − 1) per location (exact parabolas). Dashed: h(E); solid: h(E − 0.25). Bottom: per bin, measured shift ±(R − 1) vs predicted ±(P − 1), per +1σ in %, with the fitted line μ·x. Black diagonal: μ = 1. Without the shift, the points on the rising edge (P − 1 ≈ 2–3%) lie well below the diagonal. With the shift they move onto it.*

**Interpretation**
- **The "h overestimates the effect by 10–20%" of section 12 was the offset.** Without the shift μ = 0.79–0.91 at every location. With h(E − 0.25), the area averages (which is what h describes) give **μ = 1.00–1.05**: the mean of ±1σ is 1.02 for the slice and 1.01 for SAND, with δ90 = 0.03–0.07. The amplitude of h is right once it is read at the right energy.
- **Why the offset biases μ low.** On the rising edge (2.5–4 GeV), h(E) = h_true(E + 0.25) is larger than the real shift at the same E, so x > y in the bins that carry most of the weight of the fit (large x, small errors). The least-squares slope therefore comes out below 1.
- **The shape also agrees:** χ²_min drops from 145–446 to 14–79 for 10 dof. At +1σ, the slice and SAND averages are at χ² 14–16/10, which is consistent with statistics.
- **On axis, μ ≈ 1.08–1.14 with the shift.** A single point has a narrower and higher peak (5.3% at 4–4.5 GeV) than the slice average that h describes. This is the point-vs-area effect of sections 1 and 5, not a defect of h. It is not relevant for SAND, where the flux is averaged over the volume.
- **μ(−1σ) > μ(+1σ) by 0.05–0.07 at every location**, with or without the shift. This is the small non-linearity (the symmetric part s, or a curvature of flux vs current), the same as the ~0.06 asymmetry in section 12. A symmetric 1 ± h cannot describe it; it is ~3% of the effect per side.

### μ slice by slice at ND-LAr

The same fit, applied to the averages over the three ND slices [0,1), [1,2) and [2,3) m (z = 574 m, |y| < 1.5 m, 4 × 6 grid each). Each average uses h of its own slice (`hc_mu_fit.py nd`). νμ, 2–8 GeV:

| slice | μ, h(E), −1σ / +1σ | χ²_min, h(E) | μ, h(E − 0.25), −1σ / +1σ | χ²_min, h(E − 0.25) |
|---|---|---|---|---|
| [0,1) m | 0.853 / 0.793 (±0.011) | 221 / 351 (10 dof) | **1.047 / 0.996** (±0.013) | 45 / 14 |
| [1,2) m | 0.942 / 0.872 (±0.013) | 229 / 291 (10 dof) | **1.112 / 1.046** (±0.016) | 41 / 32 |
| [2,3) m | 0.985 / 0.901 (±0.017) | 290 / 265 (11 dof) | **1.139 / 1.053** (±0.019) | 83 / 54 |

Over 0–10 GeV: with the shift 1.039 / 0.999, 1.101 / 1.047 and 1.127 / 1.056.

![[2026-12-16_hc-mu-fit-numu-NDslices.png]]
*As above, for the three ND slices.*

- **Without the shift, μ looks closer to 1 in slices [1,2) and [2,3) m** (0.87–0.99). That is misleading: χ²_min is 230–290 for 10–11 dof, so the slope is fitted through a wrong shape. The rising edge lies below the diagonal and the peak above, and the two partly cancel in μ.
- **With the shift the shape agrees in every slice** (χ²_min drops by a factor of 3–9). The amplitude is then exact in slice [0,1) m (mean of ±1σ: 1.02), but **h is 8–10% too small in slices [1,2) and [2,3) m** (means 1.08 and 1.10, 4–5σ from 1 per side).
- This is the same as the residual already seen after the shift in these slices (−0.3 / −0.4% at 3.5–4.5 GeV, open point below).

**Does the y extent matter?** The per-point spectra (`P`) let me redo the fit for smaller y regions without new jobs. Central values are exact; the errors are an upper bound, because the points share events.

| μ with h(E − 0.25), −1σ / +1σ | \|y\| < 0.25 m | < 0.5 m | < 1.0 m | < 1.5 m |
|---|---|---|---|---|
| slice [0,1) m | 1.097 / 1.051 | 1.093 / 1.044 | 1.071 / 1.025 | 1.040 / 0.995 |
| slice [1,2) m | 1.143 / 1.084 | 1.140 / 1.080 | 1.127 / 1.067 | 1.106 / 1.045 |
| slice [2,3) m | 1.148 / 1.066 | 1.145 / 1.065 | 1.136 / 1.057 | 1.124 / 1.045 |

(errors ±0.016–0.025; without the shift the same trend, e.g. slice [0,1) m 0.890 → 0.857 at −1σ, as in section 12: point → strip → slice.)

- **The y extent changes the overall level of μ**, by about −0.05 from |y| < 0.25 m to |y| < 1.5 m, and faster at larger y. It does **not** change the shape: the offset and the χ² pattern are the same for any y. This is what "the geometry does not matter" in section 3 refers to.
- **It moves all slices together.** Slices [1,2) and [2,3) m stay 0.05–0.07 above slice [0,1) m at every y. No single y region makes all three slices μ = 1: a larger region would bring slices [1,2) and [2,3) m towards 1, but push slice [0,1) m below 1 (it is already at 1.02 for |y| < 1.5 m).
- **So the y extent is not the explanation for the slice-to-slice difference.** Remaining candidates:
  - the x convention of the slices (the 0.5 m offset question of [[HornCurrent table vs dk2nu fluxes and SAND table#6. Offset test: are the table slices shifted by 0.5 m?|section 6 of the table note]]);
  - the dk2nu set the table was built from;
  - the precision of h. The y region used by the table only sets the common level.
- **μ(−1σ) − μ(+1σ) = 0.05–0.09 in every slice**: the same non-linearity as above.

## 7. Two open points checked: the SAND table, and 293 kA / 0.5 m (2026-12-16)

Both tests fit the table against h_dk2nu with the energy offset left free:
$$h_\text{table}[lo, hi) = \kappa \cdot h_\text{dk2nu}([lo + \delta E, hi + \delta E)),$$
with κ a free amplitude and δE scanned from −0.25 to 0.75 GeV. h_dk2nu in arbitrary windows comes from cumulative fine-bin sums (cubic interpolation, as in `hc_dE_fit.py`). Code: `hc_window_fit.py` (common), `hc_sandtable_offset.py`, `hc_293kA_xoffset.py`.

> [!note] κ is the inverse of μ
> κ = table / true. The μ of section 6 is true / table, so μ ≈ 1/κ.

### 7a. The SAND table does not have the offset

- **Code.** `sand_table/build_table.py` and `sand_fill.py` bin the true Eν with `searchsorted(edges, E, 'right') − 1`, and table bin i gets Δ of [E_i, E_{i+1}). By construction there is no offset.
- **Numerical check, independent.** Reference: h_dk2nu from the SAND-xy grid (z = 594 m, |x|, |y| < 2.5 m, nominal 1007 files, other code). Grid points are grouped by the SAND-table slice 4 + floor(|x|). The original table goes through the same fit as a control.

νμ, 0.25–13 GeV (17 dof):

| slice | original: δE [GeV] | SAND table: δE [GeV] | SAND: χ²(δE = 0) / χ²(δE = 0.25) |
|---|---|---|---|
| 4, \|x\| in [0,1) m | +0.196 ± 0.020 | **+0.047 ± 0.018** | 48 / 183 |
| 5, [1,2) m | +0.211 ± 0.018 | **+0.014 ± 0.020** | 43 / 263 |
| 6, [2,3) m | +0.277 ± 0.042 | **+0.027 ± 0.023** | 80 / 292 |

- **SAND table: δE ≈ 0** (+0.01 to +0.05 GeV, within the ±0.02–0.04 GeV interpolation bias of section 4). The original table, in the same fit, gives +0.20–0.28 GeV, as in section 4.
- So the SAND table is correctly aligned in energy, and the results obtained with it (sections 9–10 of [[HornCurrent table vs dk2nu fluxes and SAND table]]) are not affected by the offset.
- Its amplitude is κ ≈ 0.90–0.93 of the grid average. This is expected: the table is mass-weighted over volSAND (|y| up to 3.4 m around the SAND axis, dominated by the yoke), while the grid is an area average of |y| < 2.5 m around the beam axis. It also has wide bins above 4 GeV. The remaining χ²min/ndf of 2–4 comes from that geometry difference, which one κ per slice cannot absorb, not from energy alignment.

![[2026-12-16_hc-sandtable-offset-numu.png]]
*Top: h of the original table (black), of the SAND table (blue), and h_dk2nu at the SAND grid (red). Bottom: χ²/ndf vs δE, κ free.*

### 7b. 293 kA and the 0.5 m x offset, with δE free

Input: the fine (x, |y|, E) fluxes at the ND-LAr plane (z = 574 m) from 2026-12-04, `offset_test/results_20261204_1335` (300 kA: 300 with 272 files / 297 / 303 kA) and `test_293kA/results_20261204_1420` (293 / 290 / 296 kA, 1000 files each). Table slice i rebuilt as x in [−4 + i + s, −3 + i + s). Fit over slices 0–8 together with **one common δE and one common κ** (the table is one construction). 170 dof. The 300 kA nominal has only 272 files, but it enters h only through the denominator: negligible.

νμ, at the best s = +0.5 m:

| set | \|y\| window | δE [GeV] | χ²min / 170 | κ | χ²(δE = 0.25) |
|---|---|---|---|---|---|
| 300 kA | < 0.5 m | +0.227 ± 0.007 | **186** | 1.009 | 198 |
| 300 kA | < 1.5 m | +0.211 ± 0.005 | **325** | 1.058 | 376 |
| 293 kA | < 0.5 m | +0.166 ± 0.006 | 277 | 0.954 | 474 |
| 293 kA | < 1.5 m | +0.152 ± 0.005 | 476 | 1.008 | 834 |

Same numbers within ±25 in χ² and ±0.02 GeV in δE with linear, cubic and Akima interpolation.

**The 0.5 m offset in x is confirmed.** For both sets and both |y| windows, χ²min is lowest at s = +0.5 m, by a large margin (300 kA, |y| < 0.5 m: 563 at s = 0, 186 at s = +0.5). It does not depend on δE: the best δE hardly moves with s. The table slices are in ND-LAr coordinates, centred 0.5 m off the beam axis.

**The 293 kA hypothesis is not supported.**
- With δE free, the **300 kA set describes the shape better**: Δχ² = 91 (|y| < 0.5 m) and 151 (|y| < 1.5 m), still ≳ 50 after scaling by χ²/ndf.
- The 293 kA set **does not remove the energy offset**: it still needs δE ≈ 0.15–0.17 GeV. A lower current moves the focusing peak down by ~0.06 GeV, which absorbs part of the offset, but the shape gets worse.
- With δE = 0.25 fixed, as found in section 4, the gap is larger: 198 vs 474, 376 vs 834.
- The amplitude cannot decide: κ moves by ~5% with the |y| window, which is unknown, and it is close to 1 for both sets with one of the two windows.
- So the earlier support for 293 kA ("μ ≈ 1 on axis with the 293 kA set", section 7 of [[HornCurrent table vs dk2nu fluxes and SAND table]]) was produced by the energy offset. At δE = 0, a lower current partly mimics the offset.

**Consequence: the slice-to-slice residual of section 6 is mostly the x offset.** Per-slice κ at the best δE, |y| < 1.5 m, 300 kA:

| s | slice 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 1.09 | 1.13 | 1.16 | 1.13 | 1.01 | 0.94 | 0.91 | 0.86 | 0.86 |
| +0.5 m | 0.99 | 1.03 | 1.07 | 1.12 | 1.09 | 1.06 | 1.01 | 0.99 | 0.97 |

(errors ±0.013–0.033)
- At s = 0 the slices 4, 5, 6 give κ = 1.01, 0.94, 0.91, i.e. μ ≈ 0.99, 1.06, 1.10: the "h 8–10% too small in [1,2) and [2,3) m" of section 6. With s = +0.5 m the strong left/right trend disappears.
- A residual ±6% bump remains, highest in the slices next to the axis (3–5). This is the order of the |y|-window effect, and the true y region of the table is not known.

![[2026-12-16_hc-293kA-xoffset-numu.png]]
*Common fit over slices 0–8, νμ, vs the x offset s. Left: χ²min/ndf; middle: best δE; right: κ at the best δE. Blue 300 kA, red 293 kA; dashed |y| < 0.5 m, solid |y| < 1.5 m.*

### Conclusions of section 7

1. The **SAND table is free of the energy offset** (δE = +0.01–0.05 GeV, against +0.20–0.28 for the original in the same test). Results obtained with it stand.
2. The **original table**: built from the **300 kA** set (not 293 kA), with slices in **ND-LAr coordinates (+0.5 m)** and the energy axis offset by **~0.22 GeV**. Once these two are accounted for, the amplitude agrees within ~5–10% depending on the slice and on the (unknown) |y| window.
3. For SAND with caffluxweighter and the original table, both defects apply: wrong energy (0.22 GeV) and slices off by 0.5 m with respect to the beam axis in SAND. The SAND table has neither.

## Open points

- [ ] **Report the offset** to the maintainers of `duneanafluxtools` / the pweather file, and ask:
  - which beam configuration and dk2nu set were used;
  - the fine binning and how it was merged;
  - how the edges were built (the extra empty bin, and the zero-width bin from slice 12 on).
- [ ] Check the other Focussing parameters, where ±1σ dk2nu samples exist.
- [x] Redo the amplitude μ fit with h(E − 0.25) → μ = 1.00–1.05 for slice and SAND averages (section 6).
- [ ] Redo the current scan of section 12 with h(E − 0.25).
- [x] Understand the residual in slices [1,2) and [2,3) m after the shift (μ = 1.08–1.10 there, section 6) → mostly the 0.5 m x offset of the table slices (section 7b). A ±6% bump near the axis remains, of the size of the unknown |y|-window effect.
- [ ] Rerun SAND-xy exactly with the shift (nominal only, 200 jobs, `batch/hc_sandxy.sub`), so it no longer depends on the x_SAND-slice approximation.
- [ ] Check the effect of the `potnum` correlation on the errors: sum the weights per (file, potnum, bin) before squaring.
- [x] Decide whether the SAND table ([[HornCurrent table vs dk2nu fluxes and SAND table#9. SAND version of the HornCurrent table]]) inherits the offset → no: δE = +0.01–0.05 GeV (section 7a).
- [x] 293 kA set and 0.5 m x offset, with δE free → 300 kA preferred, 0.5 m offset confirmed (section 7b).

## Scripts (`beam_monitoring/flux-files-studies/`)

| script | what it does |
|---|---|
| `hc_reweight_plot_pm_hist.py [pull] [shift=0.25]` | test A: on-axis point. Note that `SAND = (0,0,57400)` in `hc_reweight_check.py` is z = 574 m, not 594 m. |
| `hc_nd_slice_check.py` / `_merge.py`, `hc_nd_slice_plot_pm_hist.py <slice> [pull] [shift=0.25]` | test B: slice average (batch jobs, `pkls/hc_ndslice_s*_{nom,neg,pos}.pkl`) |
| `hc_sand_xy_check.py`, `hc_sand_xy_plot_pm_hist.py [pull] [shift=0.25]` | test C: SAND grid |
| `hc_sand_xy_map_discrepancy.py` | per-point map, 2.25–4.5 GeV |
| `hc_h_dk2nu.py [pdg]` | method B: h_dk2nu, s_dk2nu, h_file vs h_dk2nu(E) and (E + 0.25) |
| `hc_dE_fit.py [pdg] [sigma_file%]` | continuous fit of δE, constant vs scale vs a + bE, closure test |
| `hc_mu_fit.py [scratch] [EMIN EMAX]` | amplitude fit R − 1 = μ(P − 1) for the three locations, with and without the shift (runs the three plot scripts in a scratch folder) |
| `hc_pull_style.py` | common style of the pull pads |
| `hc_window_fit.py` | common: h_dk2nu in arbitrary windows, fit h_table = κ·h_dk2nu(E + δE) with κ profiled |
| `hc_sandtable_offset.py [pdg]` | section 7a: SAND table and original vs h_dk2nu at the SAND grid, δE scan |
| `hc_293kA_xoffset.py [pdg]` | section 7b: 300 vs 293 kA set, x offset s, \|y\| window, common δE and κ over slices 0–8 (uses the 2026-12-04 parts in `flux_level_check/`) |

Working notes, in Italian: `flux-files-studies/HANDOFF_horncurrent_2026-12-16.md`.

## Related
- [[HornCurrent table vs dk2nu fluxes and SAND table]]
- [[HornCurrent reweight vs varied sample]]
- [[About statistical error propagation]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
