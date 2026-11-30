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
3. **Universe / nominal ratio** (`c.r_us`): errors set to 0 on purpose. The universe uses the same events as the nominal, reweighted, so the statistical fluctuations are almost fully correlated and cancel in the ratio.
4. **χ²** (`Chi2Range`): `χ² = Σ (r_v − model)² / σ_r²`, with only the error of `r_v`.
   - H0: model = 1 (horn current has no effect).
   - H1: model = universe 1 / nominal (the varied sample is the nominal reweighted at −1σ).
   - For H1 this is fine: `r_v − r_u = (v − u)/n`, and `u` fluctuates almost like `n`, so the error is ≈ `σ_r`.
   - Bins with empty nominal are skipped, so ndf = 47 (Z) or 34 (X), not 100.
5. **Shape only**: the area factor multiplies both content and error; one degree of freedom is removed. The uncertainty on the area factor is neglected (small with ~290k events).
6. **Δχ² → σ**: `σ ≈ √Δχ²`, a rough estimate valid for two simple hypotheses.

**Not included**: the statistics of the beam simulation. Both the reweight weights and the varied flux come from beam simulations with their own fluctuations, shared by all events and not reduced by more GENIE files.

## `utils.h`

- `DrawRatio`, `DrawOverlay`: `if (GetSumw2N() == 0) Sumw2()` is a no-op, since `ToTH1` already returns histograms with Sumw2 set. Errors are correct for any `pot_n`.
- `TRatioPlot(h_v, h_n)` with no option: default `"pois"` (`TGraphAsymmErrors::Divide`), as far as I recall. Not checked on the installed ROOT version.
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

Consistency check on normalisation: total ratio error `√(1/286844 + 1/295924) ≈ 0.26%`. The 1.07% deficit after POT scaling is ≈ 4σ, i.e. χ² ≈ 17, matching the vertex Δχ² (17.3 Z, 16.8 X). The vertex Δχ² is all normalisation.

## Results (2026-11-30, nominal 7.275e18 POT, varied 7.1279e18 POT)

| Variable | χ² H0 | χ² H1 | Δχ² full | Δχ² shape only |
|---|---|---|---|---|
| Reco Enu, 2–8 GeV | 52.4 / 15 | 9.39 / 15 | 43.0 (~6.6σ) | 19.7 (~4.4σ) |
| Vertex Z | 55.9 / 47 | 38.6 / 47 | 17.3 (~4.2σ) | 0.21 |
| Vertex X | 53.4 / 34 | 36.6 / 34 | 16.8 (~4.1σ) | −0.20 |

- The −1σ reweight describes the varied sample (H1 p-values 0.35–0.86; χ²/ndf ≈ 1, so errors are neither under- nor overestimated).
- Energy: real shape effect at ~4.4σ.
- Vertices: normalisation only (~1.1%), no shape effect, as expected.
- Stable with respect to the previous run with fewer nominal files (Δχ² full 45.6 → 43.0, shape 21.3 → 19.7).

## Next

- [ ] Rebin vertex Z / X to ~20 bins.
- [ ] Draw the expected statistical band around universe 1 / nominal (H1) in the ratio pad.
- [ ] If the universe histogram's own error is ever needed: use `√Σw²` (per-event weights), not `√(content)`.
