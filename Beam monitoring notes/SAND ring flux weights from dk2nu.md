---
tags: [beam-monitoring, sand, flux, systematics, horncurrent, dk2nu, weights]
date: 2026-12-18
---

# SAND ring flux weights from dk2nu (r_beam rings)

**Result.** New table of flux weights for SAND, built directly from the dk2nu files:

$$w(E;\ \text{ring}) = \frac{\Phi_\text{var}(E;\ \text{ring}) / \text{POT}_\text{var}}{\Phi_\text{nom}(E;\ \text{ring}) / \text{POT}_\text{nom}}$$

- One energy spectrum of weights for each **ring of r_beam** (distance from the beam axis), 0–4 m in 0.25 m steps.
- One set of spectra for each varied dk2nu sample, at **any σ** (not only ±1σ).
- For each flavour (νμ, ν̄μ, νe, ν̄e), FHC.
- φ integrated. The fill keeps 16 sectors in φ for future use: see [[#Dependence on φ]].

GENIE closure on all SAND (νμ, HornCurrent): χ²/ndf = **37.7/40 at +1σ** and **62.0/40 at −1σ**. On the same test FluxWeighter as it is gave 54/18 and 50/18. Per ring the χ² is 31–51 / 40.

There is no offset in r and no shift in E to tune. The r dependence that [[HornCurrent weights - GENIE-level closure and r_beam rule]] had to absorb with "r − 0.6 m, E − 0.20 GeV" is now in the table itself.

Code: `beam_monitoring/flux-files-studies/sand_ring_weights/` (README.md inside).
Production: `results_20261218_1827/`, table `sand_ring_weights.root`.

## How we got here (the discussion)

### Why the old table uses 1 + σ·h(E) and not Φ_var/Φ_nom
They are the same thing. The histograms of `flux_variations_FD_and_PRISM_2023.root` store the fractional shift at +1σ, h(E) = Φ_var/Φ_nom − 1. With σ = 1, 1 + σ·h = Φ_var/Φ_nom.

The linear form exists for three reasons:
- the fit needs a weight at any σ, so it uses linear interpolation/extrapolation between σ = 0 and +1σ;
- the hadron-production parameters are PCA components (h = √λ·v), not the ratio of two simulations;
- one format serves every parameter.

What we want instead: **one weight per varied dk2nu sample**, at the σ of that sample, keeping the non-linearity (±1σ are not symmetric).

### Decisions taken
- **r = r_beam**: distance from the beam axis in the DUNEND frame, computed from the true vertex. See [[#Frames, r and φ]].
- **Rings** of 0.25 m from 0 to 4 m.
- **FHC only** for now.
- **Nominal sample**: `SAND/LBNF-DK2NU-FILES/v3r5p9/OfficialEngDesignSept2021/neutrino/flux`. It has the same g4lbnf configuration as the pweather `bfUncert2022` variations (confirmed).
- **Output** must look like the existing table: ROOT, one TH1 per ring.
- **φ**: in the fill we keep sectors in φ and decide later. The final table integrates φ; the information stays in the fill outputs.

### Points that came up while discussing
**Statistics: decays, not points.** A dk2nu entry is **one parent decay**, with one neutrino and an importance weight `nimpwt`. We do not use the stored direction of that neutrino: a random neutrino hits SAND with probability ~1e-6.

"Flux at a point" (the same thing GENIE does with dk2nu) uses only the parent: decay point and momentum. From these it computes, for **any** point P, the energy of a neutrino going to P and the probability that it goes there. So one decay gives a weight to every point, and all the points sampled from one decay share the same parent.
- Sampling more points per decay does not reduce the statistical noise: it is set by the number of parents (~9.6e8 decays per sample with all the files).
- √Σw² underestimates the error, so the error comes from a **bootstrap over the jobs**.

**Rings are correlated.** A parent decaying 200–600 m upstream sees all of SAND within a few mrad, while the angular spread of the decay is ~1/γ, tens of mrad. The same parent therefore sends flux into every ring, with similar weight and slightly different energy (E ≈ 0.43 E_π / (1 + γ²θ²)).
- The statistical fluctuations of nearby rings move together.
- The r dependence is better determined than the error of a single bin suggests.
- The χ² of different rings cannot be summed as if they were independent.

**Nominal and varied are independent.** Every variation is a separate g4lbnf run, so Φ_var and Φ_nom fluctuate independently in the ratio.

## Frames, r and φ
- **Hall frame**: GENIE `EvtVtx` (m) and CAF `rec.mc.nu.vtx` (cm), the same frame (checked in the handoff, within 2e-4 cm). x points left, y up, z along the hall.
- **Beam frame**: DUNEND of `ND_Production/run-genie/flux/GNuMIFlux.xml`, i.e. the frame of the dk2nu decay vertices.
  - Rotation of −0.101 rad about x; hall (0, 0.05387, 6.66) m = beam (0, 0, 562.1179) m.
  - With θ = 0.101, Δy = y − 0.05387, Δz = z − 6.66:

$$x_b = x,\qquad y_b = \cos\theta\,\Delta y + \sin\theta\,\Delta z,\qquad z_b = -\sin\theta\,\Delta y + \cos\theta\,\Delta z + 562.1179$$

- $r_\text{beam} = \sqrt{x_b^2 + y_b^2}$ and $\varphi = \text{atan2}(y_b, x_b)$.
  - φ = 0 points to +x (left looking downstream), φ = +90° up, φ = −90° down.
- **SAND sits below the axis.** Its centre, hall (0, −2.385, 23.91) m (same numbers as `NDHallToSANDCoordinates`: y + 238.473 cm, z − 2391 cm), is at **y_b ≈ −0.69 m** in the beam frame. The beam axis therefore does not go through the centre of SAND.
  - Fraction of GENIE νμ events per φ quadrant ([−180°, −90°), [−90°, 0°), [0°, 90°), [90°, 180°]):

| r_beam | quadrant fractions | comment |
|---|---|---|
| 0–1 m | 0.25 / 0.25 / 0.25 / 0.25 | symmetric |
| 1–2 m | 0.23 / 0.23 / 0.27 / 0.27 | almost symmetric |
| 2–3 m | 0.26 / 0.26 / 0.24 / 0.24 | almost symmetric |
| 3–4 m | 0.37 / 0.37 / 0.13 / 0.13 | **74% below the axis** |

- **Events outside the table.** 5.5% of the νμ events have r_beam ≥ 4 m, so they get w = 1. Extending the rings to ~5 m means re-running the fill.

## How the table is built

### 1. Fill (`ring_fill.py`, one condor job = 20 dk2nu files)
For each chunk of dk2nu entries:
- **Decays kept**: ntype ∈ {14, −14, 12, −12} and ptype ∈ {π±, K±, K0L, μ±}. The few others are skipped and counted.
- **Points per decay**: for each of the 32 fine rings $[r_i, r_i + 0.125\ \text{m})$, K = 2 points:
  - r uniform in the ring **area**: $r = \sqrt{U(r_i^2, r_{i+1}^2)}$;
  - φ uniform in [−π, π);
  - $z_b$ uniform in the range covering the sampling box.
  - That makes 64 points per decay.
- **Sampling box**: each point is mapped to the hall frame and kept only inside the box, which is the region where GENIE puts the SAND vertices (the same one as the grid of [[HornCurrent weights - GENIE-level closure and r_beam rule]]): x ∈ [−4, 4], y ∈ [−6.25, 1.25], z ∈ [20.25, 27.75] m (hall). About 88% of the points are inside.
- **Energy and weight at the point**: `calc_enu_wgt`, the port of dk2nu `bsim::calcEnuWgt` in `workspace/flux_level_check/flux_ratio_sand.py`. It is validated against `nuray` at (0, 0, 574 m) with |ΔE/E| ~ 1e-4, and every job redoes this check on its first file.

$$\text{emrat} = \frac{1}{\gamma(1 - \beta\cos\theta_{P})},\qquad E_\nu = \text{emrat}\cdot E^{cm}_\nu,\qquad w = \frac{R_\text{det}^2}{4\,d^2}\,\text{emrat}^2 \times (\mu\ \text{polarisation}) \times \text{nimpwt}$$

  Here d is the distance decay → P, $R_\text{det}$ = 100 cm, and the polarisation term only applies to μ parents.
- **Histograms**: Σw and Σw² in bins of (flavour 4) × (r 32 × 0.125 m) × (φ 16 sectors) × (E 113 bins: 0–10 GeV in 0.125, 10–20 in 0.5, 20–50 in 2.5, 50–120). Each output binning has to be a merge of these.
- **POT**: sum of `dkmeta.pots` of the files read. A file that cannot be read is skipped and its POT is not counted.
- **Output** `parts/<label>_NNNN.npz`, written atomically (tmp + rename).

The volume normalisation (K points per ring, rejected points) is the same for every sample, so it cancels in the ratio. Inside a bin, w is the ratio of the fluxes averaged over (bin ∩ box).

### 2. Build (`build_ring_weights.py`)
- **Merge** all the parts of each sample; φ is summed.
- **Rebin** to the output binning of `samples.json`:
  - r: 0.25 m;
  - E for νμ and ν̄μ: 0–10 GeV in 0.25, 10–20 in 1, 20–50 in 5, 50–120;
  - E for νe and ν̄e: 0–10 GeV in 0.5, 10–20 in 2.5, 20–50 in 10, 50–120.
- **Ratio**: w = (ΣV/POT_V)/(ΣN/POT_N). Where one of the two samples is empty, w = 1 and the error is 0.
- **Error**: bootstrap, 200 replicas, resampling the jobs of the varied and of the nominal sample independently; error = std of w.
- **Summary** `sand_ring_weights_summary.txt`: per sample and flavour, the median |w − 1|, the median and maximum relative stat error, and the fraction of bins with error > 2% and > 5% (E < 10 GeV).

### 3. Output table
```
FluxParameters/Focussing/<Param>/RingEdges                                TH1D: its bin edges are the ring edges [m]
FluxParameters/Focussing/<Param>/<label>/Sigma                            TH1D, 1 bin = σ of the sample
FluxParameters/Focussing/<Param>/<label>/ND_nu_<flav>/ND_nu_<flav>_<i>    TH1D w(E) ± stat, ring i
```
- `<label>` is the varied sample (e.g. `HC_303kA`), `<flav>` ∈ numu, numubar, nue, nuebar, i = 0…15.
- The histogram title gives parameter, sample, σ, flavour and r range.
- The table holds **weights, not fractional shifts**. σ = 0 means w = 1 and is not stored.

### 4. Using it
- **Per event**:
  - r_beam from the true vertex (`rec.mc.nu.vtx`, hall frame, cm) with the transformation above;
  - the ring gives the histogram, and E (true, `pdgorig` for the flavour) gives the bin;
  - outside the table (r ≥ 4 m, E outside the edges, other pdg) → w = 1.
- **Python**: `ring_weight.RingWeight(table)`. `.weight(param, label, E, vx, vy, vz, pdg)` gives the per-event weight; `.all_weights(...)` gives the σ list (plus 0) and the weight matrix.
- **CAF**: `SRSystParamHeader.vals` = σ of the samples plus 0, sorted; `flux_systs[i].weights` = the weights in the same order (1 at σ = 0). This is the format `caffluxweighter` already uses (`vals = {0, 1}`, `weights = {1, w}`), just with more entries. CAFAna interpolates between the σ values.
  - **Not done yet**: the C++ option in duneanafluxtools / `caffluxweighter` that writes these weights into the CAFs.

## Samples (HornCurrent, FHC)
σ = (I − 300 kA)/3 kA.

| label | I | σ | dk2nu | files | POT | jobs |
|---|---|---|---|---|---|---|
| nominal | 300 kA | 0 | `SAND/LBNF-DK2NU-FILES/v3r5p9/OfficialEngDesignSept2021/neutrino/flux` | 1007 | 1.007e9 | 51 |
| HC_297kA | 297 kA | −1 | pweather `..._HornCurrent_neg_1_sigma_neutrino` | 1010 | 1.01e9 | 51 |
| HC_303kA | 303 kA | +1 | pweather `..._HornCurrent_pos_1_sigma_neutrino` | 1009 | 1.009e9 | 51 |
| HC_296kA | 296 kA | −4/3 | `my-flux-files/horn_current_scan/v3r5p10-98-g11d88a5/QGSP_BERT/HornCurrent_296kA/neutrino` | 1000 | 1e8 | 10 |

- nominal, 297 and 303 kA: g4lbnf v3r5p9 with Geant4 10.3.p03, 1e6 POT per file.
- **296 kA**: g4lbnf v3r5p10 with **Geant4 10.4.p03**, 1e5 POT per file, so ~16× fewer decays.
- **Which pweather sample is 297 kA**: the data confirm `neg` = 297 kA. It has less flux at the peak, as less current should give, and the closure works with this assignment.
- Pweather has ±1σ samples for ~45 focusing parameters (`pweather_bfUncert2022_g4lbnf_v3r5p9_QGSP_BERT_OEDS21/datasets`), plus `HornCurrent{280,285,293}kAforPRISM`. Each of them is one more sample in `samples.json`.

## Results (HornCurrent, νμ FHC)

### Statistical precision of the table
Median relative stat error (bootstrap), E < 10 GeV:

| sample | νμ | ν̄μ | νe | ν̄e |
|---|---|---|---|---|
| 297 / 303 kA | 0.15% | 0.3% | 0.6% | 0.7% |
| 296 kA | 0.35% | 0.7% | 1.3% | 1.5% |

The maximum is ~1% for νe at ±1σ and ~2.7% at 296 kA. No bin of the ±1σ samples has an error above 2%.

### The effect depends strongly on r
Maximum of |w − 1| for νμ:

| ring r_beam | +1σ | −1σ | E of the maximum |
|---|---|---|---|
| 0–0.25 m | +5.7% | −5.9% | 4.25–4.5 GeV |
| 0.5–0.75 m | +5.5% | −5.2% | ~4.5 GeV |
| 1–1.25 m | +4.6% | −4.4% | ~4.5 GeV |
| 2–2.25 m | +3.1% | −3.2% | ~5 GeV |
| 3–3.25 m | +2.3% | −2.1% | ~5.75 GeV |
| 3.75–4 m | +1.9% | −1.9% | ~6.25 GeV |

- **On the axis the table agrees with the earlier flux study.** The 0–0.25 m ring gives w(4–4.5 GeV) = 1.052, the same value as the flux at the ND point (0, 0, 574 m) in [[HornCurrent weights - GENIE-level closure and r_beam rule]].
- **Off axis the effect drops ~3× and its peak moves up in energy.** This is what the old rule had to fake with "r − 0.6 m, E − 0.20 GeV".

w(E) for every ring, ±1σ: dark = on axis, yellow = 4 m.
![[2026-12-18_ring-weights-numu-per-ring.png]]

**Why the effect looks smaller than in the on-axis plots.** All SAND is an average over the events, and most of them sit far from the axis: 1.26M events in the 2.75–3 m ring against 29k in 0–0.25 m. The average effect is therefore ~2.5%, against ~5% on axis. The median |w − 1| in the summary (≈ 0.005) is not the size of the effect either: it includes the many bins below 3 GeV where the horn current changes almost nothing.

### GENIE closure (`plot_closure.py`)
- **Method**: nominal SAND GENIE events (νμ, 9.1M with r < 4 m, 1e15 POT per file) are weighted with w of their ring and compared with the varied GENIE samples (297 / 303 kA), in all SAND and in every ring.
- **Plot**: in the style of `hc_nd_pos_numu_newrule.png`, with spectra, ratios to the nominal, and pulls.
- **Why GENIE and not flux**: w is built from the same dk2nu, so a flux-level plot would give weighted = varied by construction. The GENIE samples add their own independent statistics.

| region | χ²/ndf +1σ | χ²/ndf −1σ |
|---|---|---|
| all SAND | 37.7/40 | 62.0/40 |
| single rings | 31.3–49.9 / 40 | 32.2–51.0 / 40 |

Earlier rules on all SAND (18 bins, from the previous note): FluxWeighter 54.1 / 49.9, rule r − 0.6, E − 0.20: 17.8 / 31.9.

The −1σ χ² on all SAND is driven by the 8.5–9 GeV bin (pull +3.2). It is the nominal GENIE fluctuation already seen with every rule.

+1σ, all SAND:
![[2026-12-18_ring-closure-pos-all.png]]

−1σ, all SAND:
![[2026-12-18_ring-closure-neg-all.png]]

−1σ, ring 0.5–0.75 m (few events, so the error bars are wide):
![[2026-12-18_ring-closure-neg-ring2.png]]

- **Pre-check before the production.** The full-stat (x, y, z) νμ grid of the previous note, rebinned in rings of r_beam, already gave χ² 23/18 and 17/18 (output in `sand_ring_weights/preview_from_grid/`). The production confirms it.

### The 296 kA sample: do not use it yet
- **Too large**: for νμ the median |w − 1| is 0.021, against 0.0054 at 297 kA. If it scaled with the current it would be ≈ 4/3 × 0.0054 ≈ 0.007, so it is ~3× too large.
- **Likely cause**: the different Geant4 version (10.4 vs 10.3) changes the hadron production, and that difference ends up in the ratio.
- **To use it**: produce a 300 kA nominal with the same v3r5p10 build. The config already allows a different nominal per sample (`"nominal": "<label>"` in the sample).
- **Extrapolation**: with 296 kA in the table, the step between σ = −4/3 and −1 is short, and extrapolating from it amplifies the noise.

## Dependence on φ
**What is kept.** The parts (`parts/*.npz`) store 16 sectors of 22.5° in φ for every ring, flavour and E bin. Only the build integrates φ, so a φ-dependent table needs **no new jobs**: just a different build.

**Check for HornCurrent.** Four quadrants of φ against the φ-integrated weight, in r_beam ranges of 1 m, 0.5 GeV bins between 0.5 and 8 GeV, bootstrap errors:

| r_beam | χ² +1σ | χ² −1σ | max \|w_sector − w\| |
|---|---|---|---|
| 0–1 m | 17/45 | 19/45 | 0.4% |
| 1–2 m | 23/45 | 36/45 | 0.5% |
| 2–3 m | 52/45 | 43/45 | 0.4% |
| 3–4 m | 40/45 | 35/45 | 0.5% |

The χ² is computed against the integrated weight, which includes the sectors themselves, so it is slightly small; it is an indicator, not a test. **HornCurrent does not depend on φ** within ~0.5%, as expected for a symmetric change of the horn field. Integrating φ is correct for it.
![[2026-12-18_ring-weights-phi-check.png]]

**When φ will matter.** Parameters that move or tilt the beam break the symmetry around the axis:
- `HornA/B/C DisplaceTransverseX/Y`, `HornA/B/C TiltTransverseX/Y`;
- `TargetDisplaceTransverseX/Y`, `TargetTiltTransverseX/Y`;
- `ProtonBeamAngleX/Y`, `ProtonBeamTransverseX/Y`;
- `DecayPipeDisplaceTransverseX/Y`, `DecayPipeTiltX/Y`, `DecayPipe3SegmentBowingX/Y`;
- `BaffletScrapingInX/Y`;
- `HornA/B/C EccentricityXInducedBField`, `EllipticityXInducedBField`.

For these the effect is expected to have a dipole part, ∝ cos φ (X) or sin φ (Y).
- **What goes wrong with full rings.** The dipole cancels in the ring average, so an event at +x would get the same weight as one at −x.
- **Why SAND makes it worse.** SAND does not cover φ uniformly: at 3–4 m, 74% of the events are below the axis. For Y parameters even the SAND-averaged effect does not cancel, and a φ-integrated table gets it wrong.

**How to use φ in the future:**
1. Run the fill for those samples (same scripts, nothing to change).
2. Check: redo the plot above with `note_plots_phi_check.py` (4 quadrants vs integrated, in 1 m r ranges, bootstrap errors).
3. **Build with sectors**: in `build_ring_weights.py`, instead of `W.sum(axis=2)` in `load_parts`, merge the 16 sectors into N_φ (4 or 8; the earlier version of the script did this with `np.add.reduceat` on the φ axis). Write one histogram per (ring, sector), e.g. `ND_nu_numu_<ring>_phi<k>`, and add a `PhiEdges` TH1D next to `RingEdges`.
4. **Reader**: add the lookup of φ = atan2(y_b, x_b), already computed by `common.r_phi_from_vtx_cm`.
- **Statistics**: with 4 sectors the error per bin grows by ~2×, still below 1% for νμ.

## Scripts
Folder: `/storage/gpfs_data/neutrino/users/gsantoni/beam_monitoring/flux-files-studies/sand_ring_weights/`

| file | what it does |
|---|---|
| `samples.json` | samples (nominal + varied, with σ and dk2nu folder), sampling box, output binning. A new parameter or σ is a new entry here |
| `common.py` | hall ↔ beam frames, `r_phi_from_vtx_cm`, fill binning, config, TH1D writer with errors |
| `ring_fill.py` | fill of one list of dk2nu files → `parts/<label>_NNNN.npz` |
| `make_jobs.py` | creates `results_<date>/` (copy of the config, file lists, `jobs.txt`, `submit.sub`). `--only label1,label2` runs a subset, `--test` 2 files per sample |
| `job_fill.sh` | condor executable (container `sand-dev-cpu`), log in `logs/` |
| `build_ring_weights.py` | merge + ratio + bootstrap → `sand_ring_weights.root` + `_summary.txt` |
| `ring_weight.py` | reader for the analysis (`weight`, `all_weights`, `variations`) |
| `plot_closure.py` | GENIE closure ±1σ, all SAND + every ring → `plots_closure/`, `closure.txt` |
| `note_plots_phi_check.py` | plots of this note: w(E) per ring and φ check from the parts |

```bash
cd /storage/gpfs_data/neutrino/users/gsantoni/beam_monitoring/flux-files-studies/sand_ring_weights
python3 make_jobs.py                  # all the samples of samples.json
condor_submit results_<date>/submit.sub
python3 build_ring_weights.py --results results_<date>
python3 plot_closure.py       --table results_<date>/sand_ring_weights.root
```
- **Timing**: ~1 min per dk2nu file (64 points × ~1e6 decays), so ~20 min per job. The HornCurrent production was 163 jobs.
- **Adding a sample to an existing production**: `make_jobs.py --only <label>`, then copy its parts into the same `results_<date>/parts`, add its lines to `jobs.txt` and its entry to `config.json`, and rebuild. The nominal is filled only once.

## Open points
- [ ] C++ in duneanafluxtools: read the ring table, r_beam from the vertex, `caffluxweighter` option that writes the σ vector + weights into `flux_systs`.
- [ ] Closure of ν̄μ, νe, ν̄e: the GENIE npz is νμ only. The table is filled for all flavours.
- [ ] RHC (antineutrino-mode dk2nu, `beam_mode: "nubar"`).
- [ ] Extend the rings to ~5 m (5.5% of the events are now at w = 1).
- [ ] 296 kA: 300 kA nominal with the same v3r5p10 / Geant4 10.4 build.
- [ ] Other focusing parameters (pweather ±1σ). For the X/Y ones, check φ first: see [[#Dependence on φ]].

Related: [[HornCurrent weights - GENIE-level closure and r_beam rule]], [[Flux systematics weights]], [[HornCurrent table vs dk2nu fluxes and SAND table]], [[HornCurrent reweight vs varied - synthesis]].
