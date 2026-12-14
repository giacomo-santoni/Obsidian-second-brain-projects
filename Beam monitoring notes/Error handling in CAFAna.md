---
tags: [beam-monitoring, sand, cafana, statistics, errors]
date: 2026-11-30
---

# Error handling in CAFAna

`Spectrum::ToTH1(pot)` already sets the correct statistical errors when it scales to a different POT: $\text{err} = s\sqrt{N_\text{raw}}$, with `s = pot / spectrum.POT()`. No manual fix is needed, and χ² tests do not depend on the reference POT. Verified with a control test on 2026-11-30 (below).

Context: the varied vs reweighted-nominal comparison in [[HornCurrent reweight vs varied sample]]. Weights: [[Flux systematics weights]].

> [!info] General version
> The derivations behind this note, valid for both CAFAna and the dk2nu flux comparisons, are in [[About statistical error propagation]]. That note covers weighted entries, covariance, true vs reco binning, ±1σ combinations, reused files, flux noise and the table errors. This note keeps the CAFAna-specific parts.

## Scaling is a weight

Each event enters a bin with weight $w$. The bin content is $C = \sum w$, and its variance is $\sum w^2$ (each event is Poisson with variance ≈ 1, and carries $w$).

$$
\sigma(C) = \sqrt{\sum_i w_i^2}
$$

- Unweighted events ($w = 1$): $\sum w^2 = \sum w = N$, so $\sqrt{\text{content}} = \sqrt{N}$ is correct.
- POT scaling is a uniform weight $w = s$: $\sigma = \sqrt{N s^2} = s\sqrt{N}$. The relative error stays $1/\sqrt{N_\text{raw}}$.
- Wrong version: $\sqrt{\text{scaled content}} = \sqrt{sN}$. Relative error $1/\sqrt{sN}$: off by a factor $\sqrt{s}$.
- Example with non-uniform weights: 100 events with $w = 0.5$. Content = 50. $\sqrt{50} \approx 7.1$ is wrong; $\sqrt{\sum w^2} = 5$ is right (10% = 1/√100).

The difference matters only when $s$ is far from 1. With $s \approx 14$ (e.g. scaling a 7e18 POT sample to 1e20), $\sqrt{\text{scaled content}}$ would underestimate errors by $\sqrt{14} \approx 3.7$.

CAFAna applies no event weights by default, so raw spectra hold the true counts $N$. The only per-event weights in `my_analysis_syst.C` are the flux-syst universe weights, $w[0] + \sigma\,(w[1] - w[0])$ from `FluxDialSyst::Shift`.

## Control test (2026-11-30)

Reco Enu histograms rebuilt at 10 × POT nominal (7.275e19), once with errors set by hand to $s\sqrt{N_\text{raw}}$ and once with the errors returned by `ToTH1`.

- All χ² values were identical to the standard test (e.g. H0 = 52.4012 / 15, H1 = 9.38626 / 15) in both versions.
- Per-bin errors on the nominal (`s = 10`):

| Bin | N_raw | Error from ToTH1 | √(content ×10) | s·√N_raw |
|---|---|---|---|---|
| 6 | 31474 | 1774.09 | 561.017 | 1774.09 |
| 10 | 20152 | 1419.58 | 448.91 | 1419.58 |
| 15 | 3155 | 561.694 | 177.623 | 561.694 |
| 20 | 2168 | 465.618 | 147.241 | 465.618 |

Conclusions:
- `ToTH1` keeps $\sum w^2$ and scales it with the contents: errors are $s\sqrt{N}$, not $\sqrt{sN}$.
- No hidden event weights: $s\sqrt{\sum w^2}$ equals $s\sqrt{\text{raw content}}$.
- The manual `SetStatErrorsFromRaw` helper was redundant and was removed from the macro, together with the test.

## How errors are treated in `my_analysis_syst.C`

1. **Nominal and varied histograms**: errors from `ToTH1(pot_n)`, i.e. $s\sqrt{N_\text{raw}}$ (above).
2. **Varied / nominal ratio** (`c.r_v`): `TH1::Divide`, independent samples:
   $\sigma_r^2 = r^2\left(\sigma_v^2/v^2 + \sigma_n^2/n^2\right)$. Correct: nominal and varied are separate MC productions. Drawn as the red points (`E1 X0`).
3. **Universe / nominal ratio** (`c.r_us`): errors set to 0 on purpose. The universe uses the same events as the nominal, reweighted, so the statistical fluctuations are almost fully correlated and cancel in the ratio. Details in [[#Why universe / nominal has zero error]].
4. **χ²** (`Chi2Range`): $\chi^2 = \sum (r_v - \text{model})^2/\sigma_r^2$, with only the error of $r_v$.
   - H0: model = 1 (horn current has no effect).
   - H1: model = universe 1 / nominal (the varied sample is the nominal reweighted at −1σ).
   - For H1 this is fine: $r_v - r_u = (v - u)/n$, and $u$ fluctuates almost like $n$, so the error is ≈ $\sigma_r$.
   - Bins with empty nominal are skipped, so ndf = 47 (Z) or 34 (X), not 100.
5. **Shape only**: the area factor multiplies both content and error; one degree of freedom is removed. The uncertainty on the area factor is neglected (small with ~290k events).
6. **Δχ² → σ**: $\sigma \approx \sqrt{\Delta\chi^2}$, a rough estimate valid for two simple hypotheses.

**Not included**: the statistics of the beam simulation. Possibly the largest missing term: see [[#Beam-simulation statistics (open)]].

## Why universe / nominal has zero error

The universe is not a new sample: it is the nominal's events, reweighted. Its statistical fluctuations move together with the nominal's (they are correlated), so they cancel in the ratio.

**What "correlated" means.** In one bin:
- Nominal: N events, weight 1 each → $n = N$.
- Universe 1: the **same** N events, weight $w_i = w[0] - (w[1] - w[0])$ each → $u = \sum w_i \approx \bar w N$.

If the MC happens to put 20300 events in bin 10 instead of 20152, the nominal goes to 20300 and the universe goes to ≈ $\bar w \cdot 20300$. The ratio stays ≈ $\bar w$. When the number of events fluctuates, both move the same way by the same relative amount.

The varied sample is independent instead: a random excess in the nominal is not in the varied. There the errors add in quadrature, which is what `Divide` assumes.

**The true error of u/n.** With $\mathrm{Cov}(u, n) = \sum w_i$ (each event adds $w_i$ to $u$ and 1 to $n$), error propagation gives:

$$
\frac{\sigma(u/n)}{u/n} = \frac{\sigma_w / \bar{w}}{\sqrt{N}}
$$

- $\sigma_w$ is the spread of the weights **inside the bin**. The ratio fluctuates only because of *which* events land in the bin, not *how many*.
- How large $\sigma_w$ is depends on the variable. The weight is a function of **true** energy (and flavour), so:
  - Reco Enu: a bin collects a spread of true energies (resolution), so $\sigma_w$ is larger than in a true-energy bin.
  - Vertex Z / X: each bin holds events from the **whole** energy spectrum, so $\sigma_w/\bar w$ is the spread of the weights over the full flux, possibly a few %.
- It stays negligible anyway: even with $\sigma_w/\bar w = 20\%$ and $N \approx 6000$ (vertex bin) the error is ≈ 0.26%. Added in quadrature to 1.8%, that gives 1.82%.
- Not measured yet: compute it per bin (below) instead of assuming it.
- Treating $u$ and $n$ as independent (plain `Divide`) would give ≈ $\sqrt{2/N}$ ≈ 1%: large and wrong, because it counts the same fluctuation twice.

So 0 is a very good approximation. The true error is small but not zero; it would grow only for very wide bins where the weight changes quickly.

**The nominal statistics are not lost.** The H1 test compares $r_v - r_u = (v - u)/n$. The nominal's fluctuations already enter once, through the error of $r_v$ (`Divide` on two independent samples). Giving $r_u$ an error too would count them twice.

**Exact error from existing histograms.** With an unweighted nominal and the same POT for both ($s = 1$), the covariance needs no separate fill. Per bin:

$$
\sigma(u/n) = \frac{\sqrt{\sum w_i^2 - u^2/n}}{n} = \frac{\sqrt{\sigma_u^2 - u^2/n}}{n}
$$

with $\sigma_u$ the bin error of the universe from `ToTH1`, provided it equals $\sqrt{\sum w^2}$. To check first: does a `Spectrum` shifted by `FluxDialSyst` keep $\sum w^2$, or only $\sum w$? If $\sigma_u^2 = u$ exactly, Sumw2 is not kept and the formula gives 0 for the wrong reason.

## Expected statistical band under H1

Added to the ratio pad on 2026-11-30 (`band_u` in `MakeCompHists`, drawn with `E2` behind the points).

**Physical meaning.** If H1 is true, the varied sample is physically the nominal reweighted at −1σ. Even then, the red points would not sit exactly on the blue ones: nominal and varied are two independent MC samples with finite statistics. The band shows how much they are expected to scatter for that reason alone. About 68% of red points should fall inside it, about 95% within twice its width. It is the bin-by-bin, visual version of the χ²(H1) test. How to read it on the HornCurrent plots, and the pulls built from it: [[HornCurrent reweight vs varied sample#All statistics (2026-11-30)]].

What it is not:
- Not a horn-current uncertainty or a systematic. Only the MC (GENIE event) statistics of the two samples; it shrinks as $1/\sqrt{N}$.
- Not the uncertainty of the reweight prediction. The blue points have ≈ 0 error, and beam-simulation statistics are not included.

To judge by eye, measure the red point's distance from the band centre in units of the band half-width. Don't also add the red bar: the band already holds both samples' statistics.

**Calculation, per bin.**

1. Centre: $r_u = u/n$ (clone of `r_us[0]`), with $u$ = universe 1 and $n$ = nominal, both at `pot = pot_n`.
2. Expected varied error under H1. At `pot_n` the varied should contain $u$ events. Its histogram is the raw sample times $s_v = \text{POT}_n/\text{POT}_\text{varied}$ (= 7.275e18 / 7.1279e18 ≈ 1.0206).

| Step | Formula |
|---|---|
| Expected raw varied events | $N_{v,\text{raw}} = u/s_v$ |
| Poisson error on raw | $\sqrt{u/s_v}$ |
| Error after scaling (× s_v) | $\sigma_v = \sqrt{s_v u}$ |
| Relative error squared | $(\sigma_v/u)^2 = s_v/u$ |

3. Nominal error: $\sigma_n/n$ from `ToTH1` (here $s = 1$, so $1/\sqrt{n}$).
4. Independent samples → relative errors add in quadrature:

$$
\sigma_{\text{band}} = r_u \sqrt{\frac{s_v}{u} + \left(\frac{\sigma_n}{n}\right)^2}
$$

5. `Draw("E2")` draws a box per bin, full bin width, from $r_u - \sigma_\text{band}$ to $r_u + \sigma_\text{band}$. Bins with $u \le 0$ or $n \le 0$ get no band.

**Example, Enu bin 10** ($n = 20152$; $r_u \approx 0.99$ is illustrative, so $u \approx 19950$):
- $s_v/u = 1.0206/19950 \approx 5.12\times10^{-5}$
- $(\sigma_n/n)^2 = 1/20152 \approx 4.96\times10^{-5}$
- sum ≈ $1.008\times10^{-4}$, root ≈ 0.0100 → $\sigma_\text{band} \approx 0.0099$ (±1%).

**Band vs red error bars.** The red bars (`Divide`) use the same formula with the **observed** varied content $v$ instead of $u$: $(\sigma_r/r)^2 = s_v/v + (\sigma_n/n)^2$. Since $v$ and $u$ differ by ~1%, the widths are almost identical. The difference is conceptual: the band is the scatter predicted by H1, independent of how the observed varied sample fluctuated. The χ² uses the error of $r_v$, numerically almost the same.

**Approximations.**
- Gaussian, symmetric ±1σ: fine with thousands of events per bin.
- No per-event weights, so errors are $\sqrt{N}$ (checked by the control test).
- $u$ taken as exact: its own MC fluctuation ≈ $(\sigma_w/\bar w)/\sqrt{N}$, negligible (see [[#Why universe / nominal has zero error]]). Its beam-simulation uncertainty is not included (see [[#Beam-simulation statistics (open)]]).
- Beam-simulation statistics not included.

## Beam-simulation statistics (open)

The weights `w[0]`, `w[1]` and the varied flux come from beam-simulation histograms with finite statistics. This error:
- is **correlated across all events** and across analysis bins: it is not reduced by more GENIE files and does not show up in $\sigma_w$ inside a bin;
- moves the H1 prediction (blue points) directly, so it can matter against a ~1% effect, especially in the tails of the flux where weight bins have few entries.

How to estimate it:
1. Quick check: plot the weight histograms vs true energy, with errors. Visible bin-to-bin jumps of ~1% mean it matters.
2. Replicas: make ~50 copies of the weight histograms, each bin fluctuated within its stat error; recompute $r_u$ for each; per-bin spread = error, spread across bins = covariance matrix.
3. If comparable to $\sigma(r_v)$: add the covariance to the χ² of H1, $\chi^2 = \Delta^T (V_{r_v} + V_\text{beam})^{-1} \Delta$.

**Update 2026-12-14.**
- **Noise of the varied and nominal fluxes: measured.**
  - The nominal production reused 288 dk2nu files, which gives 0.2–1.6% per bin in the FV. The varied production used 1000 files.
  - Including this noise raises the error of the event-level μ by ×1.13 ([[HornCurrent table vs dk2nu fluxes and SAND table#Flux statistical noise per region]]).
  - How it enters the ratios: [[About statistical error propagation#11. Case G: two stages, flux noise frozen into the events]].
- **Noise of the weight table: the file has no usable errors.**
  - The bin errors of `HornCurrent/ND_nu_numu_4` are √content (no `Sumw2`), so replicas (step 2) cannot use them.
  - Step 1 was done at flux level instead: below 2.5 GeV the table zig-zags by ±0.3–0.4% per bin, while the dedicated dk2nu shifts are smooth.
  - This is below the CAFAna per-bin errors (~1%), and reco smearing averages it further.
  - Details: [[About statistical error propagation#12. Case H: errors of the weight table]].

## `utils.h`

- `DrawRatio`, `DrawOverlay`: `if (GetSumw2N() == 0) Sumw2()` is a no-op, since `ToTH1` already returns histograms with Sumw2 set. Errors are correct for any `pot_n`.
- `TRatioPlot(h_v, h_n)` with no option: default `"pois"` (`TGraphAsymmErrors::Divide`), as far as I recall. Not checked on the installed ROOT version.
  `"pois"` treats contents as integer counts: fine at $s = 1$, wrong asymmetric errors for scaled histograms ($s \neq 1$).
- `IntegralAndError` and `err_R` (quadrature of the relative errors) are correct.
- KS / AD tests use effective entries $(\sum w)^2/\sum w^2$, which are correct given correct Sumw2.

## Why the error bars look large

They are large compared with the effect (~1%), not in absolute terms. With ~290k events per sample:

| Variable | Filled bins | Events / bin | Ratio error per bin, ≈ √(2/N) |
|---|---|---|---|
| Reco Enu, 2–8 GeV | 15 | ~2k–30k | ~1–3% |
| Vertex Z | 47 | ~6k | ~1.8% |
| Vertex X | 34 | ~8.5k | ~1.5% |

The effect is below 1σ in each bin and only shows up when bins are combined in the χ².
- Fix for vertices: rebin (e.g. 20 bins → < 1% per bin).
- More files help slowly: errors scale as $1/\sqrt{N}$.

Results obtained with these errors (χ² tables, plots, pulls): [[HornCurrent reweight vs varied sample#All statistics (2026-11-30)]].

## Next

- [ ] If the universe histogram's own error is ever needed: use $\sqrt{\sum w^2}$ (per-event weights), not $\sqrt{\text{content}}$.
- [ ] Check that `FluxDialSyst`-shifted spectra keep $\sum w^2$ (compare $\sigma_u^2$ with $u$).
- [ ] Compute $\sigma(u/n)$ per bin for reco Enu, vertex Z, vertex X; replace the assumed 0.5% with the measured numbers.
- [ ] Beam-simulation statistics: smoothness check of the weight histograms, then replicas if needed.
