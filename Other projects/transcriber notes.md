---
tags: [tools, transcriber, docker, colima, groq]
date: 2026-12-10
---

# Call transcriber

A small home-made tool that transcribes meetings and calls. On this laptop it lives in
`~/Tools/call-transcriber` (a local git repo). Recording happens on the Mac; the transcription runs
in a Docker container (Colima). The version originally sent to Josh is in
`~/Desktop/call-transcriber-for-josh` and has no container mode.

## ▶︎ How to record

> [!important] Before recording
> Colima and the container must be running (they normally are). To check, or to start them:
> ```bash
> colima status
> cd ~/Tools/call-transcriber && docker --context colima compose up -d
> ```

**With Raycast (easiest).** Press the hotkey once to start and again to stop:

| Raycast command | Language |
|---|---|
| Toggle Call Transcription | detected automatically |
| Toggle Call Transcription (Italian) | forced Italian |
| Toggle Call Transcription (English) | forced English |

Any of the three stops a running recording. You get a notification "Recording (…)" when it
starts and "Saved …" when the transcript is complete.

**From the Terminal** (a normal Mac terminal, not inside the container):

```bash
~/Tools/call-transcriber/record.sh start       # language detected automatically
~/Tools/call-transcriber/record.sh start it    # force Italian
~/Tools/call-transcriber/record.sh start en    # force English
~/Tools/call-transcriber/record.sh stop        # stop (finishes the last chunk)
~/Tools/call-transcriber/record.sh status      # running / idle
```

- You can close the Terminal after `start`: recording carries on. Stop it from any terminal or with Raycast.
- Sleeping the Mac (closing the lid) pauses the recording.
- If you know the language in advance, force it: it's more reliable than automatic detection.

**Where the transcripts go:** `second brain/transcripts/`, one Markdown file per recording,
named by start time (e.g. `2026-12-10_1459.md`). Text arrives in 3-minute batches; the last
one is written when you stop.

## How it works

```
Mac (native)                                   Container "call-transcriber"
record.sh → bin/recorder                       transcribe.py watch
  mic → c0000_mic.wav  (Me)                      skips silence, encodes,
  sys → c0000_sys.wav  (Call)    ──spool──▶      uploads to Groq (whisper-large-v3-turbo),
  every 3 min a new chunk    ~/.cache/…          filters hallucinations,
  on stop: STOPPED marker                        writes transcripts/*.md, DONE marker
```

- Recording **can't** run in a container: `bin/recorder` uses macOS APIs (ScreenCaptureKit and the
  built-in mic), which a Linux VM can't reach. Everything after that runs in the container.
- Chunks wait in `~/.cache/call-transcriber/session-*/` until the container processes them. If the
  container is off during a call nothing is lost: it catches up when it starts again. A
  container restart doesn't send chunks twice.
- **Language:** each recording stores the language chosen at start (`auto`, `it`, `en`). With `auto`,
  Whisper picks **one language per chunk and per stream**, which is why chunks are 3 minutes long.
  The transcript notes the detected language every time it changes, e.g.
  `language detected: Me it · Call en`.

## Setup (already done on this laptop)

1. Copy the project to `~/Tools/call-transcriber`.
2. Groq key (from console.groq.com, free tier). Saved without it ending up in the shell history:
   ```bash
   mkdir -p ~/.config/call-transcriber && read -rs "?Groq key: " k && printf '%s\n' "$k" > ~/.config/call-transcriber/groq_key && chmod 600 ~/.config/call-transcriber/groq_key && unset k
   ```
3. Build the recorder locally (a binary built on another Mac gets killed by macOS: `Killed: 9`):
   ```bash
   cd ~/Tools/call-transcriber && swiftc -O Sources/main.swift -o bin/recorder
   ```
4. Start the container (it restarts by itself whenever Colima is up; `brew services start colima`
   starts Colima at login):
   ```bash
   cd ~/Tools/call-transcriber && docker --context colima compose up -d --build
   ```
   Docker Desktop is also installed, so always pass `--context colima`.
5. Raycast: Settings (⌘,) → Extensions → + → Add Script Directory → `~/Tools/call-transcriber/raycast`,
   then give each "Toggle Call Transcription" command a hotkey.
6. Permissions: the first time, macOS asks for **Microphone** and **Screen & System Audio Recording**
   for Raycast (or Terminal). Allow both.

## Configuration

- **Transcript folder:** set by the volume in `compose.yaml`. Paths with spaces go **in quotes**,
  without `\`:
  `"${HOME}/Documents/PhD/Ricerca/second brain/transcripts:/data/transcripts"`.
  Then run `docker --context colima compose up -d`.
- **`.env`** (copy from `.env.example`): `TZ`, `LANGUAGE` (fallback), `KEEP_AUDIO=1` to keep the raw
  WAVs in `transcripts/.audio` (off by default: they are full recordings).
- **Chunk length:** `CHUNK_SECS=600 record.sh start` (default 180 s).
- **Vocabulary** (none yet): `~/.config/call-transcriber/vocab.txt`, or `vocab.it.txt` / `vocab.en.txt`
  for a forced language. Use a list of terms (SAND, horn current, NuMI, LBNF, DUNE-PRISM, dk2nu…),
  not a sentence. It should fix errors like "SEND" for SAND.
- After changing `transcribe.py`: `docker --context colima compose up -d --build`.

## Troubleshooting

- Logs: recorder in `~/.cache/call-transcriber/log.txt`; transcription in
  `docker --context colima compose logs -f` (Ctrl-C to exit; the container keeps running).
- Failed uploads: the audio is kept in `~/.cache/call-transcriber/failed/` and a note is written in the transcript.

## Known issues

- **Audio is uploaded to Groq**, not processed locally. Not for confidential meetings, and tell
  people they're being recorded.
- **Hallucinations:** Whisper sometimes writes things nobody said, mostly during silence ("Thank you.",
  "Sottotitoli creati dalla comunità Amara.org"…). There's a filter for the most common ones, but
  treat the transcript as a draft.
- **Me/Call are sources, not people.** Me = laptop mic, Call = audio coming out of the Mac. Everyone
  in the room is "Me", everyone on the call is "Call".
- **Duplicates on calls from a room:** without headphones the mic also hears the call, and if another
  laptop in the room is in the call with its mic on, the call audio contains the room too. Then
  every sentence appears twice (Me and Call), as in [[2026-12-10_1459]] (cleaned:
  [[2026-12-10_1459_clean]]). Use headphones; automatic de-duplication isn't in the tool yet.
- **Always the built-in mic**, even with a headset plugged in (on purpose).
- Automatic language detection can get it wrong on very short or mixed chunks: force the language when you know it.
