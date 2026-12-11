---
tags: [nd-production, genie, maxpath, debug]
date: 2026-12-11
---

# GENIE crash from maxpath files for GENIE 3.06

On 2026-12-11 every job of the regeneration of `beam_monitoring/.../nominal` crashed at the first event. That was cluster 23665316 with the drift1 geometry and cluster 23665398 with the stt1 geometry, 2000 jobs in total. The scripts were the same ones that worked in September and October. The cause is a change to the ND_Production repository, not to our scripts: the maxpath files were updated upstream for **GENIE 3.06**, and our container still runs **GENIE 3.04**.

Related: [[How dk2nu files are used in GENIE generation]], [[Production validation workflow]].

## 1. Symptom

The job exits with code 1 after about a minute, at event 0, before writing any events:

```
*** Generating event............ 0
FATAL GMCJDriver : <GMCJDriver.cxx::ComputeInteractionProbabilities (1137)> :
 * The MC Job driver isn't properly configured!
 * No event generation driver could be found for init state: nu-pdg:14;tgt-pdg:1000300640;
```

`1000300640` is **Zn-64**. The neutrino flavour varies (14, -14, 12), but the target is always Zn-64.

It looks like a geometry problem, but it isn't:
- the geometry did change between the two clusters (drift1 vs stt1), yet the error is identical;
- zinc sits **only in ND-LAr** (materials FR4, G10, Glass: PCBs, field cage, light detectors). Checked with TGeo: no volume under `volSAND` contains zinc, in either drift1 or stt1;
- the spline `gxspl-NUsmall.xml` does contain Zn-64.

## 2. Cause: the maxpath file belongs to a different GENIE version

`run_genie.sh` picks the maxpath file **automatically** from the geometry name and the tune, unless `ND_PRODUCTION_MAX_PATH_FILE` is set:

```bash
maxPathFile=$PWD/maxpath/$(basename "$ND_PRODUCTION_GEOM" .gdml).$ND_PRODUCTION_TUNE.maxpath.xml
[ -n "${ND_PRODUCTION_MAX_PATH_FILE}" ] && maxPathFile=$PWD/$ND_PRODUCTION_MAX_PATH_FILE
```

So the file actually used depends on what is in `run-genie/maxpath/` in the checkout at that moment, not on our scripts.

Upstream commit `be24004` (Jacob Larkin, 2026-11-18, *"Update maxpath for 2026.03.06 with genie v3.06"*) changed **one line** in each of the four v2026.03.06 maxpath files (stt1 and drift1, with and without `volArgonCubeDetector75`):

```diff
-   <path_length pdgc="1000300650">    72.1546 </path_length> <!-- [ Zn65] -->
+   <path_length pdgc="1000300640">    72.1546 </path_length> <!-- [ Zn64] -->
```

The path length is the same; only the zinc isotope changes:

| GENIE version | how it builds zinc from the GDML (A ≈ 65.38) | maxpath file it matches |
|---|---|---|
| 3.04.00 (container `sim2x2_genie_edep.3_04_00.20230912.sif`) | Zn-65 | original, commit `5816406` (2026-06-05) |
| 3.06.02 (container `fnal-wn-el9` + Spack `dunesw-10_23_00d01-justin-01_06_05-prototype` from CVMFS) | Zn-64 | updated, commit `be24004` (2026-11-18) |

GENIE builds the event-generation drivers only for the targets it finds in the geometry, so with 3.04 there is a driver for Zn-65 but not for Zn-64. While computing the interaction probabilities it meets the Zn-64 listed in the maxpath file, finds no driver, and stops. GENIE counts zinc even though it is outside `volSAND`, which I have not fully explained. The diff between the two maxpath files is the only change, and going back to the old file fixes the crash (section 5).

## 3. Timeline: which ND_Production version each production used

| date | ND_Production / run-genie | GENIE in our jobs | maxpath for v2026.03.06 | result |
|---|---|---|---|---|
| 2026-06-05 | `5816406` adds the v2026.03.06 geometry and maxpath | 3.04 | Zn-65 | — |
| 2026-06-18 / 10-28 | `6962fa0`, `a23c87d`, `cda309a`, `28d82d3`: `run_genie.sh` activates the Spack dunesw stack (GENIE 3.06) **only if** the container name contains `fnal-wn-el9` | 3.04 (sim2x2 container, so the Spack block is skipped) | Zn-65 | — |
| Sep–Oct 2026 | `horn_current_neg`, `nominal_few_dk2nu` | 3.04 | Zn-65 | OK |
| 2026-11-18/19 | `be24004` (maxpath for 3.06), `cb15762` (quiet `Messenger.xml`), `991e356` (maxpath for `volArgonCubeDetector75+volSAND+volTMS`, MiniProdN6) | — | — | — |
| **2026-11-24** | pull into our checkout (`83c5254`, then merge into branch 116 at 13:21): the files in `run-genie/maxpath/` get the Zn-64 version | 3.04 | **Zn-64** | — |
| Nov 21 – Dec 8 | `horn_current_pos` | 3.04 | Zn-65 until Nov 24, then Zn-64 | 12/1000 FATAL Zn-64, **all of them resubmissions from Dec 2–8** |
| 2026-12-11 | `nominal` regeneration (clusters 23665316, 23665398) | 3.04 | Zn-64 | **1000/1000 FATAL** |

Why only 12 failures in `horn_current_pos`: the first pass ran with the old maxpath; only the jobs resubmitted after the pull hit the new file.

The upstream ND_Production has effectively moved to GENIE 3.06 (AL9 + Spack). Its maxpath files now assume 3.06, while our production scripts still use the 3.04 container.

## 4. How to tell which GENIE a job used

From the log of the job (careful: GENIE logs are **appended** run after run, so look at the last `RUNNING gevgen_fnal` block):

```
*  ...  Version 3.04.00 *                                     ← GENIE banner
 - Base directory ....... : /opt/generators/GENIE/R-3_04_00/config   ← sim2x2 container
 - Base directory ....... : /cvmfs/dune.opensciencegrid.org/spack/... ← Spack, GENIE 3.06
RUNNING gevgen_fnal ... -m .../maxpath/<file>.maxpath.xml            ← maxpath actually used
```

## 5. Fix

In `beam_monitoring/data/scripts/launch_genie.sh` (3.04 container), point explicitly at the 3.04 maxpath:

```bash
export ND_PRODUCTION_MAX_PATH_FILE="maxpath/$(basename "$ND_PRODUCTION_GEOM" .gdml).${ND_PRODUCTION_TUNE}.genie3_04.maxpath.xml"
```

- `run-genie/maxpath/nd_hall_with_lar_tms_sand_stt1_v2026.03.06.AR23_20i_00_000.genie3_04.maxpath.xml` is an untracked local copy, identical to the version in commit `5816406`.
- **It exists only for stt1.** For drift1 it must be recreated from git:
  ```bash
  cd ND_Production/run-genie/maxpath
  git show 5816406:run-genie/maxpath/nd_hall_with_lar_tms_sand_drift1_v2026.03.06.AR23_20i_00_000.maxpath.xml \
      > nd_hall_with_lar_tms_sand_drift1_v2026.03.06.AR23_20i_00_000.genie3_04.maxpath.xml
  ```
- Do **not** use the 3.04 file with the `fnal-wn-el9` container (GENIE 3.06): there it is the reverse, and the upstream file is the right one. A local test of 3.06 with the 3.04 maxpath crashed (`free(): double free`) before the first event.

Check (2026-12-11): job 4 of `nominal` run locally in the 3.04 container with the fix: maxpath `genie3_04` read, no FATAL, 46 events generated in 10 minutes (stopped by hand).

**Rule of thumb:** maxpath file, spline and GENIE version must come from the same version. After every pull of ND_Production, check `git log -- run-genie/maxpath`.

## 6. Side note: stray argument in `run_genie.sh`

The uncommitted local change in `run-genie/run_genie.sh` (the commented-out flavour) leaves a space after the backslash:

```bash
    -f "$dk2nuFile,$ND_PRODUCTION_DET_LOCATION" \ 
    # ,$ND_PRODUCTION_NU_FLAVOUR
```

Inside the array `\ ` becomes an extra `" "` argument for `gevgen_fnal`; it shows up in the logs as `...,DUNEND   -g`. It is **not** the cause of the crash (the 3.04 test with the fix works anyway), but it is worth cleaning up.
