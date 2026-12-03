---
tags: [beam-monitoring, sand, cafana, statistics, toys]
date: 2026-12-03
---

# POT scan

How many POT does SAND need to see that the beam has changed, i.e. to tell the nominal spectrum from the `horn_current_neg` one? For each POT value, Poisson pseudo-experiments (toys) are generated from the MC templates, and KS / AD tests are run on each one. The result is the distribution of p-values at that POT, not a single p-value.

## Setup

- Code: `lblpwgtools/bm_analysis/pot_scan.h` (`potscan::POTScan`), called from `my_analysis.C` when `kRunPOTScan = true`.
- Nominal: `sandreco_v1.2.1/nominal/CAF_fluxsyst.flat/0000000/*.root`. Varied: `sandreco_v1.2.1/horn_current_neg/CAF.flat/0000000/*.root`. These are two separate simulations, so their fluctuations are independent.
- Observables: reco Enu, reco muon energy, reco muon momentum. All with νμ CC + SAND FV.
- POT points: 1e15, 3e15, 1e16, 3e16, 1e17, 3e17, 1e18, 3e18 and `pot_max = min(pot_n, pot_v)`.
- `ScanOpts`: `nToys = 500`, `seed = 1234`, `runNull = true`, `alpha = 0.05`.

For each POT:
1. `MakeExpected`: `Spectrum::ToTH1(pot)` gives the expected spectrum μᵢ (see [[Error handling in CAFAna]] for the scaling).
2. `ApplyPoisStats`: nᵢ ~ Poisson(μᵢ) in every bin (under/overflow included). The result is an unweighted histogram with error √n.
3. `RunTests`: `KolmogorovTest`, `KolmogorovTest(..., "N")` (shape + normalisation), `AndersonDarlingTest`.
4. Two kinds of toy:
   - `alt`: nominal toy vs varied toy, i.e. an experiment in which the beam really changed.
   - `null`: two independent nominal toys, i.e. an experiment in which nothing changed. This calibrates the tests.

Output: `<prefix>_toys.txt` (one row per toy: `type pot toy pKS pKSN pAD`) and `<prefix>_summary.txt` (one row per type and POT: median p-value and power for each test).

## What a toy means physically

The scaled MC spectrum is an **expected value**: μᵢ is the mean number of events in bin i at that POT. A real experiment measures an integer nᵢ that fluctuates following Poisson(μᵢ). Two real spectra taken with the same beam are never identical. If you compare the expected spectra directly, any test calls them different, and the sensitivity is overestimated.

One toy is **one possible experiment** at that POT. Repeating it many times gives the distribution of possible outcomes.

## Why repeat it nToys times

The Poisson fluctuation does put the statistical uncertainty in, but one toy is **only one realisation** of it. The p-value of a toy is itself a random variable. At the same POT you could get p = 0.003 ("I see the change") in one toy and p = 0.21 ("I see nothing") in another. Both are equally plausible experiments.

There are two different questions:
- **p-value of one test**: "given these observed spectra, how compatible are they?" The fluctuations are already accounted for inside the test. This is the question for the real data.
- **POT scan**: "before measuring, what do I expect to see with X POT?" This is a prediction, so it needs the distribution of p-values.

What you get from the distribution:
- **Median p-value (`alt`)**: the typical experiment. This is the standard way to quote sensitivity.
- **Power** = fraction of `alt` toys with p < α: the probability of actually detecting the change at that POT. Power 0.9 with α = 0.05 means 9 experiments out of 10 see it.
- **`null` calibration**: under H0, p-values should be uniform, so the fraction with p < α should be ≈ α. If it is not, the test is not calibrated (low-stat bins; KS / AD are designed for continuous distributions, not binned histograms). In that case read the `alt` power with care.

A probability cannot be estimated from one event. The error on the power is √(P(1−P)/N): ±2.2% at most with 500 toys. With one toy you would only get 0 or 1.

**Asimov alternative.** Use μᵢ directly, without fluctuations, and get the median sensitivity analytically. That only works asymptotically and for likelihood-ratio tests, not for KS / AD on histograms. So here the toys are needed.

## Why scan in POT

The difference between the expected spectra grows like N, while the fluctuations grow only like √N. So power goes up and the median p-value goes down with POT. The POT where the power passes a threshold (or the median p drops below α) is the **minimum exposure needed to detect this beam change**. That is the physics result.

## Why not just use more MC files instead of toys

Idea: run on more and more real files (more POT) and take one p-value each time. Real MC already contains the fluctuations.

Two problems:

1. **Still one p-value per POT.** N files at a given POT are one realisation, i.e. the same as one toy. If p goes from 0.08 to 0.03 when files are added, you cannot tell more statistics from a lucky fluctuation. Adding files to the ones already used gives nested samples: the p-values at different POT points are correlated, and p vs POT becomes a random walk.
   To get a distribution you would need many **disjoint subsamples** at the same POT. That is valid ("MC toys" by subsampling), and it even includes all the real fluctuation sources (reconstruction effects etc.). But K experiments at POT X need K·X POT of simulation. For the large POT points this is not available: `pot_max` is already the limit.
2. **MC fluctuates like data only if it is unweighted.** Event weight 1 and simulated POT = target POT. With weights (flux, PPFX, ...) the variance is Σw², not N. The nominal loader reads `CAF_fluxsyst.flat`: check whether `Spectrum` applies weights.

What the current method does instead: all the available MC is used to estimate the **expected shape** μᵢ as precisely as possible (valid while POT_MC ≫ POT of the study). The data statistics are then generated with Poisson, as many times as needed, at no cost.
- **MC = model**: as precise as possible.
- **Toys = experiment**: repeated many times.

The independence of the two samples matters. If the varied spectrum were a reweight of the same nominal events, their fluctuations would be correlated and would cancel. Then comparing the two MC directly would overestimate the sensitivity (see [[HornCurrent reweight vs varied sample]]).

## Limit: POT above the MC POT

The toys only simulate the fluctuation of the *data* and treat the MC template as exact. Above `pot_max`, the template's own statistical fluctuations are no longer negligible, and they are not in the toys, so the sensitivity is optimistic. `POTScan` prints a warning when `pot > potMC`.

## Next

- [ ] Run the scan and record median p and power vs POT for the three observables.
- [ ] Check the `null` calibration: fraction with p < 0.05 ≈ 0.05 for KS, KS(N), AD.
- [ ] Cross-check: at `pot_max` (or lower), split the files into K disjoint groups, compute one p-value per group, and compare with the Poisson toys at the same POT. If they agree, the Poisson approximation holds at all POT.
- [ ] Check whether the nominal `CAF_fluxsyst` spectra are weighted.

## Related
- [[Error handling in CAFAna]]
- [[HornCurrent reweight vs varied sample]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
