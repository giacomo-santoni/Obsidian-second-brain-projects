---
tags: [nd-production, genie, dk2nu, flux, statistics]
date: 2026-12-09
---

# How dk2nu files are used in GENIE generation

Each GENIE job reads **one** dk2nu file and loops over it until it reaches the requested POT. The POT normalization is correct, but the distinct beam statistics of a production is only **(number of distinct dk2nu files) × (POT per file)**, however many POT you ask for. With few distinct files, the same parent decays are replayed in many events and many jobs.

Related: [[Light dk2nu flux files and the GENIE vertex time]].

## 1. Which file a job uses

`ND_Production/run-genie/run_genie.sh`:

```bash
dk2nuAll=("$ND_PRODUCTION_DK2NU_DIR"/*.dk2nu*)
dk2nuCount=${#dk2nuAll[@]}
dk2nuIdx=$((ND_PRODUCTION_INDEX % dk2nuCount))
dk2nuFile=${dk2nuAll[$dk2nuIdx]}
```

- One file per job: job *i* takes the (*i* mod *N*)-th file of the glob, in lexical order.
- If there are fewer files than jobs, files are reused: job *i*, *i+N*, *i+2N*, … share the same file. They have different seeds (`seed = 1 + INDEX`, `util/init.inc.sh`), but the same parent decays.
- The glob is evaluated **when the job runs**. If the directory changes while jobs are being submitted (a download in progress, new files, files removed), *N* changes and so does the job→file mapping. Retries of the same job can also land on a different file.
- The glob matches any `*.dk2nu*` file, including a file that is still being copied.

## 2. What gevgen_fnal does with it

```
gevgen_fnal -e <POT> -f <dk2nu file>,<param set>[,<flavours>] ...
```

The param set comes from `ND_Production/run-genie/flux/GNuMIFlux.xml`. For SAND we use `DUNEND`:

| element | value | meaning |
|---|---|---|
| `beampos` | (0, 0.05387, 6.66) m = (0, 0, 562.1179) m | detector point ↔ beam coordinates |
| `beamdir` | rotation x by −0.101 rad | beam direction |
| `window` | 12 m × 10 m at z = −1 m (det coords) | flux window rays start from |
| `enumax` | 120 GeV | max energy used for the ray-tracing estimate |
| `reuse` | 10 | each entry is used 10 times in a row |
| `upstreamz` | −3 | (the XML comment notes that only `-z` on the command line is really respected) |

How the flux driver walks through the file. This is the standard GENIE GDk2NuFlux behaviour; I did not re-read the source to check it.

1. Entries (one parent decay → one neutrino each) are read in order.
2. Each entry is used `reuse` = 10 times. Each time a new random point on the window is chosen, and the neutrino energy and direction are recomputed from the parent kinematics. Each use counts as 1/10 of the entry's POT, so reuse does **not** inflate the POT.
3. With a flavour list (e.g. `DUNEND,12`), entries of other flavours are skipped. Only the ν_e entries of the file (a small fraction) are used.
4. At the end of the file the driver starts again from the first entry (a new "cycle"). There is no limit on the number of cycles.
5. The job stops when the accumulated POT reaches `-e`. **The check happens only after an event is generated**, so the job always produces at least one event and overshoots the requested POT by about one inter-event interval.

The true POT of each job is printed at the end of the GENIE log:

```
** Normalization for generated sample:      1.95682e+16 POT * detector
```

## 3. Consequences

### Content of the dk2nu files (measured 2026-12-09)

Files 00001–00650 of `v3r5p9/OfficialEngDesignSept2021/neutrino/flux`: 648 files, all readable (00271 and 00273 are not in the directory). Counted with ROOT from `decay.ntype` and `decay.nimpwt` in `dk2nuTree`; POT from `dkmetaTree.pots`.

| per file | mean | min – max |
|---|---|---|
| POT | 1e6 | – |
| entries | 963 688 | 959 784 – 967 838 |
| ν_μ | 524 353 | |
| ν̄_μ | 416 658 | |
| **ν_e** | **13 107** (1.36%) | 12 744 – 13 409 |
| ν̄_e | 9 570 | |
| ν_e effective, (Σw)²/Σw² with w = `nimpwt` | **5 641** | 5 372 – 5 886 |

In total, the 648 files hold 8.5e6 ν_e entries, about 3.7e6 effective. The directory has grown since then; these numbers refer to 00001–00650 only. Files 00275–00288 were downloaded again on 2026-12-07, but their sizes match the "should be" sizes in the October truncation errors, so they are the same files the productions used. These are all the decays in the beam simulation, not only the ones pointing at the ND.

### What this means

With `-e 7.5E15`:

- **Cycles per job:** each job replays its file about 7.5e9 times.
- **Beam statistics are frozen:** the beam-side fluctuations (meson spectrum, high-energy tails, entries with large importance weights) are those of N_files × 1e6 POT. More POT or more jobs add independent GENIE and detector statistics, not independent flux statistics.
- **Correlated jobs:** jobs that share a file are correlated in everything that depends on the flux (E_ν spectrum, rates, efficiencies vs energy). For error estimates, the independent units are the files, not the jobs.
- **How much it matters:** it depends on how many events come from each file. In the nue-only production (below) each file gave about 29 ν_e events, drawn from about 13 000 ν_e parents each used 10 times. The chance that one parent gives two events is about 29² / (2 · 13 000 · 10) ≈ 0.3% per file, i.e. about ten pairs out of 11959 events: negligible. With thousands of events per file the replay becomes visible.
- **POT overshoot:** with few events per job, the overshoot is large, so normalize with the per-job value from the log, not with `-e`.

## 4. What happened in our productions (checked 2026-12-08/09)

### beam_monitoring nominal

`beam_monitoring/data/productions_beam_monitoring/nominal/run-genie/sand_events_nominal_FHC.genie.ndlarfid.sandstt1`

- 1000 jobs, `-e 7.5E15`, `DUNEND`, all flavours.
- When it was submitted (end of September) the directory held only files 00001–00288, so **288 distinct files**: 136 used 4 times, 152 used 3 times.
- Requested 7.5e18 POT, distinct beam statistics about 2.9e8 POT.
- Files 00271, 00273 and 00275–00288 were **truncated** at that time (`TFile::Init ... is truncated`). The 48 jobs using them crashed with a segfault in `GDk2NuFlux::LoadBeamSimData`. They succeeded on 8–9 October, after the files had been fixed, so the final outputs do not come from truncated files.
- GHEP output for index 0000116 is missing.

### electron_identification_studies nue_only

`SAND/PRODUCTIONS/PROD/electron_identification_studies/productions_nue_only/run-genie/sand_events_FHC.genie.sandstt1`

- 4000 jobs, `-e 7.5E15`, `DUNEND,12` (ν_e only), geometry `nd_hall_with_lar_tms_sand_stt1_MuonSystem_v2025.08.11.gdml`, `-t sand_inner_volume`, no maxpath file.
- **415 distinct files** (00001–00418, without 00271, 00273, 00413), used very unevenly: from 1 to 19 times, most 11–13. The directory grew between submission blocks, so `INDEX % N` changed.
  - "Unevenly" is about **how many jobs** used each file, not about the files themselves. The content of these 415 files is homogeneous: 13 104 ν_e entries per file on average, and 13 109 when each file is weighted by how many jobs used it (counts from the table in section 3, which covers all 415 files). So the uneven usage does not bias the flux; it only changes how many events come from each file.
  - Worst case for the replay: a file used 19 times gave about 19 × 3 ≈ 57 events, i.e. about 57² / (2 · 13 000 · 10) ≈ 1.2% chance of a repeated parent in that file. Still negligible.
- No successful job read a truncated file. 34 jobs needed retries. All 4000 outputs are present. `scripts/missing_genie_indices.txt` is out of date.
- Content (GTRAC, all files):

| | value |
|---|---|
| ν_e events | 11959 (about 3 per job) |
| with a final-state electron (CC) | 8797 (74%) |
| true total POT | 4.49e19 (not 4000 × 7.5e15 = 3e19) |
| true POT per job | mean 1.12e16, range 7.5e15 – 3.5e16 |
| rate | 1 ν_e event / 3.75e15 POT; 1 CC / 5.1e15 POT |

For comparison, the all_nu production with the same `-e` has 7.50–7.77e15 POT per job: with many events per job the overshoot is negligible.

## 5. How to set up a production

1. **Freeze the input.** Make a directory with exactly the symlinks you want, pointing to dk2nu files that have been checked (complete and readable, e.g. with `check_flux_files.py` in the flux directory). Pass it as `ND_PRODUCTION_DK2NU_DIR`. The job→file mapping is then fixed, also for resubmissions, and partial files or `.txt`/`.tsv` files can never be picked.
2. **Prefer one file per job** (N_jobs ≤ N_files). If more jobs than files are needed, keep the number of jobs a multiple of the number of files, so every file is used the same number of times.
3. **Choose `-e` from the events you need**, not from the number of files. Use the measured rate (e.g. 3.75e15 POT per ν_e event in SAND inner volume) and add margin for selection and reconstruction losses.
4. **Normalize with the true POT** from the `Normalization for generated sample` line (or the GHEP weights), especially when there are few events per job.
5. **Check for missing jobs from the outputs** (GHEP/GTRAC present), not from a hand-maintained list.

## How to check a production

- Which file each job used: first line of each GENIE log (`RUNNING gevgen_fnal ... -f <file>,...`). With retries, the last `RUNNING gevgen_fnal` line is the attempt that produced the output.
- Truncated inputs: `grep "is truncated"` in the logs.
- Event counts: GTRAC (`gRooTracker`) can be read with plain ROOT in the `sim2x2_genie_edep.3_04_00.20230912.sif` container. GHEP needs the GENIE libraries, which do not autoload there. `TChain::Add` accepts a wildcard only in the last path component.
