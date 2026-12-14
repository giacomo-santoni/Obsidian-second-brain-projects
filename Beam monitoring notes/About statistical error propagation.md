---
tags: [beam-monitoring, statistics, errors, dk2nu, cafana, flux]
date: 2026-12-14
---

# About statistical error propagation

General rules for the statistical errors in every comparison of the beam monitoring studies: flux level with dk2nu files, and event level with CAFAna. Each case below has the derivation, the assumptions, and where it is used.

The CAFAna-specific details (`ToTH1`, `Divide`, the H1 band, `utils.h`) stay in [[Error handling in CAFAna]]. The results that use these formulas are in [[HornCurrent table vs dk2nu fluxes and SAND table]] (flux level) and [[HornCurrent reweight vs varied sample]] (event level).

> [!summary] The rules in one table
> | Quantity | Samples | Statistical error | Section |
> |---|---|---|---|
> | One bin, weighted entries | — | $\sqrt{\sum w^2}$ | [[#1. One bin of a weighted histogram]] |
> | varied / nominal | independent | relative errors in quadrature | [[#4. Case A: varied / nominal (independent samples)]] |
> | weighted / nominal | same entries | **0** if the weight is constant in the bin (true E binned like the table), $\propto\sigma_c/\sqrt{N}$ otherwise (reco E, vertex) | [[#5. Case B: weighted / nominal (same entries)]] |
> | varied − weighted, χ² vs reweight | — | the error of varied / nominal only | [[#7. Case C: difference from the model, and the χ²]] |
> | (+1σ − −1σ)/2, one-sided shifts, asymmetry | three independent samples | nominal noise suppressed / once / twice | [[#8. Case D: combinations of ±1σ]] |
> | mean over points fed by the same decays | correlated | exact: $\sum_i \bar w_i^2$; upper bound: mean of the σ | [[#9. Case E: averages over points that share the same decays]] |
> | files reused m times | — | relative error set by **distinct** files | [[#10. Case F: reused flux files]] |
> | GENIE events from a finite flux | two stages | $1/N + \sigma_\varepsilon^2$ | [[#11. Case G: two stages, flux noise frozen into the events]] |
> | the weight table itself | — | unknown: the file has no errors | [[#12. Case H: errors of the weight table]] |

---

## Notation

- $N$, $V$, $P$, $M$: bin contents of nominal, varied, +1σ, −1σ.
- Entry $i$ carries a weight $w_i$. In dk2nu, $w_i$ = location weight × `nimpwt` (one entry = one decay). In CAFAna, $w_i = 1$ (one entry = one GENIE event).
- $c_i = 1 + \sigma\,h(E_i)$: the flux-systematic weight of entry $i$. $h$ is the table shift per +1σ (e.g. `ND_nu_numu_4`).
- $W = \sum_i w_i c_i$: the nominal reweighted.
- $R$: a ratio; $\delta X$: the fluctuation of $X$ around its expectation; $v_X = \mathrm{Var}(X)$.

## 1. One bin of a weighted histogram

**Result.**
$$C = \sum_i w_i, \qquad \mathrm{Var}(C) = \sum_i w_i^2$$

**Derivation.** The number of entries $K$ that fall in the bin is Poisson with mean $\lambda$. The weights are independent draws from the weight distribution of that bin. $C = \sum_{i=1}^{K} w_i$ is a compound Poisson variable. By the law of total variance:
$$\mathrm{Var}(C) = E[K]\,\mathrm{Var}(w) + \mathrm{Var}(K)\,E[w]^2 = \lambda\,(E[w^2] - E[w]^2) + \lambda\,E[w]^2 = \lambda\,E[w^2]$$
The best estimate of $\lambda E[w^2]$ from the sample is $\sum_i w_i^2$.

**Special cases.**
- $w_i = 1$: $\sum w^2 = N$, so the error is $\sqrt N$ (CAFAna, GENIE events).
- Uniform scale $w_i = s$: error $s\sqrt N$, relative error $1/\sqrt N$ unchanged. Writing $\sqrt{sN}$ instead is wrong by $\sqrt s$ ([[Error handling in CAFAna#Scaling is a weight]]).
- Variable weights (dk2nu): the relative error is $1/\sqrt{N_\text{eff}}$, with $N_\text{eff} = (\sum w)^2/\sum w^2 \le N$. A few large weights dominate the error.

In the dk2nu scripts every histogram is filled twice, with $w$ and with $w^2$ (`S[...,0]` and `S[...,1]` in `hc_reweight_check.py`, `hc_slice_check.py`).

## 2. POT normalisation and rebinning

**POT.** Flux per POT $f = C/\text{POT}$, so $\mathrm{Var}(f) = \sum w^2/\text{POT}^2$. POT is taken as exact, which is the same as the uniform scale of section 1.

**Rebinning.** Each entry goes into exactly one bin of a given histogram, so different bins of the **same** sample are independent. Merging bins sums both $\sum w$ and $\sum w^2$. This is exact as long as the new edges are edges of the fine grid (`rebin` in the scripts checks it with `assert`).

> [!warning] When bins are NOT independent
> If one physical decay or event contributes several entries (several points, reused files), the entries are correlated and $\sum w^2$ is wrong. See sections 9 and 10.

## 3. Linear error propagation

For a function $F(X_1, \dots, X_n)$ of fluctuating quantities, to first order:
$$\delta F = \sum_k \frac{\partial F}{\partial X_k}\,\delta X_k \quad\Rightarrow\quad \mathrm{Var}(F) = \sum_{k,l} \frac{\partial F}{\partial X_k}\frac{\partial F}{\partial X_l}\,\mathrm{Cov}(X_k, X_l)$$

For a ratio $R = A/B$:
$$\frac{\mathrm{Var}(R)}{R^2} = \frac{\mathrm{Var}(A)}{A^2} + \frac{\mathrm{Var}(B)}{B^2} - 2\,\frac{\mathrm{Cov}(A,B)}{AB}$$

This is valid when the relative errors are small: below 1% here, so the approximation is excellent. Every case below is this formula with a different covariance.

## 4. Case A: varied / nominal (independent samples)

The two samples come from different simulations (different Geant4 runs for the dk2nu; different productions for the CAFs), so $\mathrm{Cov}(V, N) = 0$:
$$R_v = \frac{V/\text{POT}_V}{N/\text{POT}_N}, \qquad \frac{\sigma(R_v)}{R_v} = \sqrt{\frac{v_V}{V^2} + \frac{v_N}{N^2}}$$
with $v = \sum w^2$, each sample with its own POT.

- **Where:** `erv` in `flux-files-studies/hc_reweight_plot_pm.py` (line 41); `TH1::Divide` in `my_analysis_syst.C`.
- **Size:**
  - dk2nu, νμ at SAND on-axis, ~1e9 POT per sample: 0.06–0.15% per table bin in 2–8 GeV. The nominal alone is 0.04–0.10%.
  - CAFAna, νμ CC in the FV: ~1% per bin on the peak.
- **Assumption 1, independence.** It holds if the two productions do not share random seeds or protons. Nominal (official OEDS21) and varied (pweather) are separate productions. If they shared seeds, the error would be overestimated.
- **Assumption 2, every entry independent.** Neutrinos from the same proton or hadronic cascade are correlated in reality, so $\sum w^2$ slightly underestimates the error. This is second order, because one proton gives several decays spread over many bins. The split-half test of the nominal (even vs odd files, χ² ≈ ndf) shows that $\sqrt{\sum w^2}$ describes the real file-to-file scatter ([[HornCurrent table vs dk2nu fluxes and SAND table#Result of the +1σ test: the table is right, the nominal fluctuated]]).

## 5. Case B: weighted / nominal (same entries)

The reweighted nominal is not a new sample: it is the **same entries** with an extra factor $c_i$. In one bin:
$$N = \sum_i w_i, \qquad W = \sum_i w_i c_i, \qquad R_w = W/N$$

**Covariance.** Each entry contributes $w_i$ to $N$ and $w_i c_i$ to $W$. As in section 1, the variances and the covariance are sums over entries:
$$\mathrm{Var}(N) = \sum_i w_i^2, \qquad \mathrm{Var}(W) = \sum_i w_i^2 c_i^2, \qquad \mathrm{Cov}(W, N) = \sum_i w_i^2 c_i$$

**Variance of the ratio.** Insert these into section 3 and multiply by $R_w^2 = W^2/N^2$:
$$\mathrm{Var}(R_w) = \frac{1}{N^2}\left[\sum w_i^2 c_i^2 + R_w^2 \sum w_i^2 - 2R_w \sum w_i^2 c_i\right] = \frac{1}{N^2}\sum_i w_i^2\,(c_i - R_w)^2$$

The last step completes the square. **Only the spread of the weights inside the bin around their mean matters.** The number of entries does not, because it moves $W$ and $N$ together.

### B1. Constant weight in the bin: error exactly 0

If all entries in the bin have the same $c_i = c$, then $R_w = c$ and every term $(c_i - R_w)^2$ vanishes:
$$\mathrm{Var}(R_w) = 0 \quad\text{exactly}$$
$W$ is $N$ times a constant. This is the case of the dk2nu plots, see section 6.

### B2. Weight varying in the bin

Define the weighted spread $\sigma_c^2 = \sum w_i^2 (c_i - \bar c)^2 / \sum w_i^2$, with $\bar c \approx R_w$:
$$\frac{\sigma(R_w)}{R_w} \approx \frac{\sigma_c/\bar c}{\sqrt{N_\text{eff}}}$$
- For $w_i = 1$ this is $(\sigma_w/\bar w)/\sqrt N$ in [[Error handling in CAFAna#Why universe / nominal has zero error]], where the CAFAna universe weight is called $w$.
- **Exact value from histograms:** expanding the square,
  $$\sum w_i^2 (c_i - R_w)^2 = \sum (w_i c_i)^2 - 2R_w \sum w_i^2 c_i + R_w^2 \sum w_i^2$$
  This needs three histograms: $\sum (wc)^2$ (the Sumw2 of the reweighted histogram), $\sum w^2 c$ (one extra fill), and $\sum w^2$ (the Sumw2 of the nominal).
- For $w_i = 1$ the middle term is $2R_w \sum c_i = 2R_w^2 N$, and the formula reduces to $\sigma_u^2 - u^2/n$ in the CAFAna note.

**Why not `Divide` (independent errors).** `Divide` gives $\sqrt{2/N}$ for $c \approx 1$. That counts the same Poisson fluctuation twice, once in $W$ and once in $N$, although it cancels in the ratio.

## 6. True energy vs reco energy: why the weight is constant in one case and not in the other

The weight $c_i = 1 + \sigma\,h(\text{flavour}, \text{slice}, E_\text{true})$ is a **step function of the true neutrino energy**. It is read from a table bin and not interpolated (FluxWeighter: `GetBinContent`). Whether section B1 or B2 applies depends only on which variable the histogram is binned in.

**True energy, with the table's bin edges (dk2nu flux plots).**
- In the dk2nu scripts the histogram variable is $E_\nu$ computed from the decay kinematics: it **is** the true energy.
- The fine bins (0.25 GeV) are contained in the table bins: the table edges 0, 0.25, …, 4, 4.5, 5.75, 8.5, 13 GeV all lie on the fine grid.
- After rebinning to the table edges, every entry in a bin has the same $h$, so $c_i = c$ and the error is exactly 0 (B1). In `hc_reweight_plot_pm.py` the weighted/nominal ratio is written directly as `rw = 1 + σ·h_b`, with no error.
- Off-axis slice and flavour are fixed by the histogram (one point or one slice, one flavour), so they do not spread $c$ either.
- B1 would fail for a bin that straddles a table edge, or for a histogram mixing slices or flavours.

**Reco energy (CAFAna).**
- An event in reco bin [3.0, 3.4) GeV can have a true energy anywhere from ~2 to ~5 GeV, because of the energy resolution and of feed-down from NC or missing energy.
- Its weight is read at the **true** energy, so the events of one reco bin carry different $c_i$: across the dip, $c$ for νμ at −1σ goes from ~1.00 to ~0.955. Then $\sigma_c > 0$ and the error is small but not 0 (B2).
- Order of magnitude: even if $\sigma_c/\bar c$ were 1.5% (the full spread of the dip), with $N = 6000$ the error would be $0.015/\sqrt{6000} \approx 0.02\%$. That is negligible against the ~1% of $\sigma(R_v)$, which is why 0 is a good approximation in CAFAna too.

**Vertex X, vertex Z, muon variables.** Each bin collects events from the whole energy spectrum, so $\sigma_c$ is the spread of $c$ over the full flux: still at the percent level, and still negligible.

**Consequence for the tests.**
- In true energy (flux level) the weight is constant in the bin, and the comparison between varied and weighted is direct and as sharp as possible.
- In reco energy, smearing mixes neighbouring true energies. The structure of $h$ is averaged out (for example the bin-to-bin noise of the table, ~0.3%, see section 12), and the comparison is less sensitive to it. This is a reason why event-level tests cannot see differences that the flux-level test resolves.

## 7. Case C: difference from the model, and the χ²

The test of "is the varied sample the nominal reweighted?" compares, bin by bin:
$$d = R_v - R_w = \frac{V'}{N} - \frac{W}{N}, \qquad V' = V\,\frac{\text{POT}_N}{\text{POT}_V}$$

**Derivation.** To first order:
$$\delta R_v = \frac{\delta V'}{N} - R_v\frac{\delta N}{N}, \qquad \delta R_w = \frac{\delta W - R_w\,\delta N}{N}$$
$V'$ is independent of $N$ and $W$, so:
$$\mathrm{Cov}(R_v, R_w) = -\frac{R_v}{N^2}\left[\mathrm{Cov}(N, W) - R_w\,\mathrm{Var}(N)\right] = -\frac{R_v}{N^2}\sum_i w_i^2\,(c_i - R_w)$$
$$\mathrm{Var}(d) = \mathrm{Var}(R_v) + \mathrm{Var}(R_w) - 2\,\mathrm{Cov}(R_v, R_w)$$

**Results.**
- **B1 (constant weight):** $\mathrm{Var}(R_w) = 0$ and $\mathrm{Cov} = 0$, so $\sigma(d) = \sigma(R_v)$ **exactly**.
- **B2 with $w_i = 1$:** $\sum_i (c_i - R_w) = 0$ by the definition of $R_w$, so $\mathrm{Cov} = 0$ exactly and $\sigma^2(d) = \sigma^2(R_v) + \mathrm{Var}(R_w)$. The second term is the small B2 value of section 5.
- **In general:** $\sigma(d) \approx \sigma(R_v)$, which is what both the dk2nu plots (`ed = erv`) and the CAFAna χ² use.

**The nominal statistics enter once.** $\sigma(R_v)$ already contains $v_N$. Putting the `Divide` error on $R_w$ as well would count the nominal fluctuation twice and make the χ² too small. The only correct extra term is the B2 value, $\mathrm{Var}(R_w)$ from section 5.

**χ².**
$$\chi^2 = \sum_\text{bins} \frac{d_b^2}{\sigma^2(R_{v,b})}, \qquad \text{ndf} = \text{number of bins (no fitted parameter)}$$
Bins are independent (section 2), so there is no covariance matrix, as long as section 9 does not apply.

**What the χ² means when some errors are missing.** The χ² measures the distance in units of the errors **included**. With 1e9 POT per sample, differences of a few tenths of a percent give χ² in the thousands. It is a test of "statistics alone explain the difference", not a measure of how relevant the difference is. For relevance, use the amplitude fit (μ, see [[HornCurrent reweight vs varied sample#The μ fit]]), whose result does not depend on how large the χ² is.

## 8. Case D: combinations of ±1σ

Three independent samples, $N$, $P$ (+1σ) and $M$ (−1σ), per POT, with variances $v_N, v_P, v_M$ (section 2). The nominal appears in every ratio, so how its noise enters depends on the combination.

**One-sided shifts.**
$$u = \frac{P}{N} - 1, \qquad \frac{\sigma(u)}{1+u} = \sqrt{\frac{v_P}{P^2} + \frac{v_N}{N^2}}$$
$$d = 1 - \frac{M}{N}, \qquad \frac{\sigma(d)}{1-d} = \sqrt{\frac{v_M}{M^2} + \frac{v_N}{N^2}}$$
The full nominal noise enters each of them.

**Symmetric (centred) shift**, the best estimate of the slope per σ:
$$s = \frac{P - M}{2N}, \qquad \delta s = \frac{\delta P - \delta M}{2N} - s\,\frac{\delta N}{N}$$
$$\sigma(s) = \frac{\sqrt{v_P + v_M + 4 s^2\,v_N}}{2N}$$
The nominal noise is **multiplied by $s$** (a few %), so it is almost removed. Also $s = (u + d)/2$. (`esy` in `hc_slice_compare.py`, line 44.)

**Asymmetry (linearity test).**
$$a = \frac{P + M}{2N} - 1 = \frac{u - d}{2}, \qquad \sigma(a) = \frac{\sqrt{v_P + v_M + (P+M)^2\,v_N/N^2}}{2N} \approx \frac{\sqrt{v_P + v_M + 4v_N}}{2N}$$
Here the nominal noise enters with **weight 2**: a nominal too high by $\varepsilon_n$ lowers both $P/N$ and $M/N$ by $\varepsilon_n$, so $a$ moves by $-\varepsilon_n$. That is the signature used to find $\varepsilon_n \approx +0.2\%$ in the SAND FV ([[HornCurrent table vs dk2nu fluxes and SAND table#Result of the +1σ test: the table is right, the nominal fluctuated]]).

**Correlation between $u$ and $d$.** They share the nominal: $\mathrm{Cov}(u, d) = -\mathrm{Cov}(P/N, M/N) = -\frac{PM}{N^2}\frac{v_N}{N^2} \approx -\frac{v_N}{N^2}$. This is negative and must be included if $u$ and $d$ enter the **same** χ². Two separate χ² (one for +1σ, one for −1σ), as in the plots, are fine.

### Reading the residuals of the reweight test with ±1σ

With $d_\pm = R_\pm - (1 \pm h)$, the residuals of the ±1σ reweight tests (bottom panels of the ±1σ plot), three different causes give three different signatures:

| Cause | $d_+$ | $d_-$ | shows up in |
|---|---|---|---|
| table slope wrong: true slope $s = h + \delta h$ | $+\delta h$ | $-\delta h$ | half-difference $(d_+ - d_-)/2 = s - h$ |
| nominal noise $\varepsilon_n$ | $-\varepsilon_n$ | $-\varepsilon_n$ | half-sum $(d_+ + d_-)/2 = a$ |
| true curvature (non-linear response) $q$ | $+q$ | $+q$ | half-sum |

So **mirror-image residuals mean the table slope is wrong**, and same-sign residuals mean nominal noise or non-linearity. Errors: half-difference = $\sigma(s)$, half-sum = $\sigma(a)$ above.

Result for νμ, SAND on-axis, all files (1007 nominal, 1010 −1σ, 1009 +1σ), table bins up to 8.5 GeV ([[HornCurrent table vs dk2nu fluxes and SAND table#12. On-axis point, slice average and current scan with all nominal files (2026-12-12/14)]]):
- half-difference: χ² = 3376/19, up to ±1% (−0.9 to −1.0% at 3.25–3.75 GeV, +0.7% at 4–4.5 GeV);
- half-sum: χ² = 32/19, ≤ 0.2%, weighted mean over 2–8 GeV −0.04 ± 0.02%.

The whole disagreement is in the slope of the table, not in the nominal and not in non-linearity.

## 9. Case E: averages over points that share the same decays

In `hc_slice_check.py` the flux of every decay $i$ is computed at $K$ points $p$ (12 points in the slice), and the slice flux is the mean:
$$F = \frac{1}{K}\sum_p \sum_i w_{ip} = \sum_i \bar w_i, \qquad \bar w_i = \frac{1}{K}\sum_p w_{ip}$$

**Exact variance.** The independent units are the **decays**, not the (decay, point) pairs. Section 1 applied to the per-decay sums gives:
$$\mathrm{Var}(F) = \sum_i \bar w_i^{\,2}$$
This needs $\bar w_i$ **before** squaring, i.e. one more histogram filled with $(\frac{1}{K}\sum_p w_{ip})^2$ per decay. The weekend scripts did not fill it.

**Bounds from the per-point $\sigma_p = \sqrt{\sum_i w_{ip}^2}$** (what was stored):
- Lower bound, as if the points were independent: $\frac{1}{K}\sqrt{\frac{1}{K}\sum_p \sigma_p^2}$, i.e. $\sim\sigma/\sqrt K$. Wrong here, because every point uses the same decays.
- Upper bound, full correlation: by Minkowski's inequality, $\sqrt{\sum_i (\frac{1}{K}\sum_p w_{ip})^2} \le \frac{1}{K}\sum_p \sqrt{\sum_i w_{ip}^2}$, so
  $$\sigma(F) \le \frac{1}{K}\sum_p \sigma_p \quad\text{(mean of the σ)}$$
- **Used in `hc_slice_compare.py` (line 42): the upper bound.** It is conservative: the χ² of the slice is at most slightly too small. That is one reason why the slice χ² (2797) and the on-axis χ² (3376) should not be compared literally. The μ values are not affected.

**Alternative without the problem** (the SAND table jobs, `sand_fill.py`): one random point per decay and region. Then every entry is one decay and $\sum w^2$ is exact. The price is the sampling noise of the random points, which is included in $\sum w^2$.

## 10. Case F: reused flux files

The nominal SAND production used 288 dk2nu files, each 3–4 times ([[HornCurrent table vs dk2nu fluxes and SAND table#8. Why the event-level μ (1.10 ± 0.17) differs from the flux-level μ (0.86 ± 0.02)]]). If a file is used $m$ times, its $m$ copies are **identical**, not independent. In the flux they behave like one entry with weight $m\,w$:
$$C = m\sum w, \qquad \mathrm{Var}(C) = \sum (m w)^2 = m^2 \sum w^2, \qquad \frac{\sigma(C)}{C} = \frac{\sqrt{\sum w^2}}{\sum w}$$
The relative error is that of the **distinct** files: reusing a file adds no information. Treating the copies as independent ($m\sum w^2$) would underestimate the relative error by $\sqrt m$.

## 11. Case G: two stages, flux noise frozen into the events

GENIE events are generated from a flux $\hat\Phi = \Phi(1 + \varepsilon)$ that is itself a finite-statistics estimate. $\varepsilon$ is the beam-simulation noise of the dk2nu files, fixed once the files are chosen. Given $\varepsilon$, the number of events in a bin is Poisson with mean $\lambda(1+\varepsilon)$. By the law of total variance:
$$\mathrm{Var}(n) = E[\mathrm{Var}(n \mid \varepsilon)] + \mathrm{Var}(E[n \mid \varepsilon]) = \lambda + \lambda^2\sigma_\varepsilon^2 \quad\Rightarrow\quad \frac{\sigma(n)}{n} = \sqrt{\frac{1}{\lambda} + \sigma_\varepsilon^2}$$

**Consequences.**
- **More events do not remove $\sigma_\varepsilon$.** It is frozen into every event generated from those files.
- **varied / nominal (events):**
  $$\frac{\sigma^2(R_v)}{R_v^2} = \frac{1}{N_v} + \frac{1}{N_n} + \sigma_{\varepsilon_v}^2 + \sigma_{\varepsilon_n}^2$$
  CAFAna's `Divide` contains only the first two terms.
- **weighted / nominal (events):** same events **and** same flux, so $\varepsilon_n$ cancels in the ratio, just as the event count does (section 5).
- **χ² of varied vs reweight:** $d = R_v - R_w$ must carry $\sigma_{\varepsilon_v}^2 + \sigma_{\varepsilon_n}^2$ on top of the event errors. Including it raised the error of the event-level μ by ×1.13 ([[HornCurrent table vs dk2nu fluxes and SAND table#Where the excess comes from (GENIE-level checks)]]).
- **At flux level (dk2nu plots) there is only the first stage:** the errors in those plots **are** $\sigma_\varepsilon$ of the two samples, computed with $\sum w^2$ (section 1).
- **Correlation between bins.** At a single point, one decay gives one energy, so the flux bins are independent. Over a volume (or a slice average, section 9), one decay feeds several energy bins at different points, so $\varepsilon$ is correlated across energy bins. A bootstrap over dk2nu files gives the full covariance.

| What helps | Event term $1/N$ | Flux term $\sigma_\varepsilon^2$ |
|---|---|---|
| more GENIE events, same dk2nu files | ↓ | unchanged |
| more distinct dk2nu files | unchanged | ↓ |
| reusing the same dk2nu files more times | ↓ (more events) | unchanged (section 10) |

## 12. Case H: errors of the weight table

**The table carries no usable errors.** In `flux_variations_FD_and_PRISM_2023.root` the bin errors of `HornCurrent/ND_nu_numu/ND_nu_numu_4` are $\sqrt{\text{content}}$ for positive contents and 0 for negative ones. Examples: content 4.53% → "error" 21.3%; content 0.44% → 6.6%; content −0.37% → 0. This is the ROOT default without `Sumw2`, so the numbers mean nothing. Checked 2026-12-14.

**The table does have a noise, which can be estimated.** Below 2.5 GeV, $h$ zig-zags by ±0.3–0.4% from bin to bin, while the dedicated samples, with errors of 0.03%, are smooth. The half-difference of section 8 shows it directly: it alternates in sign (+0.28, −0.25, +0.43, −0.24, −0.39, +0.48 %) bin by bin. Its size agrees with the "~0.3% noise per bin" estimated on 2026-12-04 ([[HornCurrent table vs dk2nu fluxes and SAND table#3. Flux computation from the dk2nu files]]).

**How to include it.** For an uncorrelated per-bin table error $\sigma_h$:
$$\chi^2 = \sum \frac{d^2}{\sigma^2(R_v) + \sigma_h^2}$$
With $\sigma_h \approx 0.3\%$ and $\sigma(R_v) \approx 0.1\%$, the χ² drops by roughly ×10 in the bins where the noise dominates. The peak residual (~1%) stays significant, because it is a coherent shape and not noise.

**Replicas** (the method in [[Error handling in CAFAna#Beam-simulation statistics (open)]]) need $\sigma_h$ per bin, which the file does not provide. Options:
- the per-bin scatter of the half-difference in regions where the true slope is smooth (as above);
- or rebuild the table from the dk2nu files, which gives its errors directly, as was done for the SAND table (bin errors = statistical error on Δ).

## 13. Checklist for a new comparison

1. Are the weights per entry different from 1? Then use $\sum w^2$, never $\sqrt{\text{content}}$.
2. Are the two samples independent (different productions, different files)? → Case A.
3. Is one sample the other reweighted? → Case B: is the weight constant inside each bin of the histogram variable (true E with the table's edges), or not (reco E, vertex)?
4. Is the model built from the same entries as the reference? → Case C: the error is that of the independent ratio only.
5. Does one decay or event enter more than once (several points, reused files)? → Cases E, F.
6. Do the events come from a finite flux? → Case G: add $\sigma_\varepsilon^2$.
7. Does the model have its own uncertainty (table)? → Case H.
8. Read the χ² as "statistics alone?". Read the size of the difference from μ or from the residuals in %.

## Related

- [[Error handling in CAFAna]]
- [[HornCurrent table vs dk2nu fluxes and SAND table]]
- [[HornCurrent reweight vs varied sample]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
