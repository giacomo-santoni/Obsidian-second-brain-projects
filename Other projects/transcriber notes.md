# Call transcriber

Hey Josh, this is the little tool I use to transcribe meetings and calls. It's rough
and home-made, so read the "Known issues" section before you rely on it.

## How it works

1. You press a Raycast hotkey (or run the script) to start recording.
2. A small Swift program (`bin/recorder`) records two audio streams at the same time:
   - **mic**: your laptop's built-in microphone, labelled **Me**
   - **sys**: whatever your Mac is playing (Zoom, Teams, etc.), labelled **Call**
3. Every 10 minutes it cuts the audio into a chunk. `transcribe.py` skips silent
   chunks, compresses the rest and uploads them to **Groq's Whisper API**
   (`whisper-large-v3-turbo`) to be transcribed.
4. The text is added to a Markdown file in `~/Transcripts/`, named by start time
   (e.g. `2026-11-19_1531.md`), with timestamps and a Me/Call label on each line.
5. Press the hotkey again to stop. It finishes the last chunk and sends you a
   notification when the file is saved.

## Setup

You need: a Mac on **macOS 15 or later** with Apple Silicon, Homebrew, and a free Groq account.

```bash
brew install ffmpeg python
```

1. **Put the folder somewhere permanent**, e.g. `~/Tools/call-transcriber`. Don't move it
   afterwards, because the Raycast script finds `transcribe.py` relative to its own location.

2. **Groq API key.** Make one at console.groq.com (the free tier is enough), then:
   ```bash
   mkdir -p ~/.config/call-transcriber
   echo "YOUR_KEY_HERE" > ~/.config/call-transcriber/groq_key
   chmod 600 ~/.config/call-transcriber/groq_key
   ```

3. **Vocabulary (optional but helps).** `config/vocab.example.txt` is my list of NOvA and
   physics terms. Whisper uses it as a hint so it spells "NuMI", "δCP" and similar correctly.
   Copy it and edit it to suit you:
   ```bash
   cp config/vocab.example.txt ~/.config/call-transcriber/vocab.txt
   ```

4. **Recorder binary.** `bin/recorder` is already built for Apple Silicon. If macOS
   blocks it, or you'd rather build it yourself, run this from the folder:
   ```bash
   swiftc -O Sources/main.swift -o bin/recorder
   ```

5. **Raycast.** In Raycast go to Settings → Extensions → Script Commands → Add Directory,
   choose the `raycast/` folder, then give "Toggle Call Transcription" a hotkey.
   You can also skip Raycast and run `python3 transcribe.py run` in a terminal,
   then press Ctrl-C to stop.

6. **Permissions.** The first time you run it, macOS asks for **Microphone** and
   **Screen & System Audio Recording** permission (for Raycast, or for Terminal if you
   run it from there). Allow both. If you get "Recorder failed to start", this is
   almost always the reason.

Logs are in `~/.cache/call-transcriber/log.txt`.

## Known issues (please read)

- **Your audio is uploaded, not processed locally.** Each chunk goes to Groq's
  servers for transcription. Don't use it for anything confidential, and it's polite
  to tell people they're being recorded. If a chunk fails to upload, its audio is kept
  in `~/.cache/call-transcriber/failed/` so nothing is lost.

- **It sometimes writes words nobody said.** Whisper is known to "hallucinate", mostly
  during silence, background noise or quiet speech. You might see stray phrases like
  "Thank you." or "you", repeated lines, or random words in the middle of a sentence.
  There's a basic filter for the most common ones, but it doesn't catch them all.
  Treat the transcript as a good draft, and check anything important against your memory
  or the audio.

- **In-person meetings: everyone is "Me".** Speakers are labelled by where the audio
  comes from, not by who is talking. Anything the laptop mic hears is labelled "Me",
  so if you're in a room with people, they all come out as "Me". Only people on a call
  (whose audio comes out of your computer) are labelled "Call", and on a call with
  several people they're all just "Call". **At the moment there's no way to tell
  individual people apart.**

- **It always uses the built-in mic**, even if you have headphones or a headset mic plugged
  in. This is on purpose (so the input doesn't jump around), but it means your headset mic
  isn't used.

- **Raw audio is kept.** The Raycast script sets `KEEP_AUDIO=1`, which saves every WAV
  file to `~/Transcripts/.audio` (I was using it for debugging). This takes up disk space
  and is a full recording of the conversation. Delete that line in
  `raycast/toggle-call-transcription.sh` if you don't want it.

- **Transcripts appear in 10-minute batches**, not live. You can change this with the
  `CHUNK_SECS` environment variable.

- English only by default (`LANGUAGE=en`).
