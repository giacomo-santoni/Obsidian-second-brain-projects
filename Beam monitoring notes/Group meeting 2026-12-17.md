---
tags: [meeting, group-meeting, beam-monitoring, horn-current, dk2nu, nova, dune]
date: 2026-12-17
---

# Group meeting 2026-12-17

Linda's group meeting, the last one before the Christmas break. Updates from Oscar, Dhruv, me, Eugene and Alex.
Transcripts: [[2026-12-17_1105_clean]] (cleaned), [[2026-12-17_1105]] (raw). The recording started
while Oscar was already presenting. The transcription is automatic, so names and terms may be misspelled.

## My update: horn current weights vs varied dk2nu

What I showed (see [[HornCurrent weights - location tests and 0.25 GeV energy offset]]):
- Following Luke's suggestion, I now do the weights vs varied comparison **at dk2nu level** instead of at CAF level, so the rest of the workflow can't affect it.
- The spectrum from dk2nu has to be computed at a location: `calcLocationWeights` / `calcEnuWgt`, as GENIE does.
- A single on-axis point at the ND gives poor agreement. The horn current weights are constant within 1 m slices, so I used several points in the 0–1 m slice (assuming x/y symmetry, for CPU time). Better, but still not good.
- Weights are applied as w = 1 + σ·h. Agreement gets much better if the energy at which the weights are read is **shifted by about 0.25 GeV**. The cause is not understood yet. In the Q&A I said "energy minus 0.5": the transcript isn't clear on the number.

Feedback:
- **Linda:** the weights were produced for one sign of the variation and **flipped** for the other, assuming the horn current effect is symmetric. That symmetry may break at the ~250 MeV level. So compare **like with like**: simulate the same sign the weights were made for (e.g. 303 rather than 297 kA) and compare with those weights, without the flip.
- **Alex:** check that the energies being compared are defined the same way (rest mass etc.). It is the neutrino energy, so this is less of a worry.
- **Everyone:** asking **Luke for his flux files and the inputs** he used for the weights, to reproduce his result, is a good idea.

Production plan:
- A 296 kA flux simulation has started (Zarko's suggestion, see [[Meeting with Zarko 2026-12-10]]), plus nominal with more dk2nu statistics. The cluster is busy, so it's slow.
- I asked Zarko for a g4lbnf tag. Before Christmas: produce many varied dk2nu files and start the simulations, so they run over the holidays.
- Linda: for the horn current, do a scan of several values, around 295, 296, 297, 298, 299, 301, 302, 304 kA (the exact list is unclear in the transcript).

## Oscar: ML energy estimator

- Sparse tail bins weigh a lot: one bin has 172 events (0.15% of validation) but 6.8% of the validation loss weight. Merging subsamples S2 and S3 for flat sampling should help.
- Sampling schemes: **2N**, **hybrid**, **loss-weighted**. Their validation losses lie on top of each other; the training loss falls more the more sampling there is, i.e. more overtraining (the same events repeated within an "epoch"). Linda's two readings: either there is something in the 2N models we don't exploit, or the models are saturated on unseen data.
- Training: cyclic learning rate, no early stopping; best checkpoint from the minimum of a 7-epoch moving average of the validation loss.
- Score: resolution in 1–3 GeV (most weight), migration into the dip, bias + "peak pull", and resolution in 3–6 GeV (less weight). Each metric is taken relative to R08 and normalised by the spread across 49 trained models; more negative is better. Linda: with 3–6 GeV the peak pull double-counts the dip migration. Keep it for the talk and discuss later.
- 18 models (hybrid/weighted × learning rate × seeds): the top six improve the resolution significantly over R08. Hybrid overtrains more than weighted.
- Training sample 76% → 86% (test 20% → 10%): top six unchanged, overtraining clearly reduced, so he moves on with 86%.
- Not penalising events above 6 GeV changes the number of true neutrinos reconstructed there by only ~0.5–1%. It creates a peak near 6 GeV in the spectrum. Alex: add a dashed line at 5 GeV, where the analysis stops, for people reading the slides offline.
- Conclusion: leaning towards **weighted**, but he will run both in the fit and **pick by sensitivity improvement**, not by these metrics.
- Linda: the overtraining reduction is promising (100% might be enough), but what level is acceptable (6%? 3%?) is an open question. For the thesis the metric may need revisiting; to discuss in the new year. Alex: also check **data/MC** on real data.

## Dhruv: partially contained sample

- Spectra (unoscillated, oscillated, background) for events passing the BDT, now with the threshold that maximises purity × efficiency: small change. Good cosmic rejection. Signal νμ + ν̄μ; background cosmics, νe, NC.
- Separate thresholds for contained vs uncontained muons don't help: the contained sample has too few events.
- **Super FOM** (S² over S + B + a background-uncertainty term) scanned over BDT threshold 0.5–1, on 0–5 GeV. With σ = 11%, the optimum is ≈ 0.94–0.95, stable vs last week. Varying σ from 0 to 50% doesn't move it. Linda: use 0–15% (add 5%), which is more realistic for νμ.
- Alex: try the FOM in the dip region (1–2 GeV) only. Linda: everything will need rerunning once Oscar's energy estimator is chosen.
- Needs a bigger cosmics sample (currently ~5%). Oscar's grid jobs are failing often but should be merged today.
- Lima (Fermilab) graduates in May and will hand over to Dhruv in January. Dhruv needs to learn **CAFAna** and redo the studies there.

## Eugene: BDT studies

- Reco vertex y vs θμ by category; two cosmic populations (near-vertical, and ~50°).
- Linda: the goal is not to reproduce CVN/ReMId but to use their scores as inputs. He was showing the old version.
- Purity = efficiency at a cut of 0.855 with all backgrounds; small train/validation discrepancy, plus RMSE and log-loss.
- Next: new notebook with all ~20 official CVN scores as inputs; signal νμ + ν̄μ CC, background everything else.

## Alex

- DUNE: ND→FD **extrapolation** (as in NOvA). νμ disappearance and νe appearance are coded up; he is choosing variables. For now it needs the same reconstruction near and far, so he uses 2×2 CAFs at the ND. Huddle with the LBL conveners on Monday; aiming for a collaboration meeting update.
- NOvA: subsample fits paper, ~2/3 draft, reviewed.

## Linda and logistics

- Eugene: by the end of the day, send a rough BDT performance with the CVN and ReMId scores (BDT output, chosen cut, sample breakdown as a table), to see whether the cosmic rejection works.
- Linda is off from Monday until **7 January**. On 7 January **Oscar runs the meeting** (Linda and Alex at DUNE UK); the week after, some people are at CERN.

## My action items

- [ ] Compare like with like: simulate the same sign of horn current variation the weights were made for (e.g. 303 kA), no flip, and compare.
- [ ] Ask Luke for his flux files and the inputs used for the horn current weights; try to reproduce them.
- [ ] Understand the ~0.25 GeV energy offset.
- [ ] Get the g4lbnf tag from Zarko; before Christmas start the varied dk2nu production (horn current scan) to run over the holidays.
