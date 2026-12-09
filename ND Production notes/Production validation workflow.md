---
tags: [nd-production, validation, genie, edep-sim, hadd, spill-build]
date: 2026-12-08
---

# Production validation workflow

A set of checks that follows every event from GENIE to the spill-build. The goal is that no event is lost between steps, or, when one is lost, that we know why. It must be easy to run on any production: copy a config, set two paths, run.

Code: `ND_Production_main/workspace/production_validation/`. It stops at spill-build for now; convert2edepsim-spill-format will come later.

Status (2026-12-09): full `--submit` done on `nominal`, 100 of 100 blocks validated, verdict **OK WITH WARNINGS** (job 116 missing, spill-id overflow; no event lost). After that run the outputs were cleaned up (see "Changes of 2026-12-09").

## What is checked

The full list, taken from the code (`src/check_*.cxx`, `common.h`, `run_block.sh`). For each check: level and the name that appears in the JSON and in `SUMMARY.md`.

### Common to every step (`common.h`)

| check | level | name |
|---|---|---|
| the expected file exists | FAIL | `<tag>_file_missing` |
| the file opens (not zombie) | FAIL | `<tag>_file_unreadable` |
| the file was closed properly (ROOT did not have to recover it) | WARN | `<tag>_file_recovered` |
| the expected tree is in the file | FAIL | `<tag>_tree_missing:<name>` |

### GENIE (`check_genie`), per job

| check | level | name |
|---|---|---|
| job never produced (no GHEP and no GTRAC): the check does not run | WARN | `genie_job_output_missing` (from `run_block.sh`) |
| GHEP and GTRAC exist and open, with `gtree` and `gRooTracker` | FAIL | common |
| N(`gtree`) == N(`gRooTracker`) | FAIL | `n_ghep_ne_n_gtrac` |
| GTRAC `EvtNum == entry` for every event (no holes, no reordering) | FAIL | `gtrac_evtnum_not_entry` |
| GHEP not empty | WARN | `ghep_empty` |
| POT of the file (`gtree` weight) > 0 | WARN | `ghep_pot_not_positive` |

### edep-sim (`check_edep`), per job

Inputs:

| check | level | name |
|---|---|---|
| no GENIE output and no EDEPSIM: the check does not run | WARN | `index_missing_upstream` (from `run_block.sh`) |
| N(passthru) == N(`EDepSimEvents`) | FAIL | `passthru_entries_ne_edep_entries` |

edep-sim log (the last run of the log is used):

| check | level | name |
|---|---|---|
| the log exists | FAIL | `edep_log_missing` |
| `-e` == N_GTRAC (edep-sim was asked to simulate every event) | FAIL | `log_requested_events_ne_n_gtrac` |
| the run finished (`Run ending` + `Number of events`) | FAIL | `log_run_not_finished` |
| processed events == N_GTRAC | FAIL | `log_processed_events_ne_n_gtrac` |
| every event in the log is "Primaries" (KEEP) or "No hits" (DROP) | WARN | `log_events_with_unknown_status` |
| no event with two summaries | WARN | `log_duplicate_event_summaries` |
| if there are drops, `requireEventsWithHits` is on | FAIL | `drops_in_log_but_filter_not_on` |
| run number in the log == expected | WARN | `log_run_id_ne_expected` |
| more than one run in the log | info | `log_n_runs` |

For every event written:

| check | level | name |
|---|---|---|
| `RunId == index + RUN_OFFSET` | FAIL | `runid_ne_expected` |
| `EventId` inside `[0, N_GTRAC)` | FAIL | `eventid_out_of_gtrac_range` |
| `EventId` not duplicated | FAIL | `duplicate_eventid` |
| `EventId` increasing | WARN | `eventid_not_increasing` |
| passthru `EvtNum` == GTRAC[EventId] `EvtNum` | FAIL | `passthru_evtnum_ne_gtrac` |
| passthru identical to GTRAC[EventId] (StdHepN, EvtVtx, PDG, status, P4, exact comparison) | FAIL | `passthru_content_ne_gtrac` |
| exactly one primary vertex | FAIL | `n_primary_vertices_ne_1` |
| `InteractionNumber == entry − 1` | WARN | `edep_interaction_number_not_entry_minus_1` |
| `Reaction` == GENIE `EvtCode` | WARN | `reaction_ne_genie_evtcode` |
| vertex position == `EvtVtx` (m→mm, tolerance `TOL_VTX_MM`) | FAIL | `vertex_position_ne_genie` |
| vertex time == `EvtVtx[3]` (s→ns, `TOL_T_NS`) | FAIL | `vertex_time_ne_genie` |
| primaries == GENIE final state (`StdHepStatus==1`, without pseudo-particles PDG ≥ 2e9): same PDG in the same order | FAIL | `primary_particles_ne_genie_final_state` |
| 3-momentum of every primary == GENIE (GeV→MeV, `TOL_P_MEV`) | FAIL | `primary_momentum_ne_genie` |
| GENIE/Geant4 mass differences per PDG | info | `mass_diff_mev_by_pdg` |

Fate of every GENIE event (file and log together):

| check | level | name |
|---|---|---|
| missing from the file ⇒ marked "No hits" in the log | FAIL | `event_missing_not_explained_by_filter` |
| present in the file ⇒ KEEP in the log | FAIL | `event_in_file_but_not_keep_in_log` |
| no event in the log outside `[0, N_GTRAC)` | FAIL | `log_event_outside_gtrac_range` |
| dropped events per vertex volume and CC/NC | info | `dropped_by_volume`, `n_dropped_cc/nc` |
| the geometry is in the file (needed for the volumes) | WARN | `no_EDepSimGeometry_in_file` |

### hadd (`check_hadd`), per hadd file

| check | level | name |
|---|---|---|
| each of the 10 EDEPSIM inputs exists (`run_hadd.sh` skips the missing ones) | WARN | `input_edepsim_missing` (the example says whether the GHEP is missing too) |
| GENIE exists but EDEPSIM does not ⇒ POT lost | WARN | `pot_lost_because_edepsim_missing` |
| `.pot` == Σ `gtree` weights of the GHEP actually merged | FAIL | `pot_file_ne_sum_ghep_weights` |
| `.pot` present and readable | WARN | `pot_file_missing_or_unreadable` |
| N(passthru) == N(events) in the hadd file | FAIL | `hadd_passthru_entries_ne_events` |
| N_hadd == Σ N of the inputs | FAIL | `n_hadd_ne_sum_inputs` |
| hadd not shorter than the inputs | FAIL | `hadd_has_fewer_events_than_inputs` |
| no duplicated (RunId, EventId) | FAIL | `duplicate_runid_eventid_in_hadd` |
| every event **bit-identical** to its input, in the same order (*) | FAIL | `hadd_event_ne_input_event` |
| passthru of every event identical to the input one, `EvtNum` included | FAIL | `hadd_passthru_ne_input_passthru` |

### spill-build (`check_spill`), per spill file

Structure and parameters:

| check | level | name |
|---|---|---|
| `event_spill_map` present | FAIL | `event_spill_map_missing` |
| N(passthru) == N(events) | FAIL | `spill_passthru_entries_ne_events` |
| size of `event_spill_map` == N(events) | FAIL | `event_spill_map_size_ne_events` |
| no duplicated (RunId, EventId) in the input hadd | FAIL | `duplicate_key_in_hadd_<s>` |
| `.pot` of the hadd readable | WARN | `pot_file_unreadable_<s>` |

For every event:

| check | level | name |
|---|---|---|
| no duplicated event in the spill file | FAIL | `duplicate_event_in_spill_file` |
| the event comes from the hadd | FAIL | `spill_event_not_in_hadd` |
| the event is not found in both samples A and B | FAIL | `event_found_in_both_hadd_samples` |
| content identical to the hadd event apart from **one common time shift** (*) | FAIL | `spill_event_ne_hadd_event` |
| at least one primary vertex | FAIL | `no_primary_vertex` |
| `InteractionNumber == entry` | FAIL | `interaction_number_ne_entry` |
| vertex times non-decreasing | WARN | `vertex_time_decreasing` |
| passthru `EvtNum == EventId` | FAIL | `passthru_evtnum_ne_eventid` |
| passthru `EvtVtx[3]` == vertex time | FAIL | `passthru_vtx_time_ne_vertex_time` |
| passthru identical to the hadd one (time excluded) | FAIL | `passthru_ne_hadd_passthru` |
| the event is in `event_spill_map` | FAIL | `event_not_in_event_spill_map` |
| spill id non-decreasing | FAIL | `spill_id_decreasing` |
| spill id ≥ `1000·k` (belongs to this file) | FAIL | `spill_id_not_from_this_file` |

Per file and per sample:

| check | level | name |
|---|---|---|
| `spillN` < 1000 | WARN | `spill_id_overflow` |
| used events == the first N_used entries of the hadd (not for a reused sample B) | FAIL | `used_events_not_first_entries_of_hadd_<s>` |
| unused events ≤ about one spill (mean + 5σ + 5) | WARN | `unused_events_more_than_one_spill_<s>` |
| `potA`/`pot1` == POT_hadd × N_used / N_hadd | FAIL | `pot_param_ne_hadd_pot_times_used_fraction_<s>` |
| time inside the spill, min/max time shift | info | `min/max_intra_spill_time_ns`, `min/max_time_shift_ns` |

### (*) What "identical event" means (`compareEvents`)

- **For every event:** `RunId`/`EventId`; number of vertices; position and time of every vertex; `Reaction`; `InteractionNumber` (only in hadd: the spill-build rewrites it); for every primary, PDG, `TrackId` and 4-momentum.
- **Only for one event every `1/DEEP_FRACTION`** (default 1 in 100, always the same events):
  - trajectories: ids, parent, PDG, initial momentum, number of points, position and time of every point;
  - hit segments per detector: energy, secondary energy, track length, `PrimaryId`, `Contrib`, position and time of start and stop.
- **hadd:** everything bit-identical.
- **spill-build:** positions bit-identical. Every time must be shifted by the same dt of the event, with a tolerance of 1e-6 ns plus the double rounding, which matters because the times reach ~1e12 ns.

### Not checked

- The physics content of the edep-sim simulation (hits, deposited energies): only the consistency of inputs and outputs is checked. Trajectories and hits are compared only from one step to the next (edep-sim → hadd → spill).
- In the spill-build: the distribution of events per spill (Poisson), the time inside the spill against the beam profile (only recorded as min/max), and that each spill carries `pot_per_spill`.
- convert2edepsim-spill-format: not covered yet.

Every check writes a JSON with PASS / WARN / FAIL. Issues are grouped by type, with a count and up to 10 examples.

## Results: inside the production, summary always up to date

The results are written **inside the production**: `<PROD_BASE>/production-validation/`, next to `run-genie/`, `run-edep-sim/` and the others. This keeps them together with the production they describe. The name is not `run-validation` because ND_Production already has a step with that name.

**`SUMMARY.md` is the file to read.** It is rewritten at the end of **every block**, both with a local `--test` and in every condor job, so it always reflects the blocks validated so far. It contains:
- the verdict and how many blocks have been validated;
- the event funnel GENIE → edep-sim → hadd → spill;
- step by step, what was checked and the result;
- every warning or failure explained: what it means, whether it is a problem, what to do;
- the files in the production: a table per file type (counted per GENIE job or per hadd file, expected, present, missing) and, under it, why the rows differ (see Usage);
- the particles with a different mass in GENIE and Geant4;
- the volumes of the dropped events.

Next to it are `details.md` (all the issues, with examples) and `summary.csv` (one row per file).

All the tables are padded, so the columns are aligned also in the plain text, not only in a markdown viewer.

Output files, all in `<PROD_BASE>/production-validation/`:

| file | content |
|---|---|
| `SUMMARY.md` | the file to read |
| `details.md` | status per step, all issues with examples |
| `summary.csv` | one row per checked file, all the numbers |
| `resolved.env` | full configuration, the only file the jobs read |
| `inventory.json` | files present/missing per type, and the explanations |
| `condor/validate.sub` | the submit file (no condor `.log/.out/.err`: they duplicated `run.log`) |
| `blocks/block_kkkk/` | `genie_*.json`, `edep_*.json`, `hadd_inputs_*.tsv`, `hadd_*.json`, `spill.json`, `run.log`, `.done` |

On `nominal` this is about 10 MB. The parsed edep-sim log is a temporary file of the job.

Implementation details:
- A block counts as validated when it writes `blocks/block_kkkk/.done`.
- The files are written atomically (tmp + rename), because condor jobs can refresh them at the same time. The tmp name comes from `mkstemp`: the first version used the pid, which is not unique across containers (every container starts from the same pid), and 4 of the 100 `nominal` jobs exited with code 1 at the summary refresh. The checks of those blocks were complete.
- `--summary` rebuilds them on request.

## How dropped edep-sim events are attributed to the filter

The first idea was to re-run edep-sim with `requireEventsWithHits false` on 5–10 files: the extra events would have to have 0 hits. **Rejected**: it is only a sample, so it would not catch a problem in the other 990 files.

The solution is the edep-sim log, which covers every file and costs nothing. For every event it prints:

```
% Event Summary for run R event E
%    Primaries 1                ← written to the output
...
% Event Summary for run R event E
%    No hits and /edep/db/set/requireEventsWithHits is true   ← dropped by the filter
```

At the end it prints `% Number of events = N`, and the command line contains `-e N_GTRAC`.

Check on `nominal` file 0:

| | |
|---|---|
| events processed (`-e`, = GTRAC) | 9841 |
| "No hits" in the log | 1491 |
| summaries with Primaries | 8350 |
| `EDepSimEvents` / passthru entries | 8350 / 8350 |

`parse_edep_log.py` turns the log into an EventId → KEEP / DROP_NOHITS list, and `check_edep` compares it event by event with the EventIds in the file. It is a FAIL if:
- an event is missing but is not marked "No hits";
- an event is KEEP in the log but is not in the file;
- the log is truncated or missing.

If a log contains more than one edep-sim run (a job re-run that appended to it), only the last run is used. It is not a warning: the last run goes through all the checks above, so if it is incomplete or does not match the file it is a FAIL. The number of runs is recorded (`log_n_runs`) and `SUMMARY.md` lists these files in an info line (on `nominal`: 548, 569, 570).

## Usage

```bash
cd workspace/production_validation
cp config/template.env config/<production>.env    # set PROD_BASE and LOG_BASE
./validate.sh config/<production>.env --resolve    # names found, files present/missing per step
./validate.sh config/<production>.env --build      # compile the checks inside the container (once)
./validate.sh config/<production>.env --test 0     # one block locally, inside the container
./validate.sh config/<production>.env --submit     # one condor job per block
./validate.sh config/<production>.env --summary    # rebuild <PROD_BASE>/production-validation/SUMMARY.md (also done after every block)
```

- A **block k** is hadd file k: GENIE/EDEPSIM indices `k·HADD_FACTOR … k·HADD_FACTOR+9`, plus spill file k. `nominal` has 100 blocks.
- `config/<production>.env` has only two required lines, `PROD_BASE` and `LOG_BASE`. Everything else is autodetected:
  - sample names per step: the run-* directories, which in `nominal` have a different name at every step (`.genie.`, `.edep.`, `.hadd.`, `.spill.`);
  - number of expected GENIE jobs: number of hadd files × HADD_FACTOR;
  - number of spill files.
- Optional settings in the config:
  - `SAMPLE_A_*` / `SAMPLE_B_*` when there is more than one sample, e.g. fiducial + rock. Same meaning as `ND_PRODUCTION_SAMPLE_A/B` of the spill-build;
  - `RUN_OFFSET_B` (default 1e9) and `REUSE_SAMPLE_B`;
  - `STEPS`, to validate only some steps;
  - `DEEP_FRACTION` (default 0.01, 0 = never, 1 = every event), `DROPPED_VOLUMES`, the tolerances `TOL_VTX_MM`, `TOL_T_NS`, `TOL_P_MEV`;
  - `RESULTS_DIR`, empty = `<PROD_BASE>/production-validation`.
- `--resolve` prints, per sample, the table of the files in the production, the same one as in `SUMMARY.md`. On `nominal`:

  | file     | counted per         | expected | present | missing |
  |----------|---------------------|---------:|--------:|--------:|
  | GHEP     | GENIE job           |     1000 |     999 |       1 |
  | GTRAC    | GENIE job           |     1000 |     999 |       1 |
  | EDEPSIM  | GENIE job           |     1000 |     999 |       1 |
  | EDEP_LOG | GENIE job           |     1000 |    1000 |       0 |
  | HADD     | hadd file (10 jobs) |      100 |     100 |       0 |
  | POT      | hadd file (10 jobs) |      100 |     100 |       0 |
  | SPILL    | hadd file (10 jobs) |      100 |     100 |       0 |

  Under it, "why the rows differ", one note per row (or pair of rows) that does not match:
  - **GHEP, GTRAC, EDEPSIM**: job 116 never produced GENIE output, so there was nothing to simulate;
  - **EDEP_LOG vs EDEPSIM**: one more log than EDEPSIM because the edep-sim job of 116 was launched anyway, and its log says that the GTRAC does not exist;
  - **HADD, POT vs EDEPSIM**: an EDEPSIM is missing but no hadd file is: `run_hadd.sh` merges the files of the group that exist, so hadd file 11 (jobs 110–119) has 9 of 10 inputs. A missing job makes a hadd file smaller, not missing, and its POT counts only the merged GHEP.

  The notes are generated for any production, not written for `nominal`: they also cover GHEP without GTRAC, GENIE without EDEPSIM (events **lost**, re-run edep-sim), EDEPSIM without log, a missing hadd file and a hadd file without `.pot`. They are saved in `inventory.json`.
- `pv.py resolve` writes `<PROD_BASE>/production-validation/resolved.env`. That is the only file the jobs read, so every job runs with exactly the same configuration.

`config/nominal.env`:
```
PROD_BASE=/storage/gpfs_data/neutrino/users/gsantoni/beam_monitoring/data/productions_beam_monitoring/nominal
LOG_BASE=/storage/gpfs_data/neutrino/users/gsantoni/beam_monitoring/data/log_beam_monitoring/nominal
```

## Container

`sim2x2_ndlar011.sif`, from `workspace/containers/`. It contains:
- ROOT 6.28/06 with PyROOT;
- `libTG4Event` (`$LIBTG4EVENT_DIR=/opt/generators/libTG4Event`);
- GENIE, dk2nu, edep-sim;
- Python 3.11 (no uproot).

It is **the container that produced the files**, so the `TG4Event` and `gRooTracker` classes are exactly the ones written in them. The checks are C++ executables compiled inside the container (`src/build.sh`), linked against the MakeProject `libTG4Event`. As in `run_spill_build.sh`, edep-sim's own lib is removed from `LD_LIBRARY_PATH` to avoid a second `TG4Event` dictionary.

On this host apptainer does not mount GPFS by default, so `validate.sh --test` binds the paths explicitly. The condor jobs use `+SingularityImage` like the production `.sub` files.

## Layout

```
workspace/production_validation/
├── validate.sh               entry point
├── config/                   template.env, nominal.env, one .env per production
├── bin/pv.py                 config resolution + inventory (host), summary
├── bin/run_block.sh          all checks of one block (inside the container)
├── bin/parse_edep_log.py     per-event KEEP / DROP_NOHITS from the edep-sim log
├── src/common.h, check_{genie,edep,hadd,spill}.cxx, build.sh  → build/
└── bin/summary.py             SUMMARY.md / details.md / summary.csv

<PROD_BASE>/production-validation/   SUMMARY.md, details.md, summary.csv, resolved.env, inventory.json,
                                     blocks/block_kkkk/*.json|hadd_inputs_*.tsv|run.log|.done, condor/validate.sub
```

## Things found while reading the code / the `nominal` production

- **GENIE index 116 is missing** (no GHEP, no GTRAC, no EDEPSIM), so hadd file 11 has 9 inputs instead of 10. It is reported as WARN (job never produced), not FAIL. The edep-sim log of 116 exists: it was launched with an empty `-e` and ends with `GTRAC ... does not exist`.
- `nominal` spills were built with **`overlaySinglesIntoSpillsSorted.C`** (`ND_PRODUCTION_USE_NU_TOF=0` in `launch_spill_build.sh`), not with the TOF version. The two write the POT with different names (`pot1/pot2` vs `potA/potB`); `check_spill` handles both.
- **Possible spill-id collision.** Global spill id = `1000·fileId + spillN`. A `nominal` hadd file has 7.5e16 POT, and the default `ND_PRODUCTION_SPILL_POT` is 5e13, which gives about 1500 spills per file. The ids of file k would then overlap with those of file k+1. The check gives a WARN if `spillN ≥ 1000`. **Confirmed** in block 0 (`spillN` up to 1498); details in the next section.
- The spill-build finds the GHEP entry as `runId_ghepOffset[RunId] + EventId`. This assumes that edep-sim's `EventId` is the GTRAC/GHEP entry. The edep check verifies it, and it is confirmed.
- The spill-build comment says the `InteractionNumber` should be the entry in the `DetSimPassThru/gRooTracker`. The code sets it to `evt_it_A + evt_it_B`, which should be the same. This is checked explicitly and confirmed.

## Spill-id overflow in detail

The spill-build gives each spill the id `globalSpillId = 1000 × fileId + spillN`. Here `fileId` is the hadd/spill file index and `spillN` is the spill number inside that file. This works only with **at most 1000 spills per file**.

In `nominal`: spills per file = POT per hadd file / POT per spill = 7.5e16 / 5e13 ≈ **1500**. The check found `spillN` up to 1498. The ids then run into the next file:

| spill id | file 0 | file 1 | file 2 |
|---|---|---|---|
| 0 – 999 | spill 0–999 | | |
| 1000 – 1498 | spill 1000–1498 | **spill 0–498** | |
| 1499 – 1999 | | spill 499–999 | |
| 2000 – 2498 | | spill 1000–1498 | **spill 0–498** |

So spill id 1200 means spill 1200 of file 0 *and* spill 200 of file 1.

**Why nothing breaks today.** The pair (file, spill id) is unique, and every step works one file at a time:
- the spill-build writes the id into `event_spill_map`;
- `convert2edepsim_spill_format` groups the events of **one** file by spill id, with unique ids inside the file;
- sandreco (`genie_reader.cpp`) and CAFMaker (`FillTruth.cxx`) link the MC truth through `RunId × 1e6 + EventId` of the single **interaction**, never through the spill id. RunId is the GENIE index, so that key is unique.

**But the file is not written anywhere in the event.** The convert sets `spill->RunId = -1` and `spill->EventId = spillId` (`convert2edepsim_spill_format.cpp:96-97`): the file part of the pair exists only in the file name. As soon as spills leave their file, they collide. Examples:
- a `TChain` or `hadd` of several convert/sandreco outputs;
- an analysis that collects spills from many files in a map keyed by `EventId`;
- comparing spills between steps or productions by id alone.

There would then be two spills with `RunId = -1, EventId = 1200`, different, and nothing to tell them apart. It is still to check whether any multi-file analysis (e.g. `lblpwgtools` over a whole `CAF.flat/0000000`) identifies spills by this id.

**Related effect.** Spill time = `spillN × 1.2 s`. With 1500 spills per file the last one is at ~1800 s ≈ **1.8e12 ns** (`max_time_shift_ns` in the check), where a double resolves only ~1e-4 ns. This is the time-precision problem of [[SAND mc mismatch in run-cafmaker]]; both come from too many spills per file.

**Possible fixes:**
1. Change the spill-build formula, e.g. `100000 × fileId + spillN`. It is one line and does not change the physics; with an `int` it is fine up to ~21k files. This is the real fix for the ids.
2. Fewer POT per hadd file (smaller `HADD_FACTOR`). It also reduces the absolute times, but changes how the production is organised.
3. Do **not** change `ND_PRODUCTION_SPILL_POT`: it would change the pile-up per spill, i.e. the physics.
4. Until it is fixed, always identify a spill by (file, id), never by the id alone.

For the times, the real fix is to save them relative to the spill start (a TODO in [[SAND mc mismatch in run-cafmaker]]).

## Assumptions (verified at the first run)

There is no edep-sim source in the container, so these conventions were assumed and then checked on `nominal`:
- `EvtVtx` is in m and s: **confirmed**;
- GTRAC `EvtNum == entry`: **confirmed**;
- `InteractionNumber == EventId` in edep-sim: **wrong**. It is the output entry − 1 (checked on all 8350 events of file 0: −1, 0, 1, …, an off-by-one counter of written events, not linked to the GENIE entry). The spill-build overwrites it with the entry. `check_edep` now checks this relation: WARN if it fails, and `n_interaction_number_eq_entry_minus_1` / `n_interaction_number_other` in the JSON (the old `_unset` / `_eq_eventid` counters are gone).

The JSON reports the maximum deviations (`max_dvtx_mm`, `max_dt_ns`, `max_dp_mev`, plus `max_dekin_mev` and `max_dmass_mev` as info), so it is easy to tell a convention from a bug. There is no energy check any more (see below).

### First test (block 0, index 0)

- Log: 9841 requested and processed, 8350 kept, 1491 "No hits". **Every drop is attributed to the filter.**
- Vertex (m→mm, s→ns) and 3-momentum (GeV→MeV) agree with GENIE, and the passthru is aligned. So **EventId = GENIE entry is confirmed**.
- The test itself had to be fixed in four places:
  - **`InteractionNumber` is not the EventId in edep-sim.** The first test showed -1 on event 0; a later direct read showed that it is output entry − 1 for every event (-1, 0, 1, …). Only the spill-build sets it to the entry. It is now only counted at the edep step.
  - **GENIE pseudo-particles** (`2000000101`, nuclear binding energy) have status 1 but are not tracked by Geant4. They are now excluded from the primaries comparison and counted (`n_genie_pseudoparticles_skipped`).
  - **Λc⁺ (4122), ΔE ≈ 1 MeV.** The 3-momentum is the same, but Geant4 and GENIE use different masses. At first it stayed a WARN (`primary_energy_mass_convention`); the energy check was later removed (see the next section).
  - **`EvtCode` was read as empty.** Switching the branches of the split TObjString off and on again did not work, so the GTRAC is now read with all branches on.
- Building outside cling: the MakeProject headers of `libTG4Event` use unqualified `string`/`vector`, so `common.h` adds `using std::...` before including them.

### First full block (block 0) and changes after it

Result: no event lost or altered.
- **edep:** 98,761 GENIE events → 84,083 in edep-sim. The 14,678 dropped events (14.9%) are all from `requireEventsWithHits`. 94% of their vertices are in `volDetEnclosure_PV` and 6% in `volEmptyTagger_PV` (to understand).
- **hadd:** identical to its inputs.
- **spill:** 84,076 events used, 7 unused (the tail that does not fill a whole spill). `potA = POT_hadd × used/total` is correct.
- **Spill-id overflow (WARN).** 7.5e16 POT per hadd file / 5e13 POT per spill ≈ 1500 spills per file. The global id `1000·file + spillN` then overlaps with the next file. Inside a file everything is consistent; across files a spill id is ambiguous. It has the same cause as the ~1e12 ns absolute times of [[SAND mc mismatch in run-cafmaker]].
- **Bug in the check:** the hadd POT file is `<name>.<idx>.pot`, not `.POT.pot`. Fixed.
- **Speed.** The full comparison of every trajectory point and hit read ~23 GB per step and per block (~8–10 min each). Replaced by `DEEP_FRACTION` (default 0.01):
  - ids, vertices, primaries and passthru are compared for every event;
  - trajectories and hits are compared for one event every 100 (deterministic).
- **Energy check: removed.** edep-sim gives Geant4 the GENIE 3-momentum, which is checked and identical to ~1e-8 MeV, and Geant4 uses its own mass.
  - With the same p, both E and E_kin differ by at most |Δm|: about 0 for slow particles, about Δm for relativistic ones. A Λc⁺ (Δm = 1.56 MeV) has ΔT = 0.13 MeV at 1 GeV and 1.1 MeV at 8 GeV.
  - So comparing energies adds nothing to the momentum check. A first attempt with kinetic energy still gave WARNs on Λc⁺, for exactly this reason.
  - The mass differences are only recorded, per PDG, in `mass_diff_mev_by_pdg`, and shown in `SUMMARY.md`:
    - values identical in every file are mass-table differences: Λc⁺ 1.56, Σc 1.07 / 0.6, D 0.23–0.34, K 0.056–0.077 MeV;
    - photons (≈ 0.5 MeV) are rounding of the GENIE 4-vector, because m = √(E²−p²) amplifies it;
    - nuclei vary from event to event (C-12 1.8–2.8 MeV), probably because the 4-vector includes the excitation energy.
- **`SUMMARY.md`.** It is written automatically at the end of every block (`--test` and condor), and `--summary` can rebuild it. It contains the verdict, the event funnel, and every warning explained (meaning, whether it is a problem, what to do), together with `details.md` and `summary.csv`. It covers only the finished blocks, so it also works after a single `--test`.
- **Results moved inside the production** (`<PROD_BASE>/production-validation/`); the old `workspace/production_validation/results/` no longer exists.
- **Inventory explanations.** The `why:` lines under the `--resolve` table, also in `SUMMARY.md` (see Usage).

## Changes of 2026-12-09

After the full `--submit` on `nominal`:
- **No condor `.log/.out/.err`.** `.out` was identical to `run.log` (`run_block.sh` already tees everything there), `.err` was always empty. A job that dies before the end is still visible: its block has no `.done` and `SUMMARY.md` lists it as not validated. The 300 files of the `nominal` run were removed.
- **No more `log_contains_multiple_edepsim_runs` WARN** (see the edep-sim log section). Old results that still contain it are read without it, so `SUMMARY.md` gives the same verdict whatever version produced a block.
- **No more `edeplog_*.tsv` and `dropped_*.tsv` in the results** (~420 MB of the ~790 MB on `nominal`). Nobody reads them: the verdict is in the JSON. The volume/CC/NC counts of the dropped events are now in `edep_*.json`. The parsed log is a temporary file of the job. `check_edep --dropped <tsv>` still writes the per-event table, for debugging (e.g. step 4 below). The old TSVs of `nominal` are removed when a block is validated again; until then `summary.py` reads the volumes from them.
- **"Why the counts differ" rewritten**: `SUMMARY.md` now shows the table of the counts it explains (before, it only listed the missing files, so the explanation referred to numbers that were not there).
- **Padded tables** in `SUMMARY.md`, `details.md` and `--resolve`.
- **Bug fixed**: the tmp file of the summary (see Implementation details).

## Next steps

1. Re-run `--submit` on `nominal` to have every block in the new format (it removes the old TSVs). Optional: the current `SUMMARY.md` is already correct.
2. Measure the memory of one block and set `request_memory` in the condor submit (now commented out).
3. The other beam-monitoring productions (`horn_current_pos`, `horn_current_neg`, `ccqe`).
4. Understand the vertex volumes of the dropped events (94% `volDetEnclosure_PV`).
5. Possibly propose the spill-id fix (`100000 × fileId + spillN`) to the spill-build maintainers.
6. Add the convert2edepsim-spill-format step: Σ events per spill == spill-build entries, conservation of primaries, trajectories and hits per spill, no `TrackId` / `Contrib` collisions after renumbering.
