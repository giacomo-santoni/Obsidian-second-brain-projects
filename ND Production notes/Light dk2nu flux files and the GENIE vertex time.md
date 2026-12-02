---
tags: [nd-production, genie, dk2nu, edep-sim, sandreco, beam-monitoring, debug]
date: 2026-12-02
---

# Light dk2nu flux files and the GENIE vertex time

A production made from "light" dk2nu files (no ancestor information) is not comparable with one made from full dk2nu files. GENIE puts a nonsense vertex time (≈ −1 ms) in the event, edep-sim tracks neutrons for much longer, and many more iron interactions become visible in SAND.

Found while comparing `nominal` with `horn_current_neg`: [[HornCurrent reweight vs varied sample]].

## Symptom

Reco `Enu.calo` spectrum, no cuts, both samples scaled to the same POT: the varied sample has many more events, **uniformly in every energy bin**. With a numuCC cut that requires a reconstructed muon, the two spectra agree.

Samples:
- nominal: `productions_beam_monitoring/nominal/run-caffluxsyst/sand_events_nominal_FHC.caffluxsyst.sand.full.sandstt1/CAF.flat/0000000`
- varied: `productions_beam_monitoring/horn_current_neg/run-cafmaker/sand_events_horncurrentneg_FHC.caf.sand.full.sandstt1/CAF.flat/0000000`

Per 1e13 POT (5 files each):

| | true ν | reco interactions | reco / true |
|---|---|---|---|
| nominal | 11.18 | 7.26 | 0.65 |
| horn_current_neg | 11.43 | 8.23 | 0.72 |

The flux shift gives only about +2% at truth level, but about +13% after reconstruction. The difference is entirely in reconstruction efficiency.

### Plots (full statistics)

Made with the diagnostics block of `lblpwgtools/bm_analysis/my_analysis.C` (`kRunDiagnostics`), on the whole `0000000/` of both samples. The block was then removed from the macro. Copy of the macro with it: `/exp/dune/app/users/gsantoni/beam_monitoring/my_analysis_with_diagnostics.C` (blocks marked `[diag]`). Samples: 7.3e18 POT nominal, 7.1e18 POT varied. The varied sample is scaled to the nominal POT, so every ratio is a per-POT comparison. Originals in `workspace/bm_results_all_stats/horn_current_neg/plots/`.

**1. Truth is fine.** All true interactions (`NuTruths()`), no reconstruction involved. The varied/nominal ratio vs true Eν is about 1 everywhere. In total there are 8.17M (nominal) vs 8.30M (varied) true interactions, so +1.7%. The excess is similar for every type: νμ CC 1.015, νμ NC 1.020, ν̄μ CC 1.020, ν̄μ NC 1.029, νe 1.011.

![[2026-12-02_diag_truth_all_enu.png]]

**2. Reco: the inclusive spectrum is different.** Reco `Enu.calo`, no cuts. The varied sample has +13% events (5.30M vs 5.99M including overflow). The ratio is flat at about 1.13, also above 10 GeV, where a horn-current change should have almost no effect.

![[2026-12-02_reco_nu_energy.png]]

**3. The excess is all in the NC-like category (no reconstructed muon).** Reco interactions split by what is reconstructed:

| reco category | nominal | varied | v/n |
|---|---|---|---|
| no SAND particles | 0 | 0 | – |
| 0 primary μ (NC-like) | 3 026 292 | 3 733 036 | **1.234** |
| 1 μ, in FV | 318 578 | 315 388 | 0.990 |
| 1 μ, out of FV | 1 955 757 | 1 938 579 | 0.991 |
| ≥ 2 primary μ | 31 | 20 | – |
| total | 5 300 658 | 5 987 023 | 1.129 |

The extra +707k interactions all have 0 reconstructed muons. In truth they are NC (+188k), but mostly CC whose muon is not reconstructed (+463k νμ CC, +30k ν̄μ CC). This matches the yoke (Fe) interactions that are seen only through secondary activity (see below). Every reco interaction is matched to a different true interaction (no splitting), and the fraction of true interactions that are reconstructed goes from 64.9% (nominal) to 72.1% (varied).

![[2026-12-02_diag_reco_category.png]]

**4. Confirmed by the numuCC selection.** `kNuMuCC`: SAND particles and exactly one reconstructed primary muon. The ratio is about 0.99 and flat in energy (2.106M vs 2.087M in the plot range). Events with a reconstructed muon are visible anyway, so they do not depend on the late activity.

![[2026-12-02_reco_energy_numu_cc.png]]

## Ruled out

- **caffluxsyst**: the nominal sample from cafmaker and from caffluxsyst gives identical counts.
- **sandreco container / build**: both `.sub` files load the same image, and both runs used the same local build (`install_sandreco`, last library built 2026-11-27 14:00, before both runs).
- **sandreco config**: same modules and thresholds in both logs. The fast reco is truth-driven and **has no time window**: an interaction is reconstructed if any of its particles leaves hits above `min_energy_deposit`, and hits are assigned to interactions by track id, never by time.
- **Spill build**: both samples used `overlaySinglesIntoSpillsSorted.C` (no TOF), according to all 100 logs of each. It only shifts times rigidly (vertex, trajectories and hits keep their Δt), so it cannot add or remove hits.
- **convert2edepsim**: same code (last modified 2026-11-24 13:21, before both runs). Track ids are renumbered, not times.
- **edep-sim / GENIE settings**: identical commands, geometry, Geant4 version, physics list, macro, tune, splines, maxpath, `-t volSAND`. The **only** difference is the flux file.
- **Vertex distribution**: for iron interactions, the radial and |x| distributions, the true energy and `nprim` are the same in both samples.

## Where the efficiency differs

All the difference is in **iron** (yoke) interactions:

| true target | eff nominal | eff varied |
|---|---|---|
| Fe | 0.54 | 0.64 |
| Pb (ECAL) | 0.998 | 0.998 |
| C | 0.995 | 0.998 |

At fixed vertex position and energy, the varied sample is about +10% higher in every bin. NC goes up more than CC (0.60 → 0.68 vs 0.67 → 0.73).

An iron interaction is reconstructed with efficiency ≈ 1 if at least one secondary leaves hits in SAND, and ≈ 0.11 otherwise, in both samples. What differs is how often it has such a secondary: 52% of Fe interactions have no visible secondary in nominal, 41% in varied. This is stable file by file (0.52 ± 0.004 vs 0.41 ± 0.003), so it is systematic.

## Cause

1. **The flux files.** The `pweather_bfUncert2022_g4lbnf_v3r5p9_QGSP_BERT_OEDS21_*` files are light dk2nu files. `ancestor` has a single element with every field at the dk2nu default −999999 (`startt`, `startx/y/z`, `pdg`, …). The `decay` block (decay point, parent type, parent momentum) is complete.
   In the official files (`LBNF-DK2NU-FILES/v3r5p9/OfficialEngDesignSept2021`) the full chain is present: first ancestor is the proton with `startt = 0`, last is the neutrino with `startt` ≈ 30–120 ns.

2. **GENIE vertex time.** `gevgen_fnal` sets roughly `EvtVtx[3]` = `startt` of the last ancestor + flight time from the decay point to the vertex:
   - nominal: ≈ **+1945 ns** (mostly ~574 m of flight);
   - varied: −999999 + ~1.6 µs ≈ **−998 400 ns**.

   (Inferred from the numbers: the `GDk2NuFlux.cxx` source is not in the container, only the header.)

3. **edep-sim.** The macro uses `/generator/time/set free`, so Geant4 starts each event at the GENIE time. The physics list includes `neutronTrackingCut`, which by default (Geant4 default, not set in our macro) **kills neutrons whose global time exceeds 10 µs**:
   - nominal: neutrons live at most about 8 µs after the vertex;
   - varied: about 1 ms, so slow neutrons in the iron thermalise and get captured, and the capture γs reach the ECAL and tracker.

   Measured in the edep-sim files (300 events per file):

   | | t0 | hits with Δt > 1 µs | hits with Δt > 8 µs | max Δt |
   |---|---|---|---|---|
   | nominal | +1945 ns | 12–17% | **0.04–0.07%** | 1.7–3.0e4 ns |
   | horn_current_neg | −998 400 ns | 28–31% | **17–19%** | 8e11–2.7e12 ns |

4. **sandreco.** Without a time window, the late capture γs make otherwise invisible yoke interactions count as reconstructed. Events with a reconstructed muon are visible anyway, which is why the numuCC + reco-μ selection agrees.

The spill build cannot fix this: it relabels the event time, but which hits exist was already decided by edep-sim using the GENIE t0.

## Consequences

- Any comparison between a production from full dk2nu files and one from light files is biased in every selection that includes interactions visible only through late activity: inclusive, NC-like, yoke. The numuCC + reco-μ selection is much less affected.
- `ND_PRODUCTION_USE_NU_TOF=1` (`overlaySinglesIntoSpillsSortedWithNuIntTime.cpp`) cannot run on light files. `getNuCreationTime` throws on `startt == -999999`, and `getNuTOF` also uses `ancestor.back().startx/y/z`.
- Even with the same t0, there are hits up to 10¹² ns after the vertex (non-neutron late particles, e.g. decays, are not cut). These make no sense within a spill, but the fast reco counts them.

## Fix options

1. **Fill the ancestor in patched copies of the light files** (never overwrite the shared dataset):
   - `ancestor[0].startt` = neutrino creation time. For the neutron cut, any value from 0 to a few hundred ns is fine. For a physical value: |decay point − target| / (β c) of the parent, with β from `decay.pdpx/pdpy/pdpz` and the parent mass from `decay.ptype` (error of a few ns, ignoring horn deflection and energy loss).
   - `ancestor[0].startx/y/z` = `decay.vx/vy/vz`, only needed if `USE_NU_TOF=1` is wanted.
   - Then re-run the varied chain from GENIE onwards.
2. **Force the same t0 in edep-sim** for both samples (fixed time instead of `/generator/time/set free`, or zero `EvtVtx[3]` in the gtrac files). No TOF timing is then possible in either sample.
3. In any case, consider a **time window on hits** (in sandreco or at analysis level), so that the result does not depend on how long late particles are tracked.

Re-running the nominal spill build with `USE_NU_TOF=0` does **not** fix the difference.

## Checks after the fix

- GENIE: `EvtVtx[3]` ≈ 1.9 µs in the varied sample.
- edep-sim: fraction of hits with Δt > 8 µs ≈ 0.05%, as in nominal.
- CAF: reco/true ≈ 0.65 in both; fraction of Fe interactions with no visible secondary ≈ 0.52 in both.

## How it was measured

- CAF efficiencies: match `rec.common.ixn.sandreco.truth` (index into `rec.mc.nu`) to the true interactions; split by `targetPDG`, true vertex, `E`, `nsec`.
- edep-sim hit times: ROOT macro in the `sim2x2_ndlar011.sif` container, loading `/opt/generators/libTG4Event/libTG4Event.so`. For each event, Δt = `hit.Start.T()` − `Primaries[0].Position.T()` over all `SegmentDetectors`.
- dk2nu content: uproot on `dk2nuTree`, branches `dk2nu/ancestor/ancestor.*` and `dk2nu/decay/decay.*`.

Related: [[Missing edepsim trajectories for primaries]], [[Flux systematics weights]].
