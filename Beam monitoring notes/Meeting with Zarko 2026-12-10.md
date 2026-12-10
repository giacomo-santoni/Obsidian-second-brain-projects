---
tags: [beam-monitoring, sand, meeting, systematics, g4lbnf, dk2nu, root]
date: 2026-12-10
---

# Meeting with Zarko 2026-12-10

Call with Zarko (beam / G4LBNF), with me and my supervisor at Imperial. Topic: how to treat the focusing systematics in the SAND beam monitoring analysis, and the dk2nu production problems.
Transcripts: [[2026-12-10_1459_clean]] (cleaned), [[2026-12-10_1459]] (raw). Both are automatic transcriptions, so names and technical terms may be misspelled.

## Where the tolerances come from

- Most focusing tolerances were **copied from NuMI** and assumed to be achievable for LBNF. Some have since been refined and made more granular.
- They are **not real requirements, and not even real tolerances**: they are "good enough" numbers. The project gives a value it thinks it can achieve, the analysis plugs it in, and if the effect on the spectrum is acceptable the value is kept.
- The project would like a requirement on every parameter, but deriving one from the analysis for all ~50 systematics is too expensive. Many do nothing to the spectrum (e.g. a 0.5 mm misalignment of horn C).
- If SAND finds that some tolerances are **not** good enough, they want to know.

## Knowing a parameter vs seeing a change

Zarko separated two questions:
1. Do we know the absolute value to 1% (e.g. the horn current)?
2. Can we see a 1% *change* in the spectrum?

For monitoring, (2) is what matters, and it is useful even if (1) isn't known. Whatever SAND turns out to be sensitive to is probably important, because it affects the flux. Some parameters SAND may not see could still matter for DUNE-PRISM (e.g. horn eccentricity / magnetic field, which affect off-axis more than on-axis). It's useful to know where those gaps are.

Horn current: the real stability is probably much better than ±1 kA (300 ± 1 kA). Katsuya would quote a number well below 1 kA, but pushing it that far would need a more rigorous proof.

## Suggested direction for the analysis

- No need to start from "1σ and only look beyond it": **start from nominal** and measure what SAND can see.
- Define a metric (χ² or whatever is used) and compute its change for the tolerance values of the main parameters: horn current, horn A shifts/tilts, target misalignment.
- Ask the question both ways:
  - how long SAND takes to see a given change (e.g. −3 kA): what I have done so far ([[POT scan]]);
  - **the flip side**: what is the smallest change SAND sees in 12 h, 1 day or 1 week (e.g. 3 kA after a day, maybe 0.5 kA after a week).
- This needs more G4LBNF runs at several values (e.g. a horn current scan), then interpolation / extrapolation between them. Also check **how linear** the effect is.
- Order the parameters by size: start with the biggest ones and leave the negligible ones out for now.
- Look at the DocDB talks on focusing uncertainties by Ian K. (surname unclear in the transcript: "Kotler/Codler"), especially the plot with all the uncertainties. Zarco can send the right slides if I can't find them.

## dk2nu production and ROOT version

- I produced 2σ variation dk2nu files with g4lbnf, but the **ROOT version** they are written with doesn't match the one in the GENIE container used for ND production (older, ~6.14). See [[How dk2nu files are used in GENIE generation]].
- G4LBNF depends on ROOT only weakly (TFile, TTree), so linking against an older ROOT should be possible, but it complicates running on the grid.
- Zarco's advice: **first ask Alex (ND production)**, because ND production has to move to a newer ROOT anyway (the new production will use a Spack environment).
- Zarco will update the G4LBNF Spack environment (the current version plus a newer Geant4 for development). As a fallback, he can add an environment with an older ROOT for me.

## g4lbnf version and tag

- The existing variation flux files were made with **v3r5p9**, which is not tagged in the repository. I can only produce p10. I compared them two months ago and they were the same.
- From p10 on there are code restructurings **and geometry updates that change the flux**. So I just need to be **self-consistent**: produce nominal and variations with the same version.
- Since p10 there is a single template macro from which all the systematic variations are generated (instead of one macro per ±σ). I already use it, so I'm on "p10 + N commits", which is fine as long as it doesn't change under me.
- Zarco will **tag a version before my big production**, with some bug fixes. One geometry fix he'd like (target hall shielding, relevant for DUNE-PRISM and the lowest-energy bins on axis) has nobody working on it, so it may come later. **Give him a day's notice** before big productions.

## Action items

- [ ] Me: talk to Alex about the ROOT version in the ND production GENIE container.
- [ ] Me: find Ian K.'s DocDB slides on focusing uncertainties; ask Zarco if I can't.
- [ ] Me: extend the study: the flip side (smallest change seen in 12 h / 1 day / 1 week), a scan of several horn current values, a metric, a linearity check.
- [ ] Me: produce nominal and variations with the same g4lbnf version; tell Zarco a day before big productions so he can tag.
- [ ] Zarco: update the Spack environment; tag g4lbnf before production; an environment with older ROOT if needed.
- [ ] Next week: catch up with Zarco again.

## After the call (in person, from the transcript, unreliable)

The conversation in Italian after the call was transcribed as English, so it is hard to read. It seems to sketch the plan: simulate horn current shifts of −1 … −6 kA, find how long SAND takes to notice each one (e.g. 6 kA within an hour, smaller shifts after longer times), plot that, and compare with the tolerance from Katsuya (something like half a kA). The ROOT/container issue was to be discussed with Alex.
