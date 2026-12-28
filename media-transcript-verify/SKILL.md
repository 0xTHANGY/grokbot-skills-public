---
name: "media-transcript-verify"
description: "Use this when transcribing X Spaces, livestreams, or long videos locally and generating summaries, to mechanically catch dropped speech gaps, Whisper hallucination loops, misspelled tickers, and format violations before delivery."
---
# Media Transcript & Summary Verification

Run this verification gate after every local Whisper transcription and summary before sending results to the user.

## 1. Run the Mechanical Gate
```bash
python3 <workspace>/verify_space_output.py \
  --transcript <path/to/transcript.md> \
  --summary <path/to/summary.md> \
  --config <workspace>/config.json \
  --seen <workspace>/seen.json \
  --max-gap-sec 20
```
- Exit code `0`: proceed to delivery and update `seen.json`.
- Exit code `1`: inspect the JSON `errors` list and repair each failing check below.

## 2. Targeted Repair Playbook
- **`transcript.gaps` (timestamp gap >= 20s)**: Extract only the missing audio slice with `ffmpeg -ss <start> -to <end>` and re-transcribe that slice with `faster-whisper` using `beam_size=5` (with VAD toggled opposite the first pass). Patch confirmed speech back into `transcript.md`; if the window is genuinely silent/music, note it and continue.
- **`transcript.hallucination_loop` (repeated line 3+ times)**: Deduplicate the hallucinated loop or re-transcribe that 30-second window with `beam_size=5` and `condition_on_previous_text=False`.
- **`summary.ticker_correction`**: Replace every flagged misspelled ticker with the canonical spelling from `config.json` (`ticker_corrections`), and add any newly discovered ASR misspellings to `config.json` so future runs catch them automatically.
- **`summary.bold_entities` / `summary.plain_language_closing` / `summary.chinese`**: Fix formatting so key project names and tickers are bolded (`**Name**`), prose is concise Chinese, and the final line starts with `大白话：`.

## 3. Re-verify
Re-run `verify_space_output.py` until exit code `0` (max 2 repair rounds). If a non-silent gap still cannot be recovered, deliver with a one-line warning naming the exact timestamp range.
