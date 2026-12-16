---
tags: [beam-monitoring, sand, flux, systematics, dk2nu, duneanafluxtools, htcondor]
date: 2026-12-04
---

# HornCurrent table vs dk2nu fluxes, and a SAND version of the table

Summary of the work of 2026-12-04, which follows [[HornCurrent reweight vs varied sample]].

The question was whether the HornCurrent weights in `duneanafluxtools/inputs/flux_variations_FD_and_PRISM_2023.root`, as caffluxweighter applies them, describe the varied flux sample `horn_current_neg` used in the SAND productions. If they do not, can we build a table that does?

To answer it, I compared the **fluxes** themselves, computed from the dk2nu files, with the table. GENIE, edep-sim and reconstruction play no part in this comparison. The result was a new, SAND-specific table.

How the weights are computed: [[Flux systematics weights]]. The event-level comparison and the equivalence test (μ fit, TOST): [[HornCurrent reweight vs varied sample]].

> [!summary] Main conclusions
> - The HornCurrent table **overestimates** the effect of ±1σ in SAND, by about 15–25 % for νμ at 2–8 GeV. In the flux, μ = 0.86 ± 0.02 for −1σ and 0.82 ± 0.02 for +1σ, where μ = 1 would mean the table is exact.
> - ~~The table is most likely built from the **HornCurrent293kAforPRISM** set~~ **Update 2026-12-16:** with the 0.25 GeV energy offset left free, the **300 kA** set describes the table better; the 293 kA match was produced by the offset. The x slices **are shifted by 0.5 m** (ND-LAr convention): confirmed. See [[HornCurrent weights - location tests and 0.25 GeV energy offset#7b. 293 kA and the 0.5 m x offset, with δE free|section 7b of the offset note]].
> - The event-level μ = 1.10 ± 0.17 agrees with the flux-level μ = 0.86 ± 0.02 within 1.4σ.
> - With the SAND table the event-level μ is 1.45 ± 0.22 in the FV and 1.23 ± 0.09 (reco) over the whole volume; see section 10.
> - The +1σ test shows that the SAND table is right also in the FV. The excess comes from the nominal flux, which fluctuated ~0.2 % up in the FV (272 dk2nu files reused), not from the weights.
> - I built a **SAND version of the table**: same file, with only `HornCurrent/ND_nu_<sp>_{4..7}` replaced. Each Δ is computed from the 300 kA ±1σ dk2nu files over the whole `volSAND`, mass-weighted, with x = 0 on the beam axis. caffluxweighter can use it without any code change.

---

## 1. Starting questions: ND-LAr slices and slices from −4 m

**The slices are defined for ND-LAr, while my events are in SAND. Is that a problem?**

FluxWeighter picks the slice as `4 + floor(|x|)`, where x is the vertex x in detector coordinates (m). The table does not know which detector the event is in. A SAND event at x gets the Δ that was computed for an ND-LAr position at the same x.

This is a problem in two ways:
- **Different distance from the target.** ND-LAr is at ~574 m, SAND at ~591 m. The same x corresponds to a slightly different off-axis angle, and the beam is not at the same height in the two detectors. At SAND the beam axis is ~0.7 m above the SAND centre.
- **Different x convention.** The ND-LAr centre is at x = −0.5 m, while in SAND x = 0 is the beam axis. If the table slices are centred on ND-LAr, they are shifted by 0.5 m with respect to the beam in SAND.

**Why do the slices start at −4?**

`OffAxisTAxis` has edges −4, −3, …, 36 m, so slice i covers [−4 + i, −3 + i).
- The table was built for DUNE-PRISM: ND-LAr moves off axis up to ~30+ m, and the range also covers a few metres on the other side of the axis.
- caffluxweighter uses |x|, so slice 4 is |x| in [0, 1) m and **slices 0–3 are never used**.
- In SAND only slices 4–7 are used, because the SAND box goes to |x| = 3.6 m.

## 2. What ±1σ means in kA

I read the `dkmeta/horncfg` byte of the dk2nu files. It is the horn current in kA modulo 256, signed for antineutrino mode.

| set | horn current |
|---|---|
| official nominal (`OfficialEngDesignSept2021`), used for our nominal | 300 kA |
| `HornCurrent_neg_1_sigma` (our varied sample) | 297 kA |
| `HornCurrent_pos_1_sigma` | 303 kA |
| `HornCurrent293kAforPRISM` nominal / neg / pos | 293 / 290 / 296 kA |
| other nominals | 285 and 280 kA |

So **1σ = 3 kA = 1 % of the nominal current**.

## 3. Flux computation from the dk2nu files

Script: `workspace/flux_level_check/flux_ratio_sand.py`, with subcommands `fill`, `merge` and `compare`.

**Neutrino energy and weight at a point.** This is a port of `bsim::calcEnuWgt`, the function GENIE's GNuMIFlux uses:
- E_ν = E\*/(γ(1 − β cos θ));
- w = (R²/4r²) · emrat², with R = 100 cm;
- a muon-polarisation correction for neutrinos from muon decay, which boosts with the muon decay momentum and then with the muon **production** momentum (`ppdxdz·pppz`, `ppdydz·pppz`, `pppz`)/`ppenergy`;
- × `nimpwt`, normalised to POT via `dkmeta/pots`.

**Validation.** On nominal files I compared with the stored `nuray` weights at the "LBNE NearDet" location (0, 0, 574 m): |dE/E| = 0 and |dw/w| ≤ 6e-5. The first version used the wrong muon momentum for the second boost and had dw/w up to 5.8.

The varied files are "light" dk2nu: `nuray` and `ancestor` are not filled (−999999), but the decay block is complete. They cannot be validated this way; the code is the same.

**Detector → beam coordinates.** From `GNuMIFlux.xml`, parameter set DUNEND:
- rotation of −0.101 rad about x;
- the detector point (0, 0.05387, 6.66) m maps to beam z = 562.1179 m;
- y_b = cos θ · dy + sin θ · dz, and z_b = −sin θ · dy + cos θ · dz + Z_REF.

**Geometry**, from `nd_hall_with_lar_tms_sand_stt1_v2026.03.06.gdml`:
- SAND centre at (0, −2.38473, 23.91) m;
- ND-LAr centre at (−0.5, −1.74, 6.66) m.

**Samples.** POT are summed over the files used.

| sample | dk2nu files | path |
|---|---|---|
| nominal 300 kA | 272 (2.72e8 POT) | `/storage/gpfs_data/neutrino/SAND/LBNF-DK2NU-FILES/v3r5p9/OfficialEngDesignSept2021/neutrino/flux/` |
| −1σ (297 kA) | 1010 (1.01e9 POT) | `.../pweather_bfUncert2022_g4lbnf_v3r5p9_QGSP_BERT_OEDS21_HornCurrent_neg_1_sigma_neutrino/` |
| +1σ (303 kA) | 1009 (1.009e9 POT) | `..._HornCurrent_pos_1_sigma_neutrino/` |

The pweather datasets are in `/storage/gpfs_data/neutrino/pweather_bfUncert2022_g4lbnf_v3r5p9_QGSP_BERT_OEDS21/datasets/`.

**Statistics used throughout.** For each energy bin, R = (varied/POT_v)/(nominal/POT_n) is compared with the table prediction P = 1 + σΔ.

I fit the model 1 + μ(P − 1), so the fitted μ says how much of the predicted effect is actually there:
- μ = 1: the table is exact;
- μ = 0: there is no effect.

The fit gives:
- μ̂ = Σ(xy/e²)/Σ(x²/e²), with x = P − 1 and y = R − 1;
- σ_μ = 1/√Σ(x²/e²).

Here e is the error on R in each bin. δ90 = |μ̂ − 1| + 1.645 σ_μ is the equivalence margin at 90 % (TOST).

> [!warning] χ² values are too large
> The table itself has ~0.3 % noise per bin, which is not included in the errors, so the χ² are inflated. Compare μ values; do not read χ² probabilities literally.

## 4. Test (a): ND-LAr plane, the table's own bins

**Question.** Where the table is defined, are the varied fluxes equal to the table?

**Method.** I computed the flux at the ND-LAr plane (beam z = 574 m), in each 1 m slice of the table:
- x uniform in the slice, y uniform in ±1.5 m;
- the flux is histogrammed in the table's own energy bins.

This compares R bin by bin with 1 + σΔ.

**Results** (νμ, 2–8 GeV, x convention of the table with no offset):

| slices 4–6 combined | μ |
|---|---|
| −1σ (297 kA) | **0.885 ± 0.014** |
| +1σ (303 kA) | **0.844 ± 0.015** |

Per slice (−1σ), μ is 0.83 in slice 4, 0.92 in slice 5 and 0.95 in slice 6. Slices 1–3 (the negative-x side) give μ ≈ 0.75–0.78.

The antineutrino and νe contributions are too small to say anything (σ_μ ≈ 0.25–0.5).

**Important observation.** In the 3.5–5 GeV band:
- the **flux** effect is symmetric in x around x = 0;
- the **table** is symmetric around x = −0.5 m and more peaked on axis: Δ = 0.0457 in slice 3 against ~0.033 in the flux.

![[2026-12-04_testA_ndplane_numu_slice4_neg.png]]

## 5. Test (b): SAND volume, table applied as caffluxweighter does

**Question.** Applied the way caffluxweighter applies it, does the table reproduce the varied flux in SAND?

**Method.**
- Points are uniform in the SAND fiducial cylinder (|x| < 1.69 m, r < 2 m).
- Each point gets the prediction from slice `4 + floor(|x|)`, labelled "pred=|x|". As a variant, "pred=r" picks the slice from the distance to the beam axis.
- R and the prediction are averaged over the volume.

**Results** (νμ, all SAND, 2–8 GeV):

| | ratio of totals | μ (pred=\|x\|) | μ (pred=r) |
|---|---|---|---|
| −1σ | 0.990 | **0.862 ± 0.023** | 0.936 ± 0.025 |
| +1σ | 1.009 | **0.819 ± 0.024** | 0.887 ± 0.026 |

- In SAND **the table predicts about 15–20 % more effect than the true flux variation.**
- The +1σ effect is ~5 % smaller than the −1σ effect. That is a small non-linearity, which the table cannot represent because it uses w = 1 ± Δ.

![[2026-12-04_testB_sand_flux_ratio_numu_all.png]]

Results are in `workspace/flux_level_check/results_20261204_1306/`, in the files `compare_A_neg.txt`, `compare_D_pos.txt`, `plots_A_neg/` and `plots_D_pos/`.

## 6. Offset test: are the table slices shifted by 0.5 m?

**Hypothesis.** The table was made with slices in ND-LAr coordinates, shifted by 0.5 m with respect to the beam axis.

**Method.**
- The flux at the ND-LAr plane is filled in fine bins: x in 0.25 m bins from −5 to 6 m, |y| in 0.25 m bins up to 1.5 m, and E on the union of the table edges.
- Afterwards, table slice i is rebuilt as x in [−4 + i + s, −3 + i + s) for s from −1 to 1 m in steps of 0.25.
- This is repeated for |y| windows of 0.25, 0.5, 1.0 and 1.5 m.

Code: `offset_test/offset_fill.py` and `offset_analysis.py`. Results: `offset_test/results_20261204_1335/`.

**Results at 300 kA.**
- At fixed |y| window, the best χ² is at **s = +0.5 m**.
- The mean μ hardly changes with s: about 0.83 (−1σ) and 0.79 (+1σ) at s = 0.5 with |y| < 1.5 m.
- The flux never reaches the table's on-axis peak of 0.046.

So the offset explains the asymmetry, but not the size of the effect.

> [!note] Do not choose the best window across different |y| windows
> A narrow window has larger errors and therefore a smaller χ². Only compare χ² values computed with the same |y| window.

![[2026-12-04_offset_profile_numu_300kA_neg.png]]

## 7. Test with the 293 kA set

I repeated the offset test with `HornCurrent293kAforPRISM_nominal`, `_neg_1_sigma` and `_pos_1_sigma`. Code and results are in `test_293kA/`, results in `test_293kA/results_20261204_1420/`.

| s = +0.5 m | μ (−1σ) | μ (+1σ) |
|---|---|---|
| \|y\| < 1.5 m | 0.920 | 0.872 |
| \|y\| < 0.25 m | **0.951** | **0.894** |

With the 293 kA set and the 0.5 m shift, the table follows the flux slice by slice. The exception is the central slice: 0.045 in the table against 0.037–0.040 in the flux.

**Interpretation, to be confirmed with the authors.** The table was probably built from the 293 kA set, with slices in ND-LAr coordinates shifted by 0.5 m. At 300 kA the real effect of ±3 kA is ~10 % smaller, so in SAND the table overestimates it by ~15 %.

> [!warning] Superseded (2026-12-16)
> This test assumed no energy offset. With the ~0.22 GeV offset of h left free, the 300 kA set fits the shape better than the 293 kA set (Δχ² ≈ 90–150 over 170 dof), and the 0.5 m x offset is confirmed. The "overestimate by ~15 %" was the energy offset. See [[HornCurrent weights - location tests and 0.25 GeV energy offset#7. Two open points checked: the SAND table, and 293 kA / 0.5 m (2026-12-16)|section 7 of the offset note]].

![[2026-12-04_offset_profile_numu_293kA_neg.png]]

## 8. Why the event-level μ (1.10 ± 0.17) differs from the flux-level μ (0.86 ± 0.02)

- The two agree within **1.4σ**: (1.10 − 0.86)/√(0.17² + 0.02²). Event statistics dominate, with ~1 % per bin against ~0.1 % for the flux.
- **Hypothesis "the productions used a different subset of flux files": excluded.** I checked the GENIE logs in `beam_monitoring/data/log_beam_monitoring/{nominal,horn_current_neg}/run-genie/.../LOGS/`:
  - Each `gevgen_fnal` job uses **one** dk2nu file, of 1e6 POT, to generate 7.5e15 POT, so the entries are reused many times.
  - The nominal used 288 dk2nu files: 152 three times and 136 four times. Of these, 16 (`_00271` and onwards) are no longer in the folder.
  - `horn_current_neg` used 1000 distinct files, all present.
  - With this many files, which ones were used makes no difference to the flux at the 0.1 % level.
- The event-level fit also involves the event selection and reconstruction, which smear energy across bins, so it is not directly the same quantity.

## 9. SAND version of the HornCurrent table

**Idea.** Build a file with the same structure as `flux_variations_FD_and_PRISM_2023.root`, where the HornCurrent ND tables come from the flux **in SAND** at 300 kA, with slices centred on the beam axis (x = 0). caffluxweighter uses it unchanged.

### Choices

- **Δ = (R₊ − R₋)/2**, the mean of the two directions.
  - R₊ = Φ(303 kA)/Φ(300 kA) and R₋ = Φ(297 kA)/Φ(300 kA).
  - The table holds a single Δ, and caffluxweighter gives 1 + Δ at +1σ and 1 − Δ at −1σ. The mean is the best linear approximation.
  - Alternatives: Δ = R₊ − 1 reproduces +1σ exactly; Δ = 1 − R₋ reproduces our varied sample (−1σ) exactly.
  - Since R₊ − 1 and 1 − R₋ differ by ~5 %, the mean reproduces −1σ to within ~2.5 % of the effect. That gives μ ≈ 1.03 instead of 1 in a closure test, which is invisible with the event statistics (±0.17).
- **Only HornCurrent.** Each uncertainty must be computed from **its own** ±1σ dk2nu files, not always from HornCurrent_neg. I compared the table with the pweather folders:
  - 42 of the 45 focusing parameters have ±1σ folders. DecayPipeTiltX/Y correspond to the folders `DecayPipeTiltX_DSOA` / `DecayPipeTiltY_DSOA`.
  - In the table but with no folder: TargetDensity, TargetUpstreamDegredation and HornBDisplaceLongitudinalZ.
  - In pweather but not in the table: BaffletScrapingInX/Y and HornBEccentricityXInducedBField.
  - Hadron production (PCA) needs a different method.
  - Extending the table to all parameters means ~84 000 dk2nu files. The code takes the parameter as input, so this can be done later.
- **Energy binning: the original one.** FluxWeighter requires every focusing parameter to have the same energy binning in each slice, and otherwise throws "differing energy binning" (`duneanafluxtools/src/duneanafluxtools/FluxWeighter.cxx`, ~lines 180–200). We cannot choose our own bins.
- **Region: the whole `volSAND`, mass-weighted.** The productions generate in the whole `volSAND` (`gevgen_fnal ... -t volSAND`), and the fiducial cut must remain a downstream choice.
  - GENIE generates events in proportion to flux × density, so Δ in each |x| slice is the flux ratio averaged with the **mass density as weight**.
  - The density map ρ(|x|, r) comes from the gdml with TGeo (`FindNode`), averaged over azimuth. Points outside `volSAND` count 0.
  - The map is as expected: tracker ~0.2 g/cm³, ECAL barrel ~5–5.7 g/cm³ at r ≈ 2.0–2.3 m, yoke 7.87 g/cm³ at r ≈ 2.9–3.3 m, endcaps at |x| ≈ 1.75–3 m.
  - Above |x| = 3 m there is only air, so slice 7 is irrelevant.
- **Caveat.** The new table is built from the same dk2nu files as the varied sample. The event-level comparison with the new table is therefore a **closure test**: it checks reconstruction, selection and event statistics, and μ should come out ≈ 1. It is no longer an independent test of the table; that was done at flux level, above.

### Code

All in `workspace/flux_level_check/sand_table/`; see `README.txt` there.

- `sand_fill.py` (HTCondor job, one list of dk2nu files):
  - for each decay, one point per |x| stripe (0–1, 1–2, 2–3, 3–3.6 m), with a random sign of x;
  - y and z uniform in ±3.4 m around the SAND axis;
  - histograms of Σw and Σw² in |x| (0.25 m), r from the SAND axis (0.1 m) and E (union of the original table edges in slices 4–7).
- `build_table.py`, run in the container with PyROOT:
  - merges the parts and computes the density map, cached in `density_map.npz`;
  - copies the original file and **overwrites only** `FluxParameters/Focussing/HornCurrent/ND_nu_{numu,numubar,nue,nuebar}/ND_nu_<sp>_{4,5,6,7}`, using `kOverwrite` so the keys keep the same cycle;
  - sets the bin content to Δ and the bin error to the statistical error on Δ;
  - reopens the file and checks it;
  - writes `delta_table.txt`, `region_check.txt` and `delta_<flavour>.png`.
- `make_jobs.sh`, `job_sand_fill.sh`, `submit_sand_table.sub.template` and `finish.sh`:
  - 230 jobs of 10 files each (28 nominal, 101 neg, 101 pos), ~1.5 minutes per job;
  - the logs are written directly to GPFS;
  - `finish.sh [WEIGHTING=mass] [DELTA=mean] [RMIN=0] [RMAX=3.4]` builds variants from the same parts, with no rerun.

Run: `results_20261204_1611/`. Table: `results_20261204_1611/table_mass_r0-3.4_mean/flux_variations_FD_and_PRISM_2023_SAND.root`. I added the `_SAND` suffix to the file name.

### Results

Flux-weighted Δ, 2–8 GeV:

| flavour | slice (\|x\|) | original | R₊ − 1 | 1 − R₋ | **new** |
|---|---|---|---|---|---|
| νμ | 4 (0–1 m) | 0.0125 | 0.0094 | 0.0097 | **0.0096** |
| νμ | 5 (1–2 m) | 0.0119 | 0.0086 | 0.0100 | **0.0093** |
| νμ | 6 (2–3 m) | 0.0108 | 0.0081 | 0.0101 | **0.0091** |
| νμ | 7 (3–4 m) | 0.0097 | 0.0086 | 0.0090 | **0.0088** |
| ν̄μ | 4–7 | −0.001 | | | −0.0003 … −0.0025 (σ ≈ 0.0005–0.0008) |
| νe | 4–7 | 0.002 | | | 0.001 … 0.004 (σ ≈ 0.002) |
| ν̄e | 4–7 | −0.001 … −0.003 | | | −0.002 … −0.006 (σ ≈ 0.002) |

For νμ the new Δ is ~20–25 % smaller than the original in slices 4–5 and ~10 % smaller in slices 6–7. This is consistent with tests (a), (b) and the 293 kA test.

**Does a downstream fiducial cut change the weights?** `region_check.txt` gives the mass-weighted Δ (2–8 GeV) by region:

| νμ slice | r < 2 m (inside the ECAL) | 2–3.4 m (ECAL + yoke) | whole |
|---|---|---|---|
| 4 | 0.0096 ± 0.0003 | 0.0096 ± 0.0003 | 0.0096 ± 0.0002 |
| 5 | 0.0092 ± 0.0004 | 0.0094 ± 0.0003 | 0.0093 ± 0.0002 |
| 6 | 0.0099 ± 0.0003 | 0.0087 ± 0.0002 | 0.0091 ± 0.0002 |
| 7 | 0.0083 ± 0.0003 | 0.0091 ± 0.0002 | 0.0088 ± 0.0002 |

The inner and outer regions agree in slices 4–5. In slices 6–7 they differ by ~0.001, which is ~10 % of the effect. For the other flavours the regions are compatible within errors. A fiducial cut chosen downstream therefore moves the νμ weights by at most ~10 % of the effect, and only at |x| > 2 m.

![[2026-12-04_sand_table_delta_numu.png]]
![[2026-12-04_sand_table_delta_numubar.png]]
![[2026-12-04_sand_table_delta_nue.png]]
![[2026-12-04_sand_table_delta_nuebar.png]]

### Exactly what differs from the original file

I checked this with an object-by-object comparison (uproot) of the original against `..._SAND.root`:
- 38 562 objects in both files; none present in only one of them; no cycle or class changed.
- **Exactly 16 histograms have different content**: `HornCurrent/ND_nu_{numu,numubar,nue,nuebar}/ND_nu_<sp>_{4,5,6,7}`.
- Their binning is identical to the original. Under- and overflow stay 0.
- Their errors: the original has 0, the new one has the statistical error on Δ. caffluxweighter only reads the content.
- Everything else is identical:
  - 29 144 TH1D, 7 896 TH1F, 381 TAxis and 1 125 directories;
  - in particular the other slices, ND_nubar, the 280 kA spec run, FD, the other 44 focusing parameters and hadron production.

For SAND FHC events, therefore, **only the HornCurrent weight changes**.

### How to use it

FluxWeighter has the file name **hard-coded** (`duneanafluxtools/src/duneanafluxtools/FluxWeighter.cxx`, lines 26–28):
`$duneanafluxtools_ROOT/share/duneanafluxtools/inputs/flux_variations_FD_and_PRISM_2023.root`.

The `_SAND` copy must be placed there with the original name, for example with a link:

```bash
mkdir -p <dir>/share/duneanafluxtools/inputs
ln -s /storage/gpfs_data/neutrino/users/gsantoni/ND_Production_main/workspace/flux_level_check/sand_table/results_20261204_1611/table_mass_r0-3.4_mean/flux_variations_FD_and_PRISM_2023_SAND.root \
      <dir>/share/duneanafluxtools/inputs/flux_variations_FD_and_PRISM_2023.root
export duneanafluxtools_ROOT=<dir>
caffluxweighter input.root output.root
```

## 10. Event-level μ with the SAND table

I reran caffluxweighter on the nominal CAFs with the SAND table and redid the event-level comparison with `horn_current_neg`. Selection: νμ CC in the SAND FV. Fit: R − 1 = μ (P − 1). This was meant as a closure test, with μ ≈ 1 expected (see the caveat in section 9).

| variable | range | μ (total + shape) | (μ − 1)/σ | μ (shape only) |
|---|---|---|---|---|
| reco Eν | 2–8 GeV | 1.449 ± 0.217 (χ² 7.8/14) | 2.07 | 1.582 ± 0.336 |
| reco Eν | 4–6 GeV | 1.613 ± 0.309 | 1.99 | 2.74 ± 1.70 |
| reco Eν | 0–20 GeV | 1.465 ± 0.214 | 2.18 | 1.510 ± 0.286 |
| true Eν | 2–8 GeV | 1.407 ± 0.216 (χ² 11.8/14) | 1.89 | 1.433 ± 0.333 |

- The effect itself is clearly seen. In true Eν 2–8 GeV: χ²(no effect) = 54.3/15, χ²(−1σ reweight) = 15.4/15. Event ratio after POT scaling 0.989.
- With the original table the result was μ = 1.10 ± 0.17. The SAND Δ is ~25–30 % smaller in slices 4–5 (0.0096 vs 0.0125), so the same data give a μ larger by about that factor. 1.10 × 1.3 ≈ 1.43, as observed.
- In words: at flux level, over the whole volSAND, the SAND table is right (it is built that way). At event level, in the FV, the varied sample moves more than the weights predict, by ~40 %, at ~2σ.

### Where the excess comes from (GENIE-level checks)

Done in `sand_table/genie_check/`:
- GENIE events vs flux, `results_20261204_1839/`;
- per region, `results_regions_20261205_1754/`.

All at true Eν 2–8 GeV, νμ.

- **GENIE follows the flux.** Over the whole volSAND, events vs the flux of the same dk2nu files give μ = 0.937 ± 0.052. A split into 10 groups gives a spread of 0.138 against a quoted error of 0.148, so the event errors are right.
- **Flux statistical noise.** The nominal reuses 288 dk2nu files 3–4 times (per-bin flux noise 0.2–1.6 % in the FV, 0.1–0.7 % over the whole volume; see below), while the varied sample uses 1000 files. This noise is frozen in the events and is not in the CAF fit error. Including it scales the error by ×1.13, so μ = 1.45 ± 0.25, about 1.8σ from 1.
- **The −1σ effect in the FV is larger than the table.** Flux-weighted 1 − R₋ compared with the table Δ:

| region | 1 − R₋ | table | ratio |
|---|---|---|---|
| inner (\|x\| < 1.69 m, r < 2 m) | 0.0114 | 0.0095 | 1.20 |
| inner + ECAL (r < 2.3 m) | 0.0102 | 0.0095 | 1.08 |
| all volSAND | 0.0090 | 0.0093 | 0.97 |

- GENIE-level μ in the same regions, for events vs table, events vs their own flux, and flux vs table:
  - inner: 1.11 ± 0.38, 0.87 ± 0.29, 1.24 ± 0.07;
  - inner + ECAL: 1.21 ± 0.15, 1.01 ± 0.13, 1.08 ± 0.07;
  - all: 0.99 ± 0.06, 0.95 ± 0.06, 1.02 ± 0.03.

**Reading.** μ ≈ 1.45 is the product of three things:
1. the table underestimating the −1σ effect in the FV, by ~8–20 %;
2. the flux noise, which is not in the CAF error;
3. a ~1.5σ fluctuation of the events.

The weights are not wrong by 45 %.

### Why the table underestimates in the FV: candidate causes

1. **Geometry.** The table is binned only in |x|. In SAND the beam axis is at x = 0, but **~0.7 m above the SAND centre** (y_beam ≈ −1.69 m against y_SAND = −2.385 m at z = 23.91 m; the beam goes down by 0.101 rad). Within a 1 m slice in |x|, the distance from the beam in y ranges from 2.7 m (top of SAND) to 4.1 m (bottom). The table averages over this, weighted by mass, so it is dominated by the yoke, far from the axis. The FV is closer to the axis. The 0.7 m offset itself is included in the table (the flux is computed point by point), but the |x| variable cannot follow the y dependence, and the FV/whole-volume difference would come from there.
   - **Against:** in `region_check.txt` the **mean** Δ does not depend on r in slices 4–5 (0.0096 both inside and outside r = 2 m). The excess appears only in 1 − R₋.
2. **±1σ asymmetry.** The table uses the mean (R₊ − R₋)/2, while the varied sample is −1σ. If 1 − R₋ > R₊ − 1 in the FV, the mean underestimates −1σ there.
3. **Noise of the nominal dk2nu files** (288 files, reused). It enters 1 − R₋ with the opposite sign to R₊ − 1 and cancels in the mean.

The +1σ region flux (`results_regions_pos_20261207_1246/`, `asym_fv.py`) separates these:
- mean > table in the FV → cause 1;
- mean ≈ table with a significant asymmetry → cause 2;
- an asymmetry of the size of the nominal noise → cause 3.

**Possible fixes:**
- a table built for the FV (`RMAX=2.3 ./finish.sh`, no new jobs);
- a table in the distance from the beam axis, ρ = √(x² + (y − y_beam(z))²), with ρ passed by `CAFInterface` instead of `nu.vtx.x`. This would make the weights independent of the FV choice.

### Result of the +1σ test: the table is right, the nominal fluctuated

R₊ = Φ(303 kA)/Φ(300 kA) and R₋ = Φ(297 kA)/Φ(300 kA), in the same region, mass-weighted and per POT. Each flux comes from a finite number of decays, so it carries its own statistical fluctuation: Φ_nom → Φ_nom (1 + ε_n) from 272 files, Φ₋ → Φ₋ (1 + ε₋) from 1000 files, Φ₊ → Φ₊ (1 + ε₊) from 1009 files. The three sets of files are independent. To first order:

- R₊ − 1 ≈ Δ + ε₊ − ε_n
- 1 − R₋ ≈ Δ − ε₋ + ε_n
- mean (R₊ − R₋)/2 ≈ Δ + (ε₊ − ε₋)/2: the nominal noise **cancels**
- asymmetry (1 − R₋) − (R₊ − 1) ≈ 2ε_n − ε₊ − ε₋ (+ any true asymmetry): the nominal noise **counts twice**

`results_regions_pos_20261207_1246/asym_fv.txt` (νμ, 2–8 GeV, flux-weighted, each dk2nu file once):

| FV | R₊ − 1 | 1 − R₋ | mean | table | asymmetry | nominal split-half χ² |
|---|---|---|---|---|---|---|
| inner (r < 2 m) | 0.0077 ± 0.0009 | 0.0114 ± 0.0009 | **0.0095 ± 0.0003** | 0.0095 | 0.0037 ± 0.0016 | 22.3/23 |
| inner + ECAL (r < 2.3 m) | 0.0091 ± 0.0009 | 0.0103 ± 0.0009 | **0.0097 ± 0.0003** | 0.0095 | 0.0012 ± 0.0017 | 28.9/23 |
| all volSAND | 0.0092 ± 0.0004 | 0.0091 ± 0.0004 | 0.0091 ± 0.0001 | 0.0093 | −0.0001 ± 0.0007 | 15.9/23 |

- **Cause 1 (geometry) is excluded.** In the FV the mean equals the table. The true horn-current effect is not larger near the axis, so a table in ρ or in (x, y) would not change anything relevant.
- **Cause 3 (nominal noise) dominates.** In the inner FV, 1 − R₋ is above the table by +0.0019 and R₊ − 1 below it by −0.0018, with the mean exactly on the table. This is the signature of ε_n ≈ **+0.0019**: the nominal flux in the FV is ~0.2 % **higher** than the true one. A denominator that is too high lowers both ratios, so the −1σ effect looks larger and the +1σ effect smaller. The asymmetry is 2.3σ in the inner FV and 0.7σ in inner + ECAL, compatible with the estimated noise (σ(ε_n) ≈ 0.0008 in the inner FV).
- **Cause 2 (true asymmetry): no evidence.** Over the whole volume, where the statistics are best, the asymmetry is −0.0001 ± 0.0007.
- **The error model works.** The split-half χ² (even vs odd nominal files) is compatible with ndf in every region, so √(Σw²) describes the real file-to-file fluctuation.

**Why ε_n is larger in the FV than over the whole volume.** Every decay contributes to every point of SAND, with a weight that depends on the angle between the parent and the point, and hence on Eν. A small region is dominated by the subset of parents with the right kinematics to send 2–8 GeV neutrinos there; if those parents happen to be over-represented in the 272 nominal files, the FV flux fluctuates up. Over the whole volume many such subsets are summed and their fluctuations average out. ε_n(FV) and ε_n(all) are correlated but not equal: the same nominal can be right over all SAND and 0.2 % high in the FV.

**Consequence for μ.** The nominal GENIE events carry the same ε_n (~0.2 % more events in the FV). The varied/nominal event ratio is lowered by it, while the reweighted/nominal ratio is not (same events). So the −1σ effect looks ~15–20 % larger than it is (0.0019/0.0095), which pushes μ above 1; the rest of 1.45 is event statistics. The weights are right; the test is limited by the nominal sample (few dk2nu files, reused).

### Flux statistical noise per region

Per-bin relative error √(Σ m² W2)/Σ m W, νμ, 2–8 GeV, each dk2nu file counted as many times (m) as the production uses it. The m copies are identical, so the variance goes with m², not m: the effective statistics is the number of distinct decays.

| sample | distinct files / jobs | region | per-bin error | median | 2–8 GeV integral |
|---|---|---|---|---|---|
| nominal | 272 / 951 | all volSAND | 0.08–0.67 % | 0.33 % | 0.034 % |
| nominal | 272 / 951 | FV r < 2.3 m | 0.19–1.63 % | 0.82 % | 0.079 % |
| −1σ | 1000 / 1000 | all volSAND | 0.04–0.35 % | 0.17 % | 0.018 % |
| −1σ | 1000 / 1000 | FV r < 2.3 m | 0.10–0.84 % | 0.43 % | 0.041 % |

(272 and not 288 distinct nominal files: 16 no longer exist.) Per bin, the nominal noise in the FV (~0.8 %) is of the same order as the effect (Δ ≈ 1 %). The estimate is probably slightly larger than the real production noise, since my position sampling adds its own noise.

### Whole volSAND at CAF level

Same comparison with the SAND table, no cut on the vertex volume (`workspace/systematics_SANDwgts/numuCC_volSAND/`). POT: nominal 7.275e18, varied 7.128e18.

**Reco** (νμ CC selection with exactly one reconstructed primary muon, no volume cut): varied/nominal after POT scaling 0.991.

| variable | range | μ (total + shape) | (μ − 1)/σ | μ (shape only) |
|---|---|---|---|---|
| reco Eν | 2–8 GeV | 1.232 ± 0.086 (χ² 19.1/14) | 2.71 | 1.348 ± 0.140 |
| reco Eν | 4–6 GeV | 1.331 ± 0.122 | 2.72 | 0.54 ± 1.09 |
| reco Eν | 0–20 GeV | 1.227 ± 0.084 (χ² 70.4/49) | 2.71 | 1.295 ± 0.117 |

- χ²(no effect) = 226/15, χ²(−1σ reweight) = 26.4/15 in reco Eν 2–8 GeV. Reco vertex x and z, muon momentum and energy: H1 χ² ≈ ndf.
- From 1.45 ± 0.22 (FV) to 1.23 ± 0.09: lower and 2.5× more precise, still above 1.
- This sample is not the GENIE "all" region (μ = 0.99 ± 0.05): it is weighted by the muon reconstruction efficiency. Its μ is close to the GENIE inner + ECAL value (1.21 ± 0.15), where ε_n > 0. The CAF error does not include the flux noise (×1.13–1.20).

**True ("TRUE (matched)")**: **not usable as it stands.**
- varied/nominal after POT scaling = **1.121** (raw 3.94M / 3.58M), while the −1σ should remove ~1 %; the GENIE-level ratio for νμ CC in the whole volume is 0.992;
- shape-only χ² of the true vertex z is 12 618/78, which the flux cannot produce;
- hence μ = −6.4 ± 0.07 (shape only 1.21 ± 0.11 with χ² 59/13).
The two samples do not contain the same set of "matched" true interactions over the whole volume. To be understood before using the whole-volume true level.

### How to make the event-level test more precise

Two things are needed, and they must go together.

**1. More distinct dk2nu files for the nominal.**
- The nominal flux noise scales as 1/√(number of **distinct** files). How many times each file is reused does not matter.
- From 272 to 1000 files it roughly halves: in the FV, per bin, from ~0.8 % to ~0.43 %, as in the varied sample.
- Practical limits:
  - The official folder at CNAF (`LBNF-DK2NU-FILES/v3r5p9/OfficialEngDesignSept2021/neutrino/flux`) holds only **343** dk2nu files. More files of the same official set must be fetched (e.g. from FNAL) to reach ~1000.
  - The pweather dataset has no 300 kA nominal: only the 280, 285 and 293 kA "forPRISM" nominals, which are not suitable.
  - If the nominal comes from the official (full) files and the varied from the pweather (light) ones, the vertex-time problem remains ([[Light dk2nu flux files and the GENIE vertex time]]). Fix it in the new production, otherwise nominal and varied are not comparable outside the FV.

**2. More events.**
- The event error scales as 1/√N. In the FV there are ~300k selected νμ CC events and σ(μ) ≈ 0.22: ×4 events → σ ≈ 0.11, ×16 → σ ≈ 0.055.
- More events alone are not enough: generating more events from the same dk2nu files leaves the (frozen) flux noise unchanged, so the error stops decreasing at some point.

Per-bin noise today:

| region | events | flux (nominal + varied) |
|---|---|---|
| FV (inner + ECAL) | 0.6–2.7 % | 0.2–1.8 % |
| all volSAND | 0.2–0.8 % | 0.1–0.75 % |

- In the FV the events still dominate, so the first gain comes from more events.
- Over the whole volume the two are already comparable, and more events without more files would help little.
- Rule of thumb: if the events are multiplied by k, multiply the distinct dk2nu files by about k too.

**3. Without re-simulating:** include the flux noise in the CAF fit, either with the per-bin variance already computed here or, more rigorously, with a bootstrap per dk2nu file. The error becomes honest (~0.25 instead of 0.22 in the FV), and the equivalence test no longer charges the weights with an effect that comes from the nominal.

## 11. Practical notes (HTCondor at CNAF)

- Run `module load htc` before `condor_submit`. It sets the schedd and `CONDOR_SHARE=neutrino`; without it you get "AssignAccountingGroup not met".
- Container: `workspace/containers/sand-dev-cpu_latest.sif`, which has Python 3.9, numpy 1.23, ROOT 6.36 and matplotlib, but no uproot.
  - uproot and numpy 2 are installed in `flux_level_check/pylib/` (with `pip --target`) and used via `PYTHONPATH`.
  - For PyROOT, use `PYTHONPATH=/opt/root/lib` instead of `pylib`: numpy 2 does not work with the container's ROOT.
- Output files with absolute GPFS paths are not transferred back by condor, so the jobs write their logs directly to GPFS (`exec > ...`).
- Each run generates its own `.sub` from a template with `sed` (`@RESULTS@`). Submit the generated file, not the template.

## 12. On-axis point, slice average and current scan with all nominal files (2026-12-12/14)

**Why.** Between 2026-12-07 and 12-10 the official nominal folder grew from 272 to **1007** dk2nu files (735 added). The 300 kA nominal is now as large as the ±1σ samples, so the nominal noise $\varepsilon_n$ (section 10) is about halved. I redid the comparison of the **original** table with the flux at the ND-LAr plane, with:
- the +1σ sample next to the −1σ one;
- the 293 kA set;
- a scan over all available horn currents;
- an average over the slice instead of one point.

The error formulas used here are derived in [[About statistical error propagation]].

### Setup

Code in `beam_monitoring/flux-files-studies/`:

| script | what it does | output |
|---|---|---|
| `hc_reweight_check.py` | flux at one point for nominal and −1σ, plus nominal × (1 − h) | `hc_spectra_allfiles.pkl` |
| `hc_run_sample.py` | same, for any other dk2nu folder | `hc_spectra_<label>.pkl` |
| `hc_compare_pm.py [weights] [OEDS21\|293kA]` | ±1σ shifts vs h, χ² | `plots/HornCurrent-shift-pm1sigma*.png` |
| `hc_current_scan.py` | flux vs horn current, quadratic fit per bin, h vs slope | `plots/HornCurrent-current-scan.png` |
| `hc_slice_check.py` + `run_slice.sh` | flux on a 13-point grid (one decay feeds all points) | `hc_slice_{nom,neg,pos}.pkl` |
| `hc_slice_compare.py` | on-axis point vs strip vs slice average | `plots/HornCurrent-slice-average.png` |
| `hc_reweight_plot_pm.py` | νμ: varied vs nominal × (1 ± h), with a difference panel | `plots/nominal-varied-weighted-HornCurrent-pm1sigma-numu.png` |

**Flux at a point.**
- `loc_weight` is the vectorised port of `bsim::calcEnuWgt` (R = 100 cm), with the muon-polarisation correction using the muon **production** momentum (`ppdxdz·pppz`, …). It is the same physics as the validated `flux_ratio_sand.py` (section 3), but this copy was not re-validated against `nuray`.
- Each entry has weight × `nimpwt`, and the flux is normalised to POT summed from `dkmeta/pots`.
- Energy histograms have 0.25 GeV bins over 0–20 GeV, rebinned afterwards to the table edges.

**Position.**
- All points are at z = 574 m in **beam coordinates** (the "LBNE NearDet" point of dkmeta), with no detector rotation.
- On-axis point: (0, 0).
- Grid: x = 0.125, 0.375, 0.625, 0.875 m (centres of four 0.25 m cells covering [0, 1) m = table slice 4) and y = 0.25, 0.75, 1.25 m (centres of three 0.5 m cells; y > 0 only, assuming the beam is symmetric in y). Equal cells, so the plain mean is the area average.
- **strip** = the four points at y = 0.25 m, i.e. 0 ≤ x < 1 m, |y| < 0.5 m.
- **slice** = all 12 points, i.e. 0 ≤ x < 1 m, |y| < 1.5 m (about the height of ND-LAr; my choice).

**Table:** original `flux_variations_FD_and_PRISM_2023.root`, `HornCurrent/ND_nu_<sp>/ND_nu_<sp>_4`, with x measured from the beam axis (no 0.5 m offset).

**Samples** (horn current from `dkmeta/horncfg`):

| current | sample | files | POT |
|---|---|---|---|
| 300 kA | official OEDS21 nominal | 1007 | 1.007e9 |
| 297 / 303 kA | pweather `HornCurrent_{neg,pos}_1_sigma` | 1010 / 1009 | 1.01e9 |
| 290 / 293 / 296 kA | pweather `HornCurrent293kAforPRISM_{neg_1_sigma,nominal,pos_1_sigma}` | 1000 each | 1.0e9 |
| 280 / 285 kA | pweather `HornCurrent{280,285}kAforPRISM_nominal` | 1010 / 1008 | 1.0e9 |

One 285 kA file has no `dkmetaTree` and was skipped: `..._HornCurrent285kAforPRISM_nominal_neutrino_00212.dk2nu.root`.

**Errors.** Statistical only, from $\sum w^2$:
- varied/nominal: independent samples (case A);
- nominal × (1 ± h) / nominal: no error, because the weight is constant inside each table bin in true energy (case B1);
- slice average: the mean of the per-point σ, an upper bound because all points share the same decays (case E).

The table has no usable errors (case H).

### Results: amplitude μ (νμ, 2–8 GeV)

Fit $R - 1 = \mu\,(\pm h)$ per sample, as in section 3. Statistical errors only:

| position | −1σ (297 kA) | +1σ (303 kA) |
|---|---|---|
| on-axis point | 0.912 ± 0.013 | 0.847 ± 0.014 |
| strip (\|y\| < 0.5 m) | 0.888 ± 0.013 | 0.826 ± 0.014 |
| **slice (\|y\| < 1.5 m)** | **0.857 ± 0.013** | **0.799 ± 0.014** |
| on-axis point, **293 kA set** (290 / 296 kA vs 293 kA) | **1.006 ± 0.014** | **0.947 ± 0.014** |

- **Consistent with 2026-12-04.** With 272 nominal files, test (a) gave μ = 0.83 in slice 4 and 0.885 / 0.844 for slices 4–6 combined. The 293 kA set with the 0.5 m shift gave 0.95 / 0.89. The 1007-file nominal changes nothing at the level of the errors.
- **The table effect is ~10–20% larger than the real effect at 300 kA**, and less so on axis. Averaging over a larger area lowers μ, because the off-axis points have a smaller effect than the table's slice-4 value.
- **The 293 kA set gives μ ≈ 1 in amplitude on axis**, which supports the hypothesis that the table was built from it (section 7). *(Superseded 2026-12-16: with the energy offset free the 300 kA set fits better; see the offset note, section 7b.)*

### Results: shape (χ², E < 10 GeV)

Shift per +1σ compared with h, χ² over 19 bins for νμ:

| | (+1σ − nom) | (nom − −1σ) | (+1σ − −1σ)/2 |
|---|---|---|---|
| 300 kA, on-axis | 1047 | 685 | 3376 |
| 293 kA, on-axis | 665 | 540 | 2316 |
| 300 kA, slice | 904 | 528 | 2797 |

ν̄μ, νe and ν̄e: (+1σ − −1σ)/2 gives 433/26, 139/26 and 95/31 (300 kA, on-axis). The shifts are at the per-mille level; only ν̄μ is clearly off.

νμ shift per σ in %, nom − (−1σ) [and (+1σ − −1σ)/2], 300 kA:

| E (GeV) | h | on-axis | strip | slice |
|---|---|---|---|---|
| 2.50–2.75 | 0.44 | 0.01 [−0.01] | 0.06 [0.00] | 0.11 [0.05] |
| 2.75–3.00 | 0.89 | 0.53 [0.48] | 0.53 [0.47] | 0.49 [0.44] |
| 3.00–3.25 | 1.29 | 0.82 [0.83] | 0.85 [0.87] | 0.92 [0.92] |
| 3.25–3.50 | 2.16 | 1.37 [1.24] | 1.42 [1.29] | 1.53 [1.40] |
| 3.50–3.75 | 2.97 | 2.12 [1.96] | 2.21 [2.11] | 2.33 [2.20] |
| 3.75–4.00 | 4.05 | 3.62 [3.50] | 3.55 [3.38] | 3.39 [3.23] |
| 4.00–4.50 | 4.53 | **5.37** [5.25] | 4.88 [4.77] | **4.31** [4.23] |
| 4.50–5.75 | 2.93 | 3.30 [3.53] | 3.38 [3.55] | 3.36 [3.50] |
| 5.75–8.50 | 0.44 | 0.76 [0.57] | 0.61 [0.59] | 0.60 [0.60] |

Errors are ~0.02–0.05 per entry.

- **Peak (4–4.5 GeV):** on axis the flux shift is above h (5.3–5.4% vs 4.5%). Averaging over the slice brings it just below (4.2–4.3%). The slice average is the closest to the table here.
- **Rising edge (2.75–3.75 GeV):** the flux is below h by 0.4–0.9 points everywhere, and the slice average barely helps. h rises ~0.15–0.2 GeV earlier than the real shift.
- **4.5–5.75 GeV:** the flux is above h by ~0.4–0.6 points, the same in every geometry.
- **Integrated (E < 20 GeV):** +0.55% (+1σ − nom) and +0.62% (nom − −1σ) per σ, against +0.77% from h.

![[2026-12-12_HornCurrent-shift-pm1sigma.png]]
*Shift per +1σ at the on-axis point, 300 kA set. Top: one-sided shifts; bottom: (+1σ − −1σ)/2. Black: table h.*

![[2026-12-12_HornCurrent-slice-average.png]]
*Top: (+1σ − −1σ)/(2 nom) for the on-axis point (grey), the strip (blue) and the slice (red). Bottom: one-sided shifts of the slice. Horizontal offsets inside a bin are only for readability.*

### Results: reweight test with ±1σ, and the residual decomposition

The plot below is the flux-level version of the event-level test: varied vs nominal × (1 ± h), on axis, νμ. The χ² are 685/19 (−1σ) and 1047/19 (+1σ), with residuals up to ~1% of the flux against errors of 0.06–0.15%.

The **residuals are mirror images** in the two columns. Decomposed as in [[About statistical error propagation#Reading the residuals of the reweight test with ±1σ]]:

| E (GeV) | h [%] | half-difference = slope − h [%] | half-sum = nominal noise + curvature [%] |
|---|---|---|---|
| 0.50–0.75 | −0.44 | +0.43 ± 0.03 | +0.01 ± 0.04 |
| 1.00–1.25 | +0.34 | −0.39 ± 0.03 | −0.07 ± 0.05 |
| 1.25–1.50 | −0.17 | +0.48 ± 0.03 | +0.12 ± 0.05 |
| 2.25–2.50 | −0.02 | −0.36 ± 0.03 | −0.03 ± 0.05 |
| 2.50–2.75 | +0.44 | −0.45 ± 0.03 | −0.03 ± 0.06 |
| 3.25–3.50 | +2.16 | −0.92 ± 0.04 | −0.13 ± 0.07 |
| 3.50–3.75 | +2.97 | −1.00 ± 0.05 | −0.16 ± 0.08 |
| 3.75–4.00 | +4.05 | −0.56 ± 0.06 | −0.13 ± 0.10 |
| 4.00–4.50 | +4.53 | +0.72 ± 0.06 | −0.12 ± 0.10 |
| 4.50–5.75 | +2.93 | +0.60 ± 0.07 | +0.23 ± 0.12 |
| χ² (19 bins) | | **3376** | **32** |

- **The whole disagreement is in the slope.** The table's per-σ shift differs from the true one. Neither the nominal (now 1007 files) nor non-linearity is responsible.
- **Below 2.5 GeV the half-difference alternates in sign bin by bin**, ±0.3–0.5%. That is the noise of the table itself (h zig-zags while the dk2nu shifts are smooth), consistent with the ~0.3% noise per bin of section 3.
- **The half-sum is small** (mean over 2–8 GeV −0.04 ± 0.02%) and slightly negative at 3.25–4.5 GeV (~−0.13%, ~1.5σ per bin). It hints at a small curvature, ~3–5% of the effect, the same order as the ±1σ asymmetry of section 5. μ(+1σ) < μ(−1σ) by ~0.06 is the same effect.

![[2026-12-14_nominal-varied-weighted-pm1sigma-numu.png]]
*νμ at SAND on-axis (z = 574 m), −1σ (left) and +1σ (right). Top: spectra; middle: varied/nominal (points) and 1 ± h (line); bottom: (varied − weighted)/nominal in %, MC statistical errors only.*

### Results: horn-current scan

Eight currents, from 280 to 303 kA. Per table bin, flux(I) is fitted with a quadratic: χ²/ndf = 131/95 (νμ), 133/130, 134/130, 142/155, so the quadratic describes the scan. From it, the slope per σ is $s(E; I_0) = 3\,\text{kA}\cdot\phi'(I_0)/\phi(I_0)$, compared with h for $I_0$ from 280 to 303 kA.

| νμ, E (GeV) | h | s at 285 kA | s at 293 kA | s at 300 kA (±0.02) |
|---|---|---|---|---|
| 3.25 | 2.16 | 1.80 | 1.49 | 1.25 |
| 3.50 | 2.97 | 3.15 | 2.53 | 2.07 |
| 3.75 | 4.05 | 4.64 | 3.96 | 3.48 |
| 4.00 | 4.53 | 6.01 | 5.65 | 5.35 |
| 4.50 | 2.93 | 2.56 | 3.03 | 3.35 |

- **No single current reproduces the shape of h at the on-axis point.** The χ² of h vs s(I₀) is minimal at the edge of the scan (280 kA for νμ, 4132/19; 303 kA for the other flavours).
- Lowering the current moves the shift peak down in energy, but sharpens it more than h. h looks like a **smeared** version of the slope. That fits a table averaged over an area (and, from section 6, centred 0.5 m off the beam), not over a point.

![[2026-12-12_HornCurrent-current-scan.png]]

### Conclusions

1. With a nominal of 1007 distinct files, the flux-level picture of 2026-12-04 is confirmed:
   - the original table overestimates the HornCurrent effect at 300 kA, by μ ≈ 0.86 (slice) to 0.91 (on axis) at −1σ, and 0.80–0.85 at +1σ;
   - the 293 kA set matches its amplitude.
2. **The shape differs from the real one** at the ~1% level of the flux: h rises earlier and has a lower peak and a lower tail. This is a mismatch in the slope, not nominal noise or non-linearity. Averaging over the slice fixes the peak but not the rising edge.
3. Below 2.5 GeV the table has its own noise, ±0.3–0.4% per bin, which the file does not document.
4. For the analysis, the SAND table (section 9), built from the 300 kA ±1σ files, remains the right choice. The original table's shape problems do not affect it.

### Open (this section)

- [ ] Redo the slice average with the exact error (per-decay mean before squaring, case E) instead of the upper bound.
- [ ] Slice average with the 0.5 m offset and the 293 kA set: does the rising edge match then?
- [ ] Re-validate `loc_weight` of `flux-files-studies/` against `nuray` on a few nominal files (same check as section 3).
- [ ] Quantify the curvature from the current scan (second derivative at 300 kA) and compare with the half-sum.

## Open points

- [ ] Ask the table authors (DUNE flux group, pweather files):
  - which dk2nu set the table was built from (293 or 300 kA);
  - the x convention (−0.5 m offset or not);
  - the z and y region used;
  - how Δ is defined (+1σ, mean, …).
- [x] Rerun caffluxweighter on the nominal CAFs with the SAND table and redo the event-level μ fit → μ = 1.45 ± 0.22 (section 10).
- [x] +1σ region flux: asymmetry vs nominal noise vs geometry → nominal noise (ε_n ≈ +0.2 % in the FV); the table is right (section 10).
- [ ] Include the nominal flux noise in the CAF μ fit (bootstrap per dk2nu file, or the per-bin variance).
- [ ] Future productions: nominal with distinct dk2nu files (no reuse), like the varied sample.
- [ ] Understand the whole-volume true-level anomaly (TRUE matched: +12 % normalisation, z shape).
- [ ] Get the exact `inSANDFV` definition and redo the FV comparison with it.
- [ ] ~~Table in ρ or per FV~~: not needed, the mean Δ in the FV equals the table (section 10).
- [ ] If needed, extend the SAND table to the other 42 focusing parameters, each with its own ±1σ files.
- [ ] Hadron production (PCA): different method, not done.

## Related

- [[HornCurrent weights - location tests and 0.25 GeV energy offset]] (2026-12-15/16: h is offset by ~0.25 GeV in energy)
- [[About statistical error propagation]]
- [[HornCurrent reweight vs varied sample]]
- [[Flux systematics weights]]
- [[Beam monitoring]]
- [[POT scan]]
