---
tags: [debug, dcache, pnfs, fermilab, cnaf, scp, rsync]
date: 2026-11-28
---

# scp neutrino01 → gpvm interrupted: resume without copying everything again

## Error

A remote-to-remote `scp -r` (neutrino01 → dunegpvm01) stopped halfway:

```
Connection to bastion.cnaf.infn.it closed by remote host.
client_loop: send disconnect: Broken pipe
Connection to 131.154.161.32 closed by remote host.
client_loop: send disconnect: Broken pipe
Connection to dunegpvm01.fnal.gov closed by remote host.
client_loop: send disconnect: Broken pipe
lost connection
```

## Cause

With recent OpenSSH, a remote-to-remote `scp` **routes the data through the Mac** (`-3` mode). If the Mac sleeps or its network drops, all three connections close together: the bastion, neutrino01 and the gpvm.

`scp` can't resume. The last file it was writing is probably **truncated** on `/pnfs`.

## Fix 1: rsync from dunegpvm01 inside tmux (recommended)

`rsync` can't copy between two remote hosts, so run it on one of them. On dunegpvm01:

```bash
tmux new -s copia
```

Dry run first (`-n`). It lists missing files and files whose size differs. A file that differs but already exists on `/pnfs` is the truncated one, so `rm` it. dCache is write-once (see [[scp to pnfs Permission denied]]).

```bash
rsync -avn --size-only -e "ssh -J gsantoni@bastion.cnaf.infn.it" gsantoni@neutrino01:<SRC>/0000000 /pnfs/dune/persistent/users/gsantoni/.../CAF.flat/
```

Then copy only what is missing:

```bash
rsync -av --ignore-existing -e "ssh -J gsantoni@bastion.cnaf.infn.it" gsantoni@neutrino01:<SRC>/0000000 /pnfs/dune/persistent/users/gsantoni/.../CAF.flat/
```

- Detach with `Ctrl-b d`. Reattach with `tmux attach -t copia`.
- Leave **no trailing `/`** after `0000000`, so you get `CAF.flat/0000000/...`, the same layout as `scp -r`.
- **Don't use `--inplace` or `--append`**: they fail on `/pnfs`.
- Reverse direction (neutrino01 → gpvm) needs a FNAL Kerberos ticket on neutrino01 (`kinit gsantoni@FNAL.GOV`).

## Fix 2: scp only the missing indices, through the Mac

Script that puts all the missing indices into **one** `scp`, so you authenticate only once:

```bash
#!/bin/bash
# copia_mancanti.sh: copy only the missing indices from neutrino01 to dunegpvm01

SRC_HOST="gsantoni@neutrino01"
SRC_DIR="/storage/gpfs_data/neutrino/users/gsantoni/beam_monitoring/data/productions_beam_monitoring/horn_current_neg/run-cafmaker/sand_events_horncurrentneg_FHC.caf.sand.full.sandstt1/CAF.flat/0000000"
DST="gsantoni@dunegpvm01.fnal.gov:/pnfs/dune/persistent/users/gsantoni/beam_monitoring/data/sandreco_v1.2.1/horn_current_neg/CAF.flat/0000000/"

IDX="0 1 4 8 9 10 15 16 18 23 24 25 26 27 28 31 34 37 41 42 48 49 51 52 53 54 56 58 59 66 67 72 73 74 75 77 80 83 84 91 94 98"

# Filename pattern. Files look like ...sandstt1.0000020.CAF.flat.root
# %07d = index zero-padded to 7 digits
PATTERN='*.%07d.*'

SOURCES=()
for i in $IDX; do
  SOURCES+=("${SRC_HOST}:${SRC_DIR}/$(printf "$PATTERN" "$i")")
done

echo "Copying ${#SOURCES[@]} indices..."
caffeinate -i scp -3 -r -o ServerAliveInterval=30 -o ServerAliveCountMax=10 "${SOURCES[@]}" "$DST"
```

- The `*` is quoted, so neutrino01 expands it, not the Mac.
- `caffeinate -i` keeps the Mac awake. `ServerAliveInterval` keeps idle connections from dropping.
- Before you start, `rm` on the gpvm any index that is already on `/pnfs` but truncated.
- If a pattern matches nothing, `scp` reports an error for that index and moves on. Check with `ls` at the end.

## Prevention

In `~/.ssh/config` on the Mac:

```
Host *
    ServerAliveInterval 30
    ServerAliveCountMax 10
```

For long transfers, prefer tmux on one of the two hosts rather than going through the Mac.

## Related
- [[scp to pnfs Permission denied]]
- [[Beam monitoring]]
