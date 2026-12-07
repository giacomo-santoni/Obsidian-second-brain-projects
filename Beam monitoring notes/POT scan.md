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

**POT needed for p < 0.05 and p < 0.01** (added 2026-12-04):
- `FindCrossing`: the first scan point where the median p (`alt`) is below the threshold, log-log interpolation with the previous point. If it is already below at the first point: "< first POT"; if never: "> last POT (not reached)".
- Thresholds in `sopt.pThresholds = {0.05, 0.01}`. `POTScan` returns them and writes `<prefix>_crossings.txt`; `my_analysis.C` prints a table for the three observables at the end.
- Plots: `python3 lblpwgtools/bm_analysis/plot_pot_scan.py [tests_dir]` reads the three summaries and writes into `tests/{nu_energy,muon_energy,muon_momentum}/`. Each p-value plot has a star at each crossing and a box with the POT needed.
- `Chi2Test(..., "UU")` was also added to the tests (2026-12-04). Its results are not recorded here yet: first check that they make sense (see [[#Next]]).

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

## The old method: 1 file, 2 files, 3 files, ...

Before the toys, the scan was done like this: run `my_analysis` on 1 file, then 2, then 3, ...; run a test each time; plot p-value vs POT. The idea was that the real MC contains the real fluctuations, so the p-value is based on "observed data", as in the real experiment.

That is not wrong. It simulates exactly what the real experiment will do: accumulate data and recompute p. But the curve is **one possible history** of the experiment. The POT scan asks about **all possible histories**.

**Coin example.** How many flips are needed to notice a coin is biased (55% instead of 50%)? Flip 10, 20, 30, ... times and compute p each time. Say p crosses 0.05 at 400 flips. A colleague with an identical coin crosses it at 900, a third at 150. Nobody made a mistake: each has their own sequence. "400 flips are enough" is only the result of one sequence. The answer is a distribution: e.g. 500 flips are enough in 50% of cases, 1200 in 90%. Getting it needs many sequences. Here the MC files are the sequence of flips, and the p vs POT curve is one history.

**The points of the curve are not independent.** The 3-file sample contains the 2-file sample, which contains the 1-file sample. If file 1 happens to have a fluctuation that mimics the beam change, it stays in all later points, slowly diluted. So the curve looks smooth and convincing, but it is **one random draw evolving slowly**, not N independent measurements confirming each other. Its smoothness says nothing about the spread of the result.

**p-value vs sensitivity.**

| Question | What it needs | Old method |
|---|---|---|
| "With *these* data, is the beam compatible with nominal?" | one p-value on the observed data | ✅ exactly this |
| "With X POT, will I see the change?" | distribution of p-values at X POT | ❌ only one sample |

With real data, the first question is the right one, and the old method is the analysis to do. A sensitivity study asks the second question, and one history is not enough.

**Optional stopping.** Reading the curve as "the change is visible from the point where p crosses 0.05" is a **sequential** test. Even if the beam did not change at all, a random walk of p-values has a probability much higher than 5% of crossing 0.05 at least once along the way. Watching data as they come in and stopping when "it shows" inflates false positives. The `null` toys also expose this.

**Turning it into a sensitivity study.** Many independent histories are needed instead of one:
1. **Disjoint file subsamples.** At the 1-file POT, use files 1, 2, 3, ... separately (K independent p-values). At the 2-file POT, use pairs (1,2), (3,4), ... (K/2 p-values). And so on. Limit: fewer subsamples as POT grows, down to one at `pot_max`.
2. **Poisson toys** (`pot_scan.h`). Each toy is an independent history, at no cost and at any POT.

Method 1 at low POT is the cross-check of method 2: if the p-value distributions agree, the Poisson toys can be trusted where there are not enough files.

## Results (run of 2026-12-03)

Summaries in `workspace/bm_results_all_stats/horn_current_neg/tests/`, plots in its `nu_energy/`, `muon_energy/`, `muon_momentum/` subfolders. MC POT: `pot_max` = 7.13e18. The varied spectrum has ≈ 1.0% fewer events than the nominal one (`mu_v / mu_n` = 0.990).

**POT needed for the median p-value (nominal vs varied) to go below the threshold:**

| p < 0.05 | KS | KS(N) | AD |
|---|---|---|---|
| reco ν energy | 2.7e18 | **1.2e18** | 2.3e18 |
| reco μ energy | > 7.1e18 (not reached) | **2.0e18** | > 7.1e18 (not reached) |
| reco μ momentum | > 7.1e18 (not reached) | **1.8e18** | > 7.1e18 (not reached) |

| p < 0.01 | KS | KS(N) | AD |
|---|---|---|---|
| reco ν energy | 4.3e18 | **1.9e18** | 4.2e18 |
| reco μ energy | > 7.1e18 (not reached) | **3.3e18** | > 7.1e18 (not reached) |
| reco μ momentum | > 7.1e18 (not reached) | **3.1e18** | > 7.1e18 (not reached) |

**Power at `pot_max` = 7.13e18** (fraction of `alt` toys with p < 0.05):

| | KS | KS(N) | AD |
|---|---|---|---|
| reco ν energy | 0.90 | 1.00 | 0.92 |
| reco μ energy | 0.09 | 0.97 | 0.19 |
| reco μ momentum | 0.17 | 0.97 | 0.21 |

**`null` calibration** (fraction of nominal-vs-nominal toys with p < 0.05, mean over the 9 POT points; expected 0.05):

| | KS | KS(N) | AD |
|---|---|---|---|
| reco ν energy | 0.026 | 0.034 | 0.046 |
| reco μ energy | 0.019 | 0.027 | 0.057 |
| reco μ momentum | 0.027 | 0.034 | 0.055 |

What this says:
- **KS(N) is the most sensitive test** for all three observables: about 1–2e18 POT for p < 0.05. It is the only test that also uses the total number of events, and the varied sample has ≈ 1% fewer. Part of its sensitivity therefore comes from the rate, not from the shape. In a real measurement the rate depends on the absolute flux normalisation and its uncertainty, which the toys do not include: to check before trusting the KS(N) numbers.
- **Shape-only tests (KS, AD)** see the change only in reco ν energy (≈ 2.5e18 POT for p < 0.05). In the muon energy and momentum the shape change is too small to be seen with the available MC POT.
- **Calibration.** AD is well calibrated (≈ 0.05). KS and KS(N) are conservative (≈ 0.02–0.03): on binned histograms they reject less often than they should, so their POT values are slightly pessimistic.
- **Precision.** All crossings fall between 1e18 and 7.1e18, where the scan only has 3 points (1e18, 3e18, 7.1e18). The interpolation there is coarse: add points (e.g. 1.5e18, 2e18, 5e18) for more precise values.

## Limit: POT above the MC POT

The toys only simulate the fluctuation of the *data* and treat the MC template as exact. Above `pot_max`, the template's own statistical fluctuations are no longer negligible, and they are not in the toys, so the sensitivity is optimistic. `POTScan` prints a warning when `pot > potMC`.

## Next

- [x] Run the scan and record median p and power vs POT for the three observables (2026-12-03 run, [[#Results (run of 2026-12-03)]]).
- [x] Check the `null` calibration: AD ≈ 0.05, KS and KS(N) ≈ 0.02–0.03 (conservative).
- [ ] Add POT points between 1e18 and 7.1e18 (e.g. 1.5e18, 2e18, 5e18) for more precise crossings.
- [ ] KS(N): how much of the sensitivity comes from the ≈ 1% rate difference, and is it robust against the flux normalisation uncertainty?
- [ ] Chi2 (`Chi2Test` "UU"): rerun `my_analysis.C` and understand whether the result makes sense before recording it. Note: "UU" is a homogeneity test, shape only (totals free), ndf = nbins − 1, no under/overflow by default.
- [ ] Cross-check: at `pot_max` (or lower), split the files into K disjoint groups, compute one p-value per group, and compare with the Poisson toys at the same POT. If they agree, the Poisson approximation holds at all POT.
- [ ] Check whether the nominal `CAF_fluxsyst` spectra are weighted.

## Related
- [[Error handling in CAFAna]]
- [[HornCurrent reweight vs varied sample]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
