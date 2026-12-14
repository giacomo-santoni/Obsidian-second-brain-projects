---
tags: [beam-monitoring, sand, flux, systematics, cafana, statistics]
date: 2026-11-25
---

# HornCurrent reweight vs varied sample

Does reweighting the nominal sample with the HornCurrent −1σ flux weights reproduce the `horn_current_neg` sample, which was generated with a different flux? If it does, the weights are a reliable way to model a horn-current shift in SAND, and can be trusted for beam monitoring.

How the weights are computed, and the earlier 1-file comparison: [[Flux systematics weights]].

## Setup

- Macro: `lblpwgtools/bm_analysis/my_analysis_syst.C`. Output: `workspace/energy_reco_systs_weights_varied.png`.
- Nominal: `fast_reco/nominal/CAF_fluxsyst.flat/0000000/*.root` (24 files).
- Varied: `fast_reco/varied/horn_current_neg/CAF.flat/*.root` (25 files). This is the only varied sample available (no +1σ).
- Variable: reco `Enu.calo`, 50 bins over 0–20 GeV, no cuts applied.
- Universes from `Multiverse::Hypercross(systs, 1)`: 0 = nominal, 1 = −1σ (blue), 2 = +1σ (green).
- Varied sample scaled to the nominal POT with `ToTH1(pot_n)`.

| | POT |
|---|---|
| Nominal | 1.73215e18 |
| Varied | 1.80045e18 |
| Ratio varied/nominal | 1.0394 |

## What the plot shows (all files)

| Reco E [GeV] | varied / nom (red) | −1σ / nom (blue) | +1σ / nom (green) |
|---|---|---|---|
| 0.5–3 | ≈ 1.03–1.05 | ≈ 1.00 | ≈ 1.00 |
| 3.5–5 | ≈ 0.99–1.00 | ≈ 0.97–0.98 (dip) | ≈ 1.02–1.03 |
| > 6 | ≈ 1, scattered | ≈ 1 | ≈ 1 |

- The stat error on red is ~0.5% near the peak, so the 3–5% gap below 3 GeV is many σ **on the event error bars**.
- Blue and green are exact mirror images around 1. That is by construction: weight = $1 \pm \Delta$. So this plot **cannot test linearity**.

## Possible explanations and how to test each

| # | Hypothesis | Test |
|---|---|---|
| 1 | **Beam-simulation fluctuations.** The varied flux comes from its own beam simulation, whose random fluctuations are shared by every event and are **not** in the event error bars. | Compare the nominal and varied **flux histograms** with their errors. Best: compare two nominal fluxes with different seeds (nominal A / nominal B). |
| 2 | **Normalisation (POT).** The two samples count POT differently. | Raw event ratio vs POT ratio (1.0394). χ² after area normalisation. |
| 3 | **A different "−1σ".** The varied sample isn't the same kA shift as the table's 1σ, or other beam settings changed too. | Ask the producer which horn current was used; compare with the 1σ that defines the flux tables. |
| 4 | **Non-linearity.** The −1σ weight is just the +1σ response mirrored. | Needs a +1σ (or ±2σ) varied sample, or a table at another shift (e.g. the `_280kA_` variants). Not possible with current samples. |

### Linearity test (when a +1σ varied sample exists)

Per bin, with $R_\pm$ = varied/nominal at ±1σ:

$A = (R_+ - 1) + (R_- - 1)$

- Linear response: $A$ consistent with 0.
- A coherent shape in $A$: there is a quadratic (non-linear) term.

### What "statistical fluctuation" means here

Nominal and varied are independent MC productions. Even if the horn current did nothing, varied/nominal would scatter around 1 by the statistical errors. The question is whether the scatter is larger than that.

There are two kinds of statistical error:
- **Event statistics** (number of GENIE events): in the error bars; shrinks with more files.
- **Beam-simulation statistics** (finite number of protons in the flux simulation): fully correlated across all events from that flux; **not** in the error bars, and doesn't shrink with more GENIE files. With ~1.8M events this may now dominate.

### Flux-level comparison: how many files

- One nominal flux file vs one varied flux file is enough, **if** each is the full flux its sample was generated from (use the merged one if the production merged several beam-sim runs), the histograms carry errors (`Sumw2`), and both are taken at the SAND position, numu FHC, same binning and POT normalisation.
- Reading the varied/nominal flux ratio:
  - error bars ≳ 1% per bin below 5 GeV: beam-sim fluctuations alone can explain the +3–5% excess;
  - tiny error bars and the excess already present: it is a real feature of the varied flux;
  - no excess at flux level: look downstream (GENIE, reco, POT accounting).
- Two CAF files (one nominal, one varied) are **not** enough: ~2–4% per bin, larger than the effect.

## χ² tests (added to the macro, 2026-11-25)

Printed after the POT lines:

```
POT ratio   varied/nominal = ...
Event ratio varied/nominal = ...   (raw counts, each sample at its own POT)
Events after POT scaling: varied/nominal = ...

Chi2 tests on varied/nominal (HornCurrent):
H0: no effect (ratio = 1)            chi2/ndf = ... / ...   p = ...
H1: -1 sigma reweight (universe 1)   chi2/ndf = ... / ...   p = ...
H0, shape only (area normalised)     chi2/ndf = ... / ...   p = ...
H1, shape only (area normalised)     chi2/ndf = ... / ...   p = ...
```

Details:
- Errors = stat errors of $r_v$ (event statistics of both samples). Beam-sim fluctuations **not** included, so the p-values are a worst case for the weights.
- Bins with empty nominal are skipped.
- The shape-only H0 test scales varied to the **nominal** total. The shape-only H1 test scales it to the **−1σ universe** total, since the reweight itself lowers the total by ~1%. Both lose one degree of freedom ($\text{ndf} - 1$).
- `p = TMath::Prob(chi2, ndf)` (needs `#include "TMath.h"`).

Code:

```cpp
auto chi2_test = [&](const char* label, const TH1* ratio, const TH1* model, double scale, bool normalised) {
  double c = 0; int n = 0;
  for (int b = 1; b <= ratio->GetNbinsX(); ++b) {
    const double e = scale * ratio->GetBinError(b);
    if (e <= 0 || h_n->GetBinContent(b) <= 0) continue;
    const double m = model ? model->GetBinContent(b) : 1.;
    const double d = scale * ratio->GetBinContent(b) - m;
    c += d * d / (e * e); ++n;
  }
  if (normalised) --n;   // area normalisation uses up one degree of freedom
  std::cout << label << " chi2/ndf = " << c << " / " << n << "   p = " << TMath::Prob(c, n) << "\n";
};
const double area   = h_n->Integral()   / h_v->Integral();   // varied -> nominal area
const double area_u = hs[0]->Integral() / h_v->Integral();   // varied -> -1 sigma universe area
chi2_test("H0: no effect (ratio = 1)",          r_v, nullptr, 1.,     false);
chi2_test("H1: -1 sigma reweight (universe 1)", r_v, r_us[0], 1.,     false);
chi2_test("H0, shape only (area normalised)",   r_v, nullptr, area,   true);
chi2_test("H1, shape only (area normalised)",   r_v, r_us[0], area_u, true);
```

### How to read the results

- **Event ratio ≈ POT ratio (1.0394):** the POT in the files is consistent.
- **Full tests large, shape-only ≈ 1 per degree of freedom:** the disagreement is only normalisation.
- **Shape-only still large:** the shapes really differ. Beam-sim fluctuations (1) or a different horn-current shift (3) become the main suspects.
- **χ²(H1) < χ²(H0):** the −1σ reweight goes in the right direction, even if it doesn't match fully.

Possible outcomes:
- Normalisation or beam-sim fluctuations explain it: the weights aren't contradicted, but a higher-statistics beam simulation is needed to test them properly.
- The excess is real in the flux itself and the horn-current shift matches 1σ: the weights don't describe the variation well, which matters for beam monitoring.

## Macro fixes (2026-11-25)

- Legend: `SetHeader` keeps only one header, so the second call replaced the first; `AddEntry(Form(...))` with only a string looks up an object by name, giving empty entries. Now the event counts go in the labels: `Nominal (N)`, `Varied, horn current neg (N)`, `Universe i (±1σ, N)`.
- Universe colours chosen by hand: `kBlue + 1` (−1σ), `kGreen + 2` (+1σ), avoiding red (varied).

## Results without cuts (2026-11-25)

All files (24 nominal, 25 varied), reco `Enu.calo`, 50 bins 0–20 GeV, no cuts.

```
POT ratio   varied/nominal = 1.03943
Event ratio varied/nominal = 1.05608  (raw: 1.89231e+06 / 1.79182e+06)
Events after POT scaling: varied/nominal = 1.01602

H0: no effect (ratio = 1)                  chi2/ndf = 446.219  / 50   p = 5.31695e-65
H1: -1 sigma reweight (universe 1)         chi2/ndf = 665.478  / 50   p = 1.83422e-108
H0, shape only (area normalised)           chi2/ndf = 228.3    / 49   p = 5.94997e-25
H1, shape only (area normalised)           chi2/ndf = 131.915  / 49   p = 1.56102e-09
```

Universe ordering checked in `CAFAna/Core/Multiverse.cxx` (`Hypercross`): 0 = nominal, 1 = −1σ, 2 = +1σ. So `hs[0]` / `r_us[0]` = −1σ.

### Normalisation

| | varied / nominal |
|---|---|
| raw events | 1.056 |
| POT | 1.039 |
| events at equal POT | **1.016** |

- The varied histogram is scaled to the nominal POT, which is correct: the observable is compared at equal exposure. The 1.016 is **after** that scaling.
- At equal POT the varied sample has **+1.6%** more events. Event-stat error ≈ 0.1% (~1.8M events each), so ≈ 15σ. Same as the 1-file result (1.016 ± 0.006), so it is stable.
- The −1σ reweight predicts the opposite, about −1%. A weaker horn current should focus fewer pions, so fewer neutrinos, not more.
- So the total gap varied vs −1σ prediction is ~2.6%, as large as the horn-current effect itself.
- That's why the full H1 test (χ² 665) is **worse** than H0 (446): the reweight lowers the total while the varied sample raises it.

### Shape

- Shape only, the −1σ reweight improves χ² from 228 to 132 (Δχ² ≈ 96), so the reweight shape (dip at 3.5–5 GeV) goes in the right direction.
- Residual χ²/ndf ≈ 2.7 is still too much for event statistics alone.
- The tiny p-values only mean "rejected **if event statistics were the only error**". Beam-sim fluctuations are not included.

### Interpretation

- Event statistics are no longer the limit.
- The **normalisation excess is the main issue**. Most likely cause: the varied flux or its POT is normalised differently (per proton of its own beam sim, or a different POT per flux file), so "1 POT" in the varied files doesn't mean the same as in the nominal. POT scaling is only right if the stored POT matches the flux actually used.
- The leftover shape difference may be beam-sim fluctuations.

### Checks to do

- **Normalisation:** compare the **integrated flux per POT** at SAND in the nominal and varied flux files.
  - Varied already ~1.6% higher per POT: the excess comes from the flux normalisation, not GENIE or reco.
  - Equal per POT: look at how POT was accumulated in the varied CAFs (number of spills, POT per file).
- **Shape:** add an extra uncorrelated per-bin error $s$ in quadrature and find the value giving χ²/ndf ≈ 1 for shape-only H1.
  - $s$ ≲ 1%: plausible beam-sim fluctuation, so the shape is consistent with the reweight.
  - $s$ of several %: the shapes really differ; check the horn current used for the varied sample.

## Results with νμ CC + SAND FV selection (2026-11-25)

Same files and binning, with `kNuMuCC_SAND_FV` applied to both loaders: SAND particles, exactly 1 primary muon, and `inSANDFV` (= `inSANDInnerVol || inFrontECAL`). About 4% of the events survive (71k out of 1.8M).

```
POT ratio   varied/nominal = 1.03943
Event ratio varied/nominal = 1.02683  (raw: 72800 / 70898)
Events after POT scaling: varied/nominal = 0.987875

H0: no effect (ratio = 1)                  chi2/ndf = 63.8665  / 50   p = 0.0899272
H1: -1 sigma reweight (universe 1)         chi2/ndf = 52.4018  / 50   p = 0.380979
H0, shape only (area normalised)           chi2/ndf = 56.3967  / 49   p = 0.217937
H1, shape only (area normalised)           chi2/ndf = 51.8612  / 49   p = 0.362919
```

### Normalisation: matches the −1σ prediction

| | events at equal POT | ratio to nominal |
|---|---|---|
| Nominal | 70,898 | 1 |
| −1σ reweight (universe 1) | 70,199 | **0.990** |
| Varied (`horn_current_neg`) | 70,038 | **0.988 ± 0.005** |
| +1σ reweight (universe 2) | 71,597 | 1.010 |

- Error: $\sqrt{1/72800 + 1/70898}$ ≈ 0.5%.
- Varied vs −1σ: 0.2% apart, well within errors. About 2.3σ from "no effect" and about 4σ from +1σ.
- The +1.6% excess seen without cuts is **gone**.

### Shape: consistent too

- H1 fits well: χ²/ndf ≈ 1 (52.4/50 full, 51.9/49 shape only, p ≈ 0.37).
- H1 preferred over H0 by Δχ² ≈ 11.5 (roughly 3σ). Most of it comes from the total; shape alone gives Δχ² ≈ 4.5.
- In the plot the red points follow the blue dip at 3.5–5 GeV (≈ 0.95–0.97); elsewhere flat within errors.

### Caveats

- **Less statistical power.** Errors ≈ 1.5% per bin at the peak, 5–10% above 6 GeV, for an effect ≤ 3%. "Consistent" means no disagreement at this precision; differences of ~1% would not be seen. Beam-sim fluctuations are probably small compared with these errors.
- **The no-cut excess lived in the rejected events**: interactions outside the SAND FV or not νμ CC with a reconstructed muon (mostly magnet, yoke, rock). A horn-current change can't produce an excess only outside SAND, so the varied production probably differs in something affecting only those events:
  - generation volume or geometry;
  - size or position of the flux window;
  - spatial (off-axis) extent of the flux.
- Check: run with the FV cut inverted (`!inSANDFV`) and plot vertex X and Z, nominal vs varied (the X/Z spectra are already filled in the macro but never plotted). An excess at large |x| or in a specific Z region points to geometry or flux-window differences.

### Conclusion

For the observable actually used (selected νμ CC in SAND FV), the HornCurrent −1σ weights **reproduce the varied sample within statistics**, in total and in shape. The no-cut excess outside the FV is a separate production issue, worth understanding but not affecting this analysis.

## Why χ² and not Kolmogorov–Smirnov

For this question χ² fits better. KS is still useful as a cross-check (see the end).

1. **KS compares shape only.** It compares the **normalised** cumulative distributions, so it ignores the total. Here half the information is in the normalisation (+1.6% without cuts; 0.988 vs 0.990 with selection). χ² sees both, and the shape-only version separates them (without cuts, H1 goes 665 → 132 once the normalisation is removed). ROOT's `TH1::KolmogorovTest` option `"N"` adds a separate normalisation comparison, but it is less transparent.
2. **KS is meant for unbinned, unweighted data.** Here we have:
   - binned histograms: KS p-values on binned data are too optimistic (too close to 1), as the ROOT docs say;
   - weighted events (POT scaling, −1σ weights): the KS p-value is not well defined without corrections.
   χ² on histograms uses the per-bin errors directly, which already account for the weights.
3. **KS assumes two independent samples.** The −1σ universe is made of the **same events as the nominal**, reweighted. KS of varied vs −1σ would treat the nominal statistics as independent, which they aren't. The χ² on ratios handles this explicitly (see below).
4. **χ² extends naturally:**
   - extra errors in quadrature (e.g. the beam-sim error $s$), or a covariance matrix for systematics;
   - Δχ² between H0 and H1 (e.g. 63.9 − 52.4 = 11.5) says which hypothesis is preferred and by how much; KS only gives "compatible or not" for each one separately;
   - the CAFAna fit for beam monitoring uses χ² / Poisson likelihood, so the numbers are directly comparable.

**Limits of χ²:**
- Needs enough events per bin (≳ 10–20) for Gaussian errors. With the selection the high-E bins have a few hundred, so fine. With fewer, use a Poisson likelihood (Baker–Cousins χ²).
- Depends somewhat on the binning; unbinned KS doesn't.

**When KS is useful:** as a binning-independent cross-check of the shape, on unbinned, unweighted events of varied vs nominal. KS is especially sensitive to an overall shift of the distribution, which is the kind of effect a horn-current change produces. Without weights it can only test H0 (varied vs nominal), not H1 (vs −1σ).

## Is it OK that the model comes from weighted MC?

Yes, as long as the model's own statistical error is in the χ². In this test it is, though not explicitly.

**The model is a MC prediction, which is standard.** H1 doesn't come from the sample being tested. It comes from the **nominal** sample, a separate MC production reweighted with the −1σ weights. Every analysis works this way. Two conditions:
1. The model must be **independent** of the tested sample. Nominal and varied are separate productions, so this holds.
2. The model's **statistical error** must be included, because the nominal has a finite number of events.

**Where the model's error sits.** Per bin the test computes

$d = r_v - r_u = h_v/h_n - hs_0/h_n = (h_v - hs_0)/h_n$

i.e. varied − (−1σ prediction), up to the common 1/h_n. Its true variance is $\sigma^2(h_v) + \sigma^2(hs_0)$:
- $\sigma^2(h_v)$: statistics of the varied sample.
- $\sigma^2(hs_0) = \sum w_i^2$: statistics of the model, from the nominal events. Since the weights are close to 1 (within ±3%), this ≈ $\sigma^2(h_n)$.

The error used is that of $r_v = h_v/h_n$. `Divide` propagates **both** histograms' errors: $\sigma(r_v) \approx \sqrt{\sigma^2(h_v) + \sigma^2(h_n)}/h_n$. That is the right variance: the $\sigma^2(h_n)$ term **is** the model's statistical error.

**Why $r_u$ has zero error** (`SetBinError(b, 0)`): the −1σ universe and the nominal are made of the same events, so their fluctuations almost cancel in the ratio. Giving $r_u$ an error too would count the nominal statistics **twice** and make χ² too small.

The same holds for H0 (model = 1): $d = (h_v - h_n)/h_n$, variance $\sigma^2(h_v) + \sigma^2(h_n)$, again the error of $r_v$.

**Approximations:**
- Weights ≠ 1: $\sum w_i^2$ differs from $\sum 1$ by a few % at most, negligible on χ². Exact version: bin error² = $(\sigma^2(h_v) + \sum w_i^2)/h_n^2$.
- The weights themselves have an uncertainty: the flux tables come from a finite-statistics beam simulation. Not included, same as the beam-sim fluctuations; makes the p-values a worst case.
- Shape-only tests: here one thing **does** come from the tested sample, the scale factor (from the varied total). That's why those tests use ndf − 1.

## Is the varied sample compatible with both H0 and H1? (2026-11-26)

With the selection over 0–20 GeV, both χ²/ndf are close to 1 (H0 63.9/50, p = 0.09; H1 52.4/50, p = 0.38), so neither is rejected by its own goodness of fit. That does **not** mean the data support both equally.

- **Dilution:** only ~10 of the 50 bins (≈ 3–6 GeV) are sensitive to the horn current. The other ~40 contribute ≈ 1 each to both χ², so both totals stay close to ndf. The goodness of fit over 50 bins is a weak test for this question.
- **The right quantity is Δχ² = χ²(H0) − χ²(H1)**, the likelihood ratio between the two hypotheses: $L(H_1)/L(H_0) = e^{\Delta\chi^2/2}$. Over 0–20 GeV: Δχ² = 11.5, so ≈ 300× more likely under H1, ≈ 3.4σ.

## χ² in a restricted energy range (2026-11-26)

Added to the macro: `chi2_range(label, model, scale, normalised)`, the same four tests but only on the bins whose centre is in `[emin, emax]`.
- Bins: `bmin = FindBin(emin + 1e-6)`, `bmax = FindBin(emax − 1e-6)`. With 0.4 GeV bins, 2–8 GeV = bins 6–20 (15 bins).
- Shape only: the scale factor uses the totals **inside** the range (`Integral(bmin, bmax)`), otherwise a normalisation difference outside the range would remain as an offset.
- Prints Δχ² (H0 − H1) and $\sqrt{\Delta\chi^2}$ as an approximate number of σ, full and shape only.
- Compile bug met: without `return c;` at the end of the lambda its return type is `void`, so `const double c0 = chi2_range(...)` fails with "void value not ignored as it ought to be".

### Results (selection νμ CC + SAND FV)

0–10 GeV (bins 1–25):
```
H0: no effect (ratio = 1)                  chi2/ndf = 27.8399  / 25   p = 0.315278
H1: -1 sigma reweight (universe 1)         chi2/ndf = 17.5952  / 25   p = 0.859084
H0, shape only (area normalised)           chi2/ndf = 24.2921  / 24   p = 0.445001
H1, shape only (area normalised)           chi2/ndf = 17.6109  / 24   p = 0.821465
Delta chi2 (H0 - H1): full = 10.2447 (~3.20073 sigma),  shape only = 6.68118 (~2.5848 sigma)
```

2–8 GeV (bins 6–20):
```
H0: no effect (ratio = 1)                  chi2/ndf = 25.2816  / 15   p = 0.0462865
H1: -1 sigma reweight (universe 1)         chi2/ndf = 14.9028  / 15   p = 0.458444
H0, shape only (area normalised)           chi2/ndf = 22.4049  / 14   p = 0.0706696
H1, shape only (area normalised)           chi2/ndf = 14.5694  / 14   p = 0.408207
Delta chi2 (H0 - H1): full = 10.3789 (~3.22163 sigma),  shape only = 7.83544 (~2.79919 sigma)
```

| Range | H0 full | H1 full | Δχ² full | Δχ² shape only |
|---|---|---|---|---|
| 0–20 GeV (50 bins) | 63.9 / 50 (p 0.09) | 52.4 / 50 (p 0.38) | 11.5 (~3.4σ) | 4.5 (~2.1σ) |
| 0–10 GeV (25 bins) | 27.8 / 25 (p 0.32) | 17.6 / 25 (p 0.86) | 10.2 (~3.2σ) | 6.7 (~2.6σ) |
| 2–8 GeV (15 bins) | 25.3 / 15 (**p 0.046**) | 14.9 / 15 (p 0.46) | 10.4 (~3.2σ) | 7.8 (~2.8σ) |

### Interpretation

- **The full Δχ² is stable (≈ 10–11) in every range.** Cutting bins removes the same amount of χ² from H0 and H1: the removed bins are neutral and only add noise. All the discriminating information is inside 2–8 GeV.
- **The shape-only Δχ² grows as the range narrows** (4.5 → 6.7 → 7.8). The area normalisation is computed only where the effect is, so it stops absorbing the dip at 3.5–6 GeV.
- Of the ~10 units of full Δχ², about 8 come from the **shape** (the dip) and about 2 from the overall **normalisation** (−1%).
- **In 2–8 GeV, H0 is rejected at 5%** (p = 0.046, χ²/ndf 1.7), while **H1 fits perfectly** (χ²/ndf 0.99).
- H1 at 0–10 GeV has χ²/ndf ≈ 0.7: a bit low but normal for 25 bins (typical range ≈ 0.6–1.4).

### Conclusion

With the νμ CC + SAND FV selection:
1. The varied sample is **consistent with the −1σ reweight**, in total and in shape (χ²/ndf ≈ 1 in every range).
2. It is **not consistent with "no effect"** in the sensitive region (p ≈ 0.05), and the data prefer −1σ over H0 by **~3σ** in every range.
3. Most of the discriminating power is in the **shape** (dip at 3.5–6 GeV).

Reporting caveat: choosing the range after looking at the data is mild tuning. Here it is justified, because 2–8 GeV comes from where the flux tables put the effect, not from the varied data, and Δχ² is the same in all ranges. Report all three ranges anyway.

## Next: fit of the effect size μ

> [!tip] Superseded by [[#⚠️ Can the reweight replace the varied sample? Equivalence test (2026-12-03)]], which has the macro code and the current numbers.

Instead of testing only μ = 0 (H0) and μ = 1 (H1), leave the size of the shift free:

$\text{model}(\mu) = 1 + \mu\,(r_u - 1)$

The model is linear in μ, so the minimum has an exact solution ($x = r_u - 1$, $y = \text{scale}\cdot r_v - 1$, $e$ = error):

```
μ̂   = Σ(x·y/e²) / Σ(x²/e²)
σ_μ = 1 / √Σ(x²/e²)
```

Outputs:
- μ̂ ± σ_μ and χ²_min / (ndf − 1);
- significance of the effect: (μ̂ − 0)/σ_μ; compatibility with −1σ: (μ̂ − 1)/σ_μ;
- expected sensitivity 1/σ_μ (depends only on the errors, not on the varied data: how powerful the test is).
- Variants: full and shape only (scale recomputed at each μ, so a small scan), 0–20 and 2–8 GeV.
- Scan of χ²(μ) − χ²_min for μ ∈ [−1, 3], saved as `workspace/chi2_mu_scan.png`, with lines at Δχ² = 1, 4 and at μ = 0, 1.
- Rough expectation from the current numbers: μ̂ ≈ 0.8–1 ± ~0.3.
- Assumes a response linear in μ, the same assumption as the weights ($1 + \sigma\Delta$). Fine for μ ∈ [0, ~1.5].

## What the p-value means

**Definition:** $p = P(\chi^2 \ge \chi^2_\text{obs} \mid \text{hypothesis true})$. It is what `TMath::Prob(χ², ndf)` returns.

- If the hypothesis is true and the errors are Gaussian and correct, χ² follows the χ² distribution with ndf degrees of freedom (mean = ndf; for 15 ndf, typical values ≈ 7–25). p is the area of its right tail beyond the observed value.
- **H0 in 2–8 GeV, χ² = 25.3/15, p = 0.046:** if the horn current did nothing, repeating the experiment with independent statistics, only 4.6% of the time would the disagreement be this large or larger. Just below the conventional 5% threshold.
- **H1 in 2–8 GeV, χ² = 14.9/15, p = 0.46:** if the −1σ weights are right, 46% of the time the disagreement would be at least this large. Entirely ordinary.

**What it is NOT:**
- **Not the probability that the hypothesis is true.** p = 0.46 doesn't mean "H1 is true at 46%". p assumes the hypothesis is true and measures how unusual the data are under it.
- **A large p doesn't prove the hypothesis,** it only says the data don't contradict it. That's why over 0–20 GeV both H0 and H1 had acceptable p.
- **It doesn't compare two hypotheses.** Each p tests one hypothesis alone; to choose between H0 and H1 use Δχ².

**Δχ² and "σ":**
- $L(H_1)/L(H_0) = e^{\Delta\chi^2/2}$. With Δχ² = 10.4: e^5.2 ≈ 180, i.e. the data are ~180× more likely under H1.
- "√Δχ² σ" (≈ 3.2σ) is an **approximation**, exact when H0 and H1 are two values of one parameter (μ = 0 and μ = 1) and χ² is a parabola in it. That's why the μ fit is the cleanest way: (μ̂ − 0)/σ_μ is a well-defined number of σ.

| σ (Gaussian, two-sided) | p |
|---|---|
| 1 | 0.32 |
| 2 | 0.046 |
| 3 | 0.0027 |
| 5 | 5.7 × 10⁻⁷ |

So H0's p = 0.046 in 2–8 GeV ≈ 2σ.

**Caveats for this case:**
1. **The errors must be right.** Here only event statistics; beam-sim fluctuations not included. If they matter, the true χ² are smaller and the p-values larger: H0 would be less excluded.
2. **Several tests on the same data.** 3 ranges × 4 tests. Picking the smallest p a posteriori underestimates the chance of finding "something" by accident. Small effect here (range motivated a priori, Δχ² stable), but report all of them.
3. **Enough events per bin** for Gaussian errors: thousands per bin in 2–8 GeV, so fine.

## Next steps

- [x] Run the macro with the χ² tests and record the results above (2026-11-25).
- [x] Rerun with the νμ CC + SAND FV selection (2026-11-25): consistent with −1σ.
- [x] χ² in restricted ranges 0–10 and 2–8 GeV (2026-11-26): H1 preferred by ~3σ in every range; H0 rejected at 5% in 2–8 GeV.
- [ ] Implement the μ fit (μ̂ ± σ_μ, χ²(μ) scan plot).
- [ ] Inverted FV (`!inSANDFV`): plot vertex X and Z, nominal vs varied, to locate the no-cut excess.
- [ ] Compare the integrated flux per POT at SAND, nominal vs varied (explains the +1.6%?).
- [ ] Add the extra-error $s$ scan to the macro for the shape-only H1 test.
- [ ] Compare nominal and varied flux histograms with errors; ideally nominal A vs nominal B.
- [ ] Find out which horn current (kA) was used for `horn_current_neg`, vs the table's 1σ.
- [ ] If possible, get a +1σ varied sample for the linearity test.

## All statistics (2026-11-30)

The −1σ HornCurrent reweight describes the full-statistics varied sample. In energy there is a real shape effect at ~4.4σ; on the vertices only a ~1.1% normalisation effect. How the errors, the band and the χ² are built: [[Error handling in CAFAna]].

### Setup

- Samples: `sandreco_v1.2.1`, nominal `CAF_fluxsyst.flat`, varied `horn_current_neg/CAF.flat`. Selection νμ CC + SAND FV.
- POT: nominal 7.275e18, varied 7.1279e18 (varied/nominal = 0.97978).
- Events: 295924 nominal, 286844 varied (raw ratio 0.969316; after POT scaling 0.98932).
- Variables: reco Enu (χ² on 2–8 GeV), reco vertex Z (2000–2900 cm), reco vertex X (−500–500 cm).

### Results

| Variable | χ² H0 | χ² H1 | Δχ² full | Δχ² shape only |
|---|---|---|---|---|
| Reco Enu, 2–8 GeV | 52.4 / 15 | 9.39 / 15 | 43.0 (~6.6σ) | 19.7 (~4.4σ) |
| Vertex Z | 55.9 / 47 | 38.6 / 47 | 17.3 (~4.2σ) | 0.21 |
| Vertex X | 53.4 / 34 | 36.6 / 34 | 16.8 (~4.1σ) | −0.20 |

- The −1σ reweight describes the varied sample: H1 p-values 0.35–0.86, χ²/ndf ≈ 1, so the errors are neither under- nor overestimated.
- Energy: H0 is rejected even shape only (29.0/14, p = 0.010); H1 is fine (9.34/14).
- Vertices: no shape effect, as expected (the horn current should not move the vertex distribution inside SAND).
- Stable with respect to the earlier run with fewer nominal files (7.1248e18 POT): Δχ² full 45.6 → 43.0, shape only 21.3 → 19.7.

**Normalisation check.** Total ratio error $\sqrt{1/286844 + 1/295924} \approx 0.26\%$. The 1.07% deficit after POT scaling is ≈ 4σ, i.e. χ² ≈ 17. This matches the vertex Δχ² (17.3 Z, 16.8 X): on the vertices the Δχ² is all normalisation.

**Per-bin sensitivity.** The ratio error per bin is ~1% on the energy peak, ~1.8% (Z) and ~1.5% (X) on the vertices, against a ~1% effect. On the vertices the effect is below 1σ per bin and shows only when bins are combined.

### Reco energy: ratio with the H1 band

Expected statistical band under H1 = how much varied/nominal should scatter around universe 1 / nominal from MC statistics alone, if the varied sample were exactly the nominal reweighted at −1σ.

Reading the band:
- Red points scattered in and out, no trend: compatible with H1.
- A run of consecutive points all above or all below: the reweight does not describe the varied sample there.
- Band narrower than $\lvert r_u - 1\rvert$: the horn-current effect is resolved bin by bin. Wider (vertices): it shows only when bins are combined.

What the energy plot shows (values read by eye):
- **Overall**: red points scatter around the band as expected from statistics, no systematic trend over most of the spectrum.
- **3.5–5.5 GeV**: the −1σ universe dips to ≈ 0.97, on the falling edge of the focusing peak, and ≈ 1 elsewhere. The red points follow the dip, and the band is narrow there (~±1%). This drives the shape Δχ² ≈ 20.
- **4.5–5.5 GeV, to check**: red points look slightly lower than blue (≈ 0.935–0.95 vs ≈ 0.97). Two or three consecutive bins sit at or just below the lower edge of the band. Could be a fluctuation (the overall χ² is good), but they are consecutive and on the same side: does the reweight slightly underestimate the depth of the dip?
- **Above 8 GeV**: no effect (blue ≈ 1); the band widens to ±3–4% as statistics drop. Two outliers, ≈ 0.89 at 13 GeV and ≈ 0.87 at 19 GeV (~2.5–3σ): plausible over ~30 bins, and outside the χ² range.
- **First bin (0–0.4 GeV)**: red ≈ 0.82, but the band is ~±10% and statistics are low. Not significant.

To test the 4.5–5.5 GeV region, a χ² on 4–6 GeV and a pull pad were added to the macro. Outcome in [[#Pulls on reco energy (rerun, 2026-11-30)]]: the suspicion is not confirmed.

### Pulls vs H1

**Definition.** The pull is the distance between what is observed and what a hypothesis predicts, in units of the expected error:

$$
\text{pull} = \frac{r_v - r_u}{\sigma_{\text{band}}}
$$

- $r_v$: observed varied/nominal.
- $r_u$: H1 prediction, universe 1 / nominal.
- $\sigma_\text{band}$: expected statistical scatter under H1.

A pull of −2 means the observed ratio is 2σ below the H1 prediction. Pulls put all bins on the same scale, which matters because the band width changes: ~±1% on the peak, ~±4% at 15 GeV. A 1% deviation is 1σ on the peak and 0.25σ in the tail.

**If H1 is true** (and the errors are right), pulls follow a Gaussian with mean 0 and width 1:
- ~68% within ±1;
- ~95% within ±2;
- almost nothing beyond ±3 (about one point every ten plots with 30 bins);
- signs alternate at random, no runs.

**What can go wrong:**

| Pattern in the pulls | Meaning |
|---|---|
| Run of consecutive points on the same side | H1 gets the shape wrong there (the case to check at 4.5–5.5 GeV) |
| All shifted from 0 the same way | Normalisation problem |
| Spread much wider than ±1 | Errors underestimated, or H1 wrong everywhere |
| Spread much narrower than ±1 | Errors overestimated, or samples not independent |

**Link with χ².** $\chi^2 = \sum \text{pull}^2$ (the χ² uses the error of $r_v$ instead of $\sigma_\text{band}$, almost identical). So χ²(H1) = 9.4/15 summarises in one number what the pulls show bin by bin. The pulls also show *where* the deviations are and whether neighbouring bins agree, which the χ² loses: squaring and summing ignores the sign and the bin order.

**Criterion for the dip.** If the 4.5–5.5 GeV pulls show three or more consecutive points around −1.5 or −2, and χ²(H1) on 4–6 GeV has a low p-value, the reweight really underestimates the depth of the dip.

### Pulls on reco energy (rerun, 2026-11-30)

The pulls are compatible with H1 over the whole spectrum, and the reweight follows the dip. Values read by eye from the plot.

**4.5–5.5 GeV (the dip).** Pulls ≈ −2.0 at 4.6 GeV, then ≈ −0.9, −0.2, +0.3. One borderline bin, not a run. Between 3.4 and 4.2 GeV, where universe 1 dips to ≈ 0.97, all pulls are within ±1. No sign that the reweight underestimates the depth of the dip. The earlier impression of several bins below the band came from reading the ratio by eye. χ²(H1) on 4–6 GeV: numbers still to be recorded.

**Pull distribution (~50 bins, 0–20 GeV).**

| | Observed | Expected under H1 |
|---|---|---|
| Within ±1 | ~34 (68%) | 68% |
| Beyond ±2 | ~3 (6%): 4.6 GeV (−2.0), 13 GeV (−3.2), 19 GeV (−2.6) | 5% |

- No visible offset from 0; signs alternate well on the peak.
- The −3.2 at 13 GeV alone has p ≈ 0.1%, but the chance that at least one of 50 bins reaches 3.2σ is ~7%: plausible.

**13–14.5 GeV, to keep an eye on.** Four consecutive negative pulls (≈ −3.2, −0.9, −1.7, −1.5), ratio ≈ 0.94–0.96. It is the only same-sign run in the plot. Not treated as a signal:
- noticed after looking at the data, and a run of four in 50 bins often happens by chance;
- universe 1 ≈ 1 there, so it is unrelated to the horn current;
- outside the χ² range, low statistics.

The right check is whether it persists in an independent sample, not a χ² on 12–15 GeV chosen after the fact.

**χ² on 4–6 GeV (falling edge), from the 2026-12-01 output.**

| Test | χ² / ndf | p |
|---|---|---|
| H0 | 31.1 / 5 | 9e-6 |
| H1 | 5.57 / 5 | 0.35 |
| H0 shape only | 5.05 / 4 | 0.28 |
| H1 shape only | 4.28 / 4 | 0.37 |
| Δχ² full / shape only | 25.5 (~5.0σ) / 0.78 (~0.9σ) | |

H1 is fine on the falling edge (p = 0.35): the reweight does not underestimate the depth of the dip. On 4–6 GeV alone there is no shape power; the shape information comes from the wider 2–8 GeV range.

### Plots (rerun 2026-12-01)

Same samples and selection (νμ CC + SAND FV). The reco vertex spectra had been switched to `kNuMuCC` (no FV) for a while; FV restored for this run. The same macro now also makes the muon p, E and θ plots: [[Other possible less sensitive observables]].

![[2026-12-01_energy_reco.png]]
*Run of 2026-12-01 09:15. Reco Enu, 50 bins over 0–20 GeV; χ² on 2–8 GeV and 4–6 GeV. Same numbers as in [[#Results]] (Δχ² full 43.0, shape only 19.7).*

**Vertices with FV: normalisation.**

| | Events (nominal POT) | Ratio to nominal |
|---|---|---|
| Nominal | 318 578 | 1 |
| Varied | 315 388 | 0.9900 |
| Universe 1 (−1σ) | 315 606 | 0.9907 |

Varied / universe 1 = 0.9993: the −1σ reweight reproduces the ~1% deficit. Universe 1 / nominal is flat at ≈ 0.991 along both Z and X: no position dependence, as expected.

![[2026-12-01_z_vertices_FV.png]]
*Run of 2026-12-01 09:15. Reco vertex Z, 100 bins over 2000–2900 cm, νμ CC + SAND FV. The peak at 2160–2190 cm is the front ECAL (200 < r < 230 cm); the dense region at 2200–2300 cm is probably GRAIN; then the tracker up to ≈ 2580 cm.*

**Z, to keep an eye on.** The first 7–8 bins (≈ 2165–2220 cm, front ECAL and start of GRAIN) all have negative pulls (−0.4 to −1.7), while in the tracker the pulls lean positive. Without the FV cut there was a similar run of negative pulls in the upstream dense region (≈ 2060–2110 cm, pulls down to −2.1). Each time alone it is not significant, but it is the second time. Test, decided now: χ² of H1 separately for the upstream dense region and the tracker.

![[2026-12-01_x_vertices_FV.png]]
*Run of 2026-12-01 09:15. Reco vertex X, 100 bins over −250–250 cm, νμ CC + SAND FV (|x| < 169 cm). Pulls without structure; a few around −1.5 to −2 near the edges.*

**Caveat on the event counts.** The 295 924 nominal events quoted in [[#Setup]] are the reco Enu histogram integral over 0–20 GeV, without under/overflow. The FV selection has 318 578 interactions in total: ≈ 22 650 (7.1%) have `Enu.calo` > 20 GeV or ≤ 0. Same for both samples, so H0 vs H1 is unaffected, but it looks large for the LBNF flux: worth checking.

### Next

- [x] Record χ²(H1) on 4–6 GeV from the rerun output (5.57 / 5, p = 0.35).
- [ ] Check whether the 13–14.5 GeV deficit persists with an independent sample.
- [ ] Rebin vertex Z / X to ~20 bins (< 1% error per bin).
- [ ] Vertex Z: χ² of H1 separately for the upstream dense region (front ECAL + GRAIN) and the tracker.
- [ ] Print the fraction of selected events with `Enu.calo` > 20 GeV and ≤ 0.

## ⚠️ Can the reweight replace the varied sample? Equivalence test (2026-12-03)

> [!important] Key point
> The band, the pulls and χ²(H1) = 9.4/15 only show that the varied sample **does not reject** the −1σ reweight. They do **not** show that the two are equivalent. To replace the varied sample with the reweight you need an **equivalence test**: fix a tolerance δ, measure the effect size μ̂ ± σ_μ, and check that the 90% interval lies inside [1 − δ, 1 + δ].
>
> **Current estimate (not yet measured):** σ_μ ≈ 0.15 (total) / ≈ 0.23 (shape only). If μ̂ ≈ 1, the reweight reproduces the varied sample **within ~25% of the effect** (total) / ~37% (shape only) at 90% CL. That is ~0.9% absolute on the ratio in the dip, since the effect is ~3.5%. It is **not** "within 25% of the events". Today you **cannot** claim "within 10%".

### The three tests and their null hypotheses

| Test | Question | Null hypothesis | Result today |
|---|---|---|---|
| A: Δχ² = χ²(H0) − χ²(H1) | Is there an effect, and does it look like −1σ? | μ = 0 | Δχ² = 43, ~6.6σ (4.4σ shape only): an effect is there |
| B: goodness of fit of H1 | Does the −1σ reweight describe the varied sample? | H1 exact (μ = 1, nothing else) | 9.4/15, p = 0.46: not rejected |
| C: equivalence (μ fit) | Is the reweight right within δ? | \|μ − 1\| ≥ δ | **to do** |

**What the numbers refer to.** "Data" = the varied MC (`horn_current_neg`, 7.13e18 POT, 286 844 events); reference = nominal MC (7.28e18 POT, 295 924 events). Selection νμ CC + SAND FV, reco Enu, 2–8 GeV (15 bins of 0.4 GeV). MC statistical errors only ($\sigma(r_v)$ from both samples, ~1% per bin on the peak). "Low statistics" means few generated MC events.

**Why A is not enough.** A compares only the two points μ = 0 and μ = 1. Expected $\Delta\chi^2 \approx (2\mu - 1)\sum x^2/e^2 \approx (2\mu - 1)\cdot 43$: a reweight off by 30% (μ = 0.7) would still give Δχ² ≈ 17, i.e. "H1 preferred at ~4σ".

**Why B is not enough.** B looks for deviations in all 15 bins and dilutes its power: a true μ adds on average only $(1 - \mu)^2\cdot 43$ to χ²(H1), while χ² with 15 ndf fluctuates by ±√30 ≈ ±5.5. Probability of rejecting H1 at 5% (Σx²/e² = 43):

| True μ | Power of B (GOF, 15 ndf) | Power of the test μ = 1 (fit, 1 ndf) |
|---|---|---|
| 0.9 | 6% | 10% |
| 0.8 | 10% | 26% |
| 0.7 | 17% | 50% |
| 0.6 | 31% | 75% |
| 0.5 | 49% | 91% |
| 0.3 | 85% | ~100% |

B remains useful because it sees *any* deviation (e.g. a shifted dip), while the μ fit only sees the amplitude. They are complementary.

### The μ fit

Model $\text{model}(\mu) = 1 + \mu\,(r_u - 1)$, per bin $x = r_u - 1$, $y = \text{scale}\cdot r_v - 1$, $e = \text{scale}\cdot\sigma(r_v)$:

```
χ²(μ) = Σ (y − μx)²/e² = χ²_min + (μ − μ̂)²/σ_μ²
μ̂   = Σ(x·y/e²) / Σ(x²/e²)
σ_μ = 1 / √Σ(x²/e²)          ← depends only on the errors: it is the resolution of the test
```

- Correction to an earlier shortcut: $\chi^2(0) - \chi^2(1) = (2\hat\mu - 1)/\sigma_\mu^2$, which equals 1/σ_μ² only if μ̂ ≈ 1. Hence σ_μ ≈ 1/√43 ≈ 0.15 is only an estimate: the fit gives the real number.
- Shape only: free normalisation $a$, model $a\,(1 + \mu x)$; for each μ the best $a$ is analytic, μ is scanned. ndf = n − 2.

### Equivalence (TOST) and where 1.645 comes from

Two one-sided tests at 5% each: reject μ ≤ 1 − δ if $\hat\mu - 1.645\,\sigma_\mu > 1 - \delta$; reject μ ≥ 1 + δ if $\hat\mu + 1.645\,\sigma_\mu < 1 + \delta$. Both rejected ⇔ the **90%** interval $\hat\mu \pm 1.645\,\sigma_\mu$ lies inside [1 − δ, 1 + δ].
- 1.645 = Gaussian quantile with 5% in **one** tail (1.96 is 2.5% per tail, two-sided 95%).
- The total error stays ≤ 5% (not 10%) because the two nulls are mutually exclusive: the true μ can't be both ≤ 1 − δ and ≥ 1 + δ.
- Smallest tolerance you can claim: **δ = |μ̂ − 1| + 1.645·σ_μ**. With σ_μ = 0.15: μ̂ = 1 → 25%; μ̂ = 0.9 or 1.1 → 35%.
- Assumes μ̂ Gaussian: fine here (model linear in μ, thousands of events per bin).
- δ must be chosen **before** looking, from what the beam monitoring needs: an error of x% on μ is an x% bias on the inferred horn-current shift.
- For δ = 10% at 90% you need σ_μ ≤ 0.06, i.e. ~6× the current MC statistics at event level, or a more powerful comparison (flux level with dk2nu, see [[Flux systematics weights]]).

### Code in `my_analysis_syst.C`

Implemented (2026-12-03) as the function `MuFit(title, tag, c, xmin, xmax, unit)` in `lblpwgtools/bm_analysis/my_analysis_syst.C`, right after `Chi2Tests`, between `####` banners. It is called after the reco χ² tests for reco Enu 2–8, 4–6, 0–20 GeV and true Enu 2–8 GeV.
- Same bin selection as `Chi2Range` (bin centre in range, nominal > 0).
- Prints a `=== MU FIT / EQUIVALENCE ===` block: μ̂ ± σ_μ, χ²_min/ndf, (μ̂−0)/σ, (μ̂−1)/σ, 90% interval, δ(90%), for total+shape and shape only (free normalisation, ndf − 2).
- Saves `workspace/systematics/error_band/chi2_mu_scan_<tag>.png`.
- Checked on toys before running: compiles with `-Wall -Wextra`, injecting μ = 1 and μ = 0.7 with the same noise shifts μ̂ by exactly 0.30.

### With more statistics, does the GOF of H1 get better?

No, it gets **stricter**.
- If the reweight were exact, χ²(H1) stays ≈ ndf ± √(2·ndf) at any statistics (the current 9.4/15 would drift to ~15/15). Nothing "improves".
- If it is slightly wrong (realistic: 1 m slices, y ignored ≈ 0.5% on the dip, finite-statistics tables, beam-sim fluctuations of the varied flux, −1σ mirrored from +1σ), a true difference d adds Σd²/e² ∝ N. Sooner or later the GOF rejects H1, even for differences irrelevant to beam monitoring. The y effect alone is ~1 in χ² today, ~10 with 10× statistics.
- So the right question is "do they differ by less than δ?", not "are they identical?". The equivalence test does improve with statistics (σ_μ ∝ 1/√N). Once statistics are no longer dominant, the χ² must also include the systematic errors (tables, beam sim).

### How to report it (after the fit)

> For νμ CC in the SAND FV, reco Enu 2–8 GeV, the amplitude of the HornCurrent effect in the varied sample is μ̂ = … ± … times the −1σ reweight prediction. The reweight reproduces the effect within δ = …% at 90% CL (MC statistical errors only). The GOF of H1 (χ² = 9.4/15) shows no shape deviation, but at this statistics it is sensitive only to deviations ≳ 50% of the effect.

Still open (see [[Flux systematics weights]] and the sections above): the no-cut excess outside the FV, the 7% of events with `Enu.calo` > 20 GeV or ≤ 0, and the upstream Z pulls. Until they are explained, the result holds for the selection used, not for the productions as a whole.

### Next

- [x] Add `MuFit` to `my_analysis_syst.C`, run it, record μ̂, σ_μ, δ(90%) (2026-12-04, see [[#μ fit results (2026-12-04)]]).
- [ ] Decide the tolerance δ from the beam-monitoring requirement.
- [x] χ²(μ) scan plot (`workspace/systematics/error_band/chi2_mu_scan_<tag>.png`).
- [ ] Flux-level comparison with dk2nu: see [[#Flux-level comparison: plan (2026-12-04)]].

## μ fit results (2026-12-04)

> [!important] Summary
> The −1σ HornCurrent reweight reproduces the varied sample: **μ̂ = 1.10 ± 0.17** (reco Enu 2–8 GeV), effect seen at 6.6σ, compatible with the reweight at 0.6σ. But with the current MC statistics the equivalence is shown only **within ~37% of the effect** (total) / **~58%** (shape only) at 90% CL, i.e. ~1–2% absolute on varied/nominal in the dip. Big mistakes are excluded; agreement at the 10% level is **not** shown.

Same samples and selection as [[#All statistics (2026-11-30)]]: all χ² values are identical to that run (reco Enu 2–8 GeV: H0 52.4/15, H1 9.39/15), so the input is the same.

Run note: on 2026-12-03 the first attempt hung and then crashed with a segfault in `SpectrumLoader::Go()`. Cause: dCache, not the macro. `Pool unavailable [1010]` on `horn_current_neg/.../0000003.CAF.flat.root`. Locality check at the time: nominal 50/97 files UNAVAILABLE, varied 69/95, with files of other users affected too. Rerun once the pools were back. Locality check:
```bash
for f in *.root; do cat ".(get)($f)(locality)"; echo; done | sort | uniq -c
```

### Results

| Variable, range | μ̂ ± σ_μ (total+shape) | χ²_min/ndf | (μ̂−0)/σ | (μ̂−1)/σ | δ(90%) total | μ̂ ± σ_μ shape only | δ(90%) shape only |
|---|---|---|---|---|---|---|---|
| **reco Enu, 2–8 GeV** | **1.098 ± 0.167** | 9.04/14 (p 0.83) | 6.6 | 0.59 | **37%** | 1.164 ± 0.255 | **58%** |
| reco Enu, 4–6 GeV | 1.267 ± 0.245 | 4.39/4 (p 0.36) | 5.2 | 1.09 | 67% | 0.925 ± 1.018 | 175% |
| reco Enu, 0–20 GeV | 1.105 ± 0.166 | 63.5/49 (p 0.08) | 6.7 | 0.63 | 38% | 1.077 ± 0.216 | 43% |
| true Enu, 2–8 GeV | 1.059 ± 0.166 | 13.5/14 (p 0.49) | 6.4 | 0.36 | 33% | 1.033 ± 0.252 | 45% |

![[2026-12-04_chi2_mu_scan_enu_2_8.png]]
*χ²(μ) − χ²_min, reco Enu 2–8 GeV. Blue: total+shape, μ = 1.10 ± 0.17. Red dashed: shape only, μ = 1.16 ± 0.26. Clean parabola, minimum near 1, μ = 0 far outside.*

### Interpretation

- **The effect is there and has the right size:** μ̂ = 1.10 ± 0.17, compatible with 1; χ²_min is good.
- **The estimate σ_μ ≈ 0.15 was right in order of magnitude** (measured 0.167). With the measured μ̂, (2μ̂ − 1)/σ_μ² = 1.196/0.0279 ≈ 43 reproduces the observed Δχ²(H0 − H1).
- **The tolerance is worse than the "25%" estimate** because μ̂ is not exactly 1: δ = 0.10 + 1.645 × 0.167 ≈ 0.37.
- **0–20 GeV** gives the same μ as 2–8: all the information is in 2–8 GeV. χ²_min/ndf 63.5/49 (p = 0.08) is a bit high because of the known bins outside the dip (first bin, 13 GeV, 19 GeV).
- **4–6 GeV shape only is useless (± 1.0):** on 5 bins of the falling edge the effect is almost a normalisation, which the free normalisation absorbs. Expected.
- **True Enu has the same σ_μ as reco:** reco smearing does not limit the test, the MC statistics do. Going to true variables does not help.

Two remarks:
1. **μ̂ > 1 in every range** (1.06–1.27): the varied effect looks slightly larger than the reweight. Not significant (0.4–1.1σ), and the ranges overlap, so it is one hint, not four. Same direction as the earlier impression of a slightly deeper varied dip at 4.5–5.5 GeV. The rough toy on the y treatment (see [[Flux systematics weights]]) suggested that using the radial distance r instead of |x| would make the reweight dip **shallower** (~15–20% at 4–4.5 GeV), which would push μ̂ further up, not closer to 1. Rough toy: just a hint.
2. **Much of the power comes from the normalisation** (σ_μ 0.17 total vs 0.26 shape only). The ~1% deficit is compared only through the POT accounting. If that is not trusted at the per-mille level, the defensible number is the shape-only one: δ ≈ 60%.

## Can the weights replace simulating the variations? (2026-12-04)

The goal: apply the flux weights to any observable instead of simulating each variation through the whole chain.

**What is shown.** The test excludes big errors: wrong tables (like the old FD/RHC bug), a flipped sign, a factor 2. The weights are right within ~40% of the effect, ~1–2% absolute on varied/nominal in the dip.

**What is not shown.** That they are right at a finer level, e.g. 10%. The statistics cannot confirm or exclude that.

**So it depends on the precision needed** (the tolerance δ, to decide from the use case):
- If ~40% uncertainty on the size of the effect is acceptable (e.g. sensitivity studies: is a horn-current shift visible or not?), the weights can be used now, with that uncertainty carried as a model systematic.
- If the reweight must be right at ≲ 10% (e.g. to measure the size of a shift), not yet. Reaching δ ≈ 10% at event level needs σ_μ ≈ 0.06, i.e. ~(0.167/0.06)² ≈ 8× the current MC statistics of both samples.

**The "by construction" argument and its limit.** Nominal and varied differ only in the flux: GENIE, edep-sim and reco are identical. So the reweight is exact for any observable **if** the weights reproduce the ratio of the fluxes. That condition is exactly what is verified only at the ~40% level. The argument does not replace the check; it says where to do it: at flux level.

Limits in any case:
1. Only HornCurrent −1σ is validated. Other flux parameters and other σ values are not; the −1σ is the mirror of the +1σ and linearity is untested.
2. The weights describe the flux coarsely: 1 m slices in x, y ignored, no dependence on the neutrino direction. Small for Enu and muon kinematics in SAND; take care with observables that depend strongly on position.
3. The weights only change the flux: detector, geometry or cross-section variations cannot be done with them.

## Flux-level comparison: plan (2026-12-04)

**Why not full simulations.** The chain is beam sim (G4LBNF) → flux files (dk2nu) → GENIE → edep-sim → reco → CAF. Nominal and varied differ only in the first step, and the weights correct exactly its output. To check the weights it is enough to compare them with the flux files, without GENIE, edep-sim and reco. Advantages:
- every decay in the flux files contributes with its weight, not only the ~4% of interactions that are selected; the actual gain depends on how many dk2nu files there are, to be estimated on them;
- no GENIE/reco noise diluting the dip;
- it shows **where** a disagreement is: in energy, flavour or position.

For future flux parameters, only the beam simulation would need to be rerun with the parameter changed.

**Steps:**
1. Get the dk2nu flux files used as GENIE input for nominal and `horn_current_neg`, with their POT (dk2nu metadata). They were probably on the CNAF side (`ND_Production_main/workspace/dk2nu_fluxes`, `GNuMIFlux.xml`): to locate.
2. Flux in the SAND volume: take a grid of points in the FV (geometry coordinates). For each decay and point, compute the neutrino energy and weight towards that point (standard dk2nu location weights, as GENIE does). Fill E histograms per flavour (νμ, ν̄μ, νe), normalised to POT.
3. Observed ratio R(E) = varied/nominal, errors from Σw² of both samples.
4. Weight prediction on the same points: mean of 1 − Δ(E, slice), exactly as `caffluxweighter` does (slice from |x|, ND FHC table). Also the version with the radial distance r, to see directly whether y matters.
5. Compare with the same tools: χ² and μ fit on R(E); then in position bins (near/far from the axis), to test the slice granularity; then per flavour.

| Outcome | Meaning |
|---|---|
| R(E) matches the tables within the flux precision | weights validated at that level, for any observable |
| right shape, different amplitude (μ ≠ 1) | the tables' "1σ" does not match the kA shift of the varied sample |
| difference depends on position | granularity: 1 m slices, y ignored |
| same difference everywhere, different shape | different beam configuration, or non-linear response |

**Needed to start:**
- where the nominal and `horn_current_neg` flux files are, and their format (dk2nu or gsimple);
- the kA shift used for the varied sample and the value of 1σ HornCurrent in the PRISM 2023 tables. If they differ, μ ≠ 1 is expected and does not mean the weights are wrong.

### Next

- [ ] Decide the tolerance δ from the beam-monitoring use (sensitivity study or measurement of the shift).
- [ ] Find the flux files of nominal and `horn_current_neg`, and the kA shift of the varied sample.
- [ ] Write the flux-level comparison script.

## Flux-level follow-up with ±1σ and all nominal files (2026-12-14)

The flux-level plan above was carried out on 2026-12-04 ([[HornCurrent table vs dk2nu fluxes and SAND table]]). It was repeated on 2026-12-12/14 with a nominal of 1007 distinct dk2nu files (272 before) and with the +1σ sample. Details: section 12 of that note. Error derivations: [[About statistical error propagation]].

What it means for the event-level test here:
- **The reweight with the original table, at flux level:** varied/nominal follows 1 ± h to within ~1% of the flux. The amplitude is too large, μ ≈ 0.86–0.91 (−1σ) and 0.80–0.85 (+1σ). The rising edge of the dip comes ~0.15–0.2 GeV too early.
- **These differences are invisible at event level.** They are ≲ 1% of the flux, while the per-bin event errors are ~1% at the peak, and reco smearing averages out the table's bin-to-bin noise (±0.3% below 2.5 GeV). This is why χ²(H1) ≈ ndf here, while the flux-level χ² is in the thousands.
- **Linearity (hypothesis 4 above) holds at flux level.** With ±1σ, (+1σ − nom) and (nom − −1σ) differ by ≲ 0.2% per bin. The residuals of the ±1σ reweight tests are mirror images, which is the signature of a wrong table slope, not of non-linearity or nominal noise. The "−1σ = mirrored +1σ" construction is therefore fine.
- **The +1.6% no-cut excess** (section "Results without cuts") is **not in the on-axis flux**: there the varied/nominal flux ratio is 0.994 per POT, as the table predicts (0.992). This agrees with the earlier conclusion that the excess comes from events outside the FV and from the production, not from the flux at the beam axis.

## Related
- [[About statistical error propagation]]
- [[HornCurrent table vs dk2nu fluxes and SAND table]]
- [[Other possible less sensitive observables]]
- [[Error handling in CAFAna]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
