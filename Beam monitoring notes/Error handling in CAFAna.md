---
tags: [beam-monitoring, sand, cafana, statistics, errors]
date: 2026-11-30
---

# Error handling in CAFAna

`Spectrum::ToTH1(pot)` already sets the correct statistical errors when it scales to a different POT: `err = s·√N_raw`, with `s = pot / spectrum.POT()`. No manual fix is needed, and χ² tests do not depend on the reference POT. Verified with a control test on 2026-11-30 (below).

Context: the varied vs reweighted-nominal comparison in [[HornCurrent reweight vs varied sample]]. Weights: [[Flux systematics weights]].

## Scaling is a weight

Each event enters a bin with weight `w`. The bin content is `C = Σw`, and its variance is `Σw²` (each event is Poisson with variance ≈ 1, and carries `w`).

```latex
\sigma(C) = \sqrt{\sum_i w_i^2}
```

- Unweighted events (`w = 1`): `Σw² = Σw = N`, so `√(content) = √N` is correct.
- POT scaling is a uniform weight `w = s`: `σ = √(N·s²) = s·√N`. The relative error stays `1/√N_raw`.
- Wrong version: `√(scaled content) = √(s·N)`. Relative error `1/√(s·N)`: off by a factor `√s`.
- Example with non-uniform weights: 100 events with `w = 0.5`. Content = 50. `√50 ≈ 7.1` is wrong; `√Σw² = 5` is right (10% = 1/√100).

The difference matters only when `s` is far from 1. With `s ≈ 14` (e.g. scaling a 7e18 POT sample to 1e20), `√(scaled content)` would underestimate errors by `√14 ≈ 3.7`.

CAFAna applies no event weights by default, so raw spectra hold the true counts `N`. The only per-event weights in `my_analysis_syst.C` are the flux-syst universe weights, `w[0] + σ·(w[1] − w[0])` from `FluxDialSyst::Shift`.

## Control test (2026-11-30)

Reco Enu histograms rebuilt at 10 × POT nominal (7.275e19), once with errors set by hand to `s·√N_raw` and once with the errors returned by `ToTH1`.

- All χ² values were identical to the standard test (e.g. H0 = 52.4012 / 15, H1 = 9.38626 / 15) in both versions.
- Per-bin errors on the nominal (`s = 10`):

| Bin | N_raw | Error from ToTH1 | √(content ×10) | s·√N_raw |
|---|---|---|---|---|
| 6 | 31474 | 1774.09 | 561.017 | 1774.09 |
| 10 | 20152 | 1419.58 | 448.91 | 1419.58 |
| 15 | 3155 | 561.694 | 177.623 | 561.694 |
| 20 | 2168 | 465.618 | 147.241 | 465.618 |

Conclusions:
- `ToTH1` keeps `Σw²` and scales it with the contents: errors are `s·√N`, not `√(s·N)`.
- No hidden event weights: `s·√Σw²` equals `s·√(raw content)`.
- The manual `SetStatErrorsFromRaw` helper was redundant and was removed from the macro, together with the test.

## How errors are treated in `my_analysis_syst.C`

1. **Nominal and varied histograms**: errors from `ToTH1(pot_n)`, i.e. `s·√N_raw` (above).
2. **Varied / nominal ratio** (`c.r_v`): `TH1::Divide`, independent samples:
   `σ_r² = r²·(σ_v²/v² + σ_n²/n²)`. Correct: nominal and varied are separate MC productions. Drawn as the red points (`E1 X0`).
3. **Universe / nominal ratio** (`c.r_us`): errors set to 0 on purpose. The universe uses the same events as the nominal, reweighted, so the statistical fluctuations are almost fully correlated and cancel in the ratio. Details in [[#Why universe / nominal has zero error]].
4. **χ²** (`Chi2Range`): `χ² = Σ (r_v − model)² / σ_r²`, with only the error of `r_v`.
   - H0: model = 1 (horn current has no effect).
   - H1: model = universe 1 / nominal (the varied sample is the nominal reweighted at −1σ).
   - For H1 this is fine: `r_v − r_u = (v − u)/n`, and `u` fluctuates almost like `n`, so the error is ≈ `σ_r`.
   - Bins with empty nominal are skipped, so ndf = 47 (Z) or 34 (X), not 100.
5. **Shape only**: the area factor multiplies both content and error; one degree of freedom is removed. The uncertainty on the area factor is neglected (small with ~290k events).
6. **Δχ² → σ**: `σ ≈ √Δχ²`, a rough estimate valid for two simple hypotheses.

**Not included**: the statistics of the beam simulation. Possibly the largest missing term: see [[#Beam-simulation statistics (open)]].

## Why universe / nominal has zero error

The universe is not a new sample: it is the nominal's events, reweighted. Its statistical fluctuations move together with the nominal's (they are correlated), so they cancel in the ratio.

**What "correlated" means.** In one bin:
- Nominal: N events, weight 1 each → `n = N`.
- Universe 1: the **same** N events, weight `wᵢ = w[0] − (w[1] − w[0])` each → `u = Σwᵢ ≈ w̄·N`.

If the MC happens to put 20300 events in bin 10 instead of 20152, the nominal goes to 20300 and the universe goes to ≈ `w̄·20300`. The ratio stays ≈ `w̄`. When the number of events fluctuates, both move the same way by the same relative amount.

The varied sample is independent instead: a random excess in the nominal is not in the varied. There the errors add in quadrature, which is what `Divide` assumes.

**The true error of u/n.** With `Cov(u, n) = Σwᵢ` (each event adds `wᵢ` to `u` and 1 to `n`), error propagation gives:

```latex
\frac{\sigma(u/n)}{u/n} = \frac{\sigma_w / \bar{w}}{\sqrt{N}}
```

- `σ_w` is the spread of the weights **inside the bin**. The ratio fluctuates only because of *which* events land in the bin, not *how many*.
- How large `σ_w` is depends on the variable. The weight is a function of **true** energy (and flavour), so:
  - Reco Enu: a bin collects a spread of true energies (resolution), so `σ_w` is larger than in a true-energy bin.
  - Vertex Z / X: each bin holds events from the **whole** energy spectrum, so `σ_w/w̄` is the spread of the weights over the full flux, possibly a few %.
- It stays negligible anyway: even with `σ_w/w̄ = 20%` and `N ≈ 6000` (vertex bin) the error is ≈ 0.26%. Added in quadrature to 1.8%, that gives 1.82%.
- Not measured yet: compute it per bin (below) instead of assuming it.
- Treating `u` and `n` as independent (plain `Divide`) would give ≈ `√(2/N)` ≈ 1%: large and wrong, because it counts the same fluctuation twice.

So 0 is a very good approximation. The true error is small but not zero; it would grow only for very wide bins where the weight changes quickly.

**The nominal statistics are not lost.** The H1 test compares `r_v − r_u = (v − u)/n`. The nominal's fluctuations already enter once, through the error of `r_v` (`Divide` on two independent samples). Giving `r_u` an error too would count them twice.

**Exact error from existing histograms.** With an unweighted nominal and the same POT for both (`s = 1`), the covariance needs no separate fill. Per bin:

```latex
\sigma(u/n) = \frac{\sqrt{\sum w_i^2 - u^2/n}}{n} = \frac{\sqrt{\sigma_u^2 - u^2/n}}{n}
```

with `σ_u` the bin error of the universe from `ToTH1`, provided it equals `√Σw²`. To check first: does a `Spectrum` shifted by `FluxDialSyst` keep `Σw²`, or only `Σw`? If `σ_u² = u` exactly, Sumw2 is not kept and the formula gives 0 for the wrong reason.

## Expected statistical band under H1

Added to the ratio pad on 2026-11-30 (`band_u` in `MakeCompHists`, drawn with `E2` behind the points).

**Physical meaning.** If H1 is true, the varied sample is physically the nominal reweighted at −1σ. Even then, the red points would not sit exactly on the blue ones: nominal and varied are two independent MC samples with finite statistics. The band shows how much they are expected to scatter for that reason alone. About 68% of red points should fall inside it, about 95% within twice its width. It is the bin-by-bin, visual version of the χ²(H1) test. How to read it on the HornCurrent plots, and the pulls built from it: [[HornCurrent reweight vs varied sample#All statistics (2026-11-30)]].

What it is not:
- Not a horn-current uncertainty or a systematic. Only the MC (GENIE event) statistics of the two samples; it shrinks as `1/√N`.
- Not the uncertainty of the reweight prediction. The blue points have ≈ 0 error, and beam-simulation statistics are not included.

To judge by eye, measure the red point's distance from the band centre in units of the band half-width. Don't also add the red bar: the band already holds both samples' statistics.

**Calculation, per bin.**

1. Centre: `r_u = u / n` (clone of `r_us[0]`), with `u` = universe 1 and `n` = nominal, both at `pot = pot_n`.
2. Expected varied error under H1. At `pot_n` the varied should contain `u` events. Its histogram is the raw sample times `s_v = pot_n / POT_varied` (= 7.275e18 / 7.1279e18 ≈ 1.0206).

| Step | Formula |
|---|---|
| Expected raw varied events | `N_v,raw = u / s_v` |
| Poisson error on raw | `√(u / s_v)` |
| Error after scaling (× s_v) | `σ_v = √(s_v · u)` |
| Relative error squared | `(σ_v / u)² = s_v / u` |

3. Nominal error: `σ_n / n` from `ToTH1` (here `s = 1`, so `1/√n`).
4. Independent samples → relative errors add in quadrature:

```latex
\sigma_{\text{band}} = r_u \sqrt{\frac{s_v}{u} + \left(\frac{\sigma_n}{n}\right)^2}
```

5. `Draw("E2")` draws a box per bin, full bin width, from `r_u − σ_band` to `r_u + σ_band`. Bins with `u ≤ 0` or `n ≤ 0` get no band.

**Example, Enu bin 10** (`n = 20152`; `r_u ≈ 0.99` is illustrative, so `u ≈ 19950`):
- `s_v/u = 1.0206 / 19950 ≈ 5.12e-5`
- `(σ_n/n)² = 1/20152 ≈ 4.96e-5`
- sum ≈ `1.008e-4`, root ≈ 0.0100 → `σ_band ≈ 0.0099` (±1%).

**Band vs red error bars.** The red bars (`Divide`) use the same formula with the **observed** varied content `v` instead of `u`: `(σ_r/r)² = s_v/v + (σ_n/n)²`. Since `v` and `u` differ by ~1%, the widths are almost identical. The difference is conceptual: the band is the scatter predicted by H1, independent of how the observed varied sample fluctuated. The χ² uses the error of `r_v`, numerically almost the same.

**Approximations.**
- Gaussian, symmetric ±1σ: fine with thousands of events per bin.
- No per-event weights, so errors are `√N` (checked by the control test).
- `u` taken as exact: its own MC fluctuation ≈ `(σ_w/w̄)/√N`, negligible (see [[#Why universe / nominal has zero error]]). Its beam-simulation uncertainty is not included (see [[#Beam-simulation statistics (open)]]).
- Beam-simulation statistics not included.

## Beam-simulation statistics (open)

The weights `w[0]`, `w[1]` and the varied flux come from beam-simulation histograms with finite statistics. This error:
- is **correlated across all events** and across analysis bins: it is not reduced by more GENIE files and does not show up in `σ_w` inside a bin;
- moves the H1 prediction (blue points) directly, so it can matter against a ~1% effect, especially in the tails of the flux where weight bins have few entries.

How to estimate it:
1. Quick check: plot the weight histograms vs true energy, with errors. Visible bin-to-bin jumps of ~1% mean it matters.
2. Replicas: make ~50 copies of the weight histograms, each bin fluctuated within its stat error; recompute `r_u` for each; per-bin spread = error, spread across bins = covariance matrix.
3. If comparable to `σ(r_v)`: add the covariance to the χ² of H1, `χ² = Δᵀ (V_r_v + V_beam)⁻¹ Δ`.

## `utils.h`

- `DrawRatio`, `DrawOverlay`: `if (GetSumw2N() == 0) Sumw2()` is a no-op, since `ToTH1` already returns histograms with Sumw2 set. Errors are correct for any `pot_n`.
- `TRatioPlot(h_v, h_n)` with no option: default `"pois"` (`TGraphAsymmErrors::Divide`), as far as I recall. Not checked on the installed ROOT version.
  `"pois"` treats contents as integer counts: fine at `s = 1`, wrong asymmetric errors for scaled histograms (`s ≠ 1`).
- `IntegralAndError` and `err_R` (quadrature of the relative errors) are correct.
- KS / AD tests use effective entries `(Σw)²/Σw²`, which are correct given correct Sumw2.

## Why the error bars look large

They are large compared with the effect (~1%), not in absolute terms. With ~290k events per sample:

| Variable | Filled bins | Events / bin | Ratio error per bin, ≈ √(2/N) |
|---|---|---|---|
| Reco Enu, 2–8 GeV | 15 | ~2k–30k | ~1–3% |
| Vertex Z | 47 | ~6k | ~1.8% |
| Vertex X | 34 | ~8.5k | ~1.5% |

The effect is below 1σ in each bin and only shows up when bins are combined in the χ².
- Fix for vertices: rebin (e.g. 20 bins → < 1% per bin).
- More files help slowly: errors scale as `1/√N`.

Results obtained with these errors (χ² tables, plots, pulls): [[HornCurrent reweight vs varied sample#All statistics (2026-11-30)]].

## Next

- [ ] If the universe histogram's own error is ever needed: use `√Σw²` (per-event weights), not `√(content)`.
- [ ] Check that `FluxDialSyst`-shifted spectra keep `Σw²` (compare `σ_u²` with `u`).
- [ ] Compute `σ(u/n)` per bin for reco Enu, vertex Z, vertex X; replace the assumed 0.5% with the measured numbers.
- [ ] Beam-simulation statistics: smoothness check of the weight histograms, then replicas if needed.
