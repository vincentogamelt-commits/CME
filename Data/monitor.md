---
tags: [data, tool]
---

# monitor.py — live progress monitor

Tails live test output in a separate terminal. Shows elapsed time, phase markers, ETA from cached prior runs.

## File location
`C:\Users\vince\trading\monitor.py`

## Usage
```bash
python C:\Users\vince\trading\monitor.py            # auto-find newest test output
python monitor.py SCRIPT.py                         # most recent run of SCRIPT.py
python monitor.py --list                            # list recent outputs
```

## What it shows
- Elapsed-time prefix per line: `[+1m23s]`
- Phase markers (`[fetch]`, `[build]`, `[OK]`) colored
- Per-phase duration on transitions
- ETA bar based on cached prior run times (per script)
- Done detection: file size stable 5+ seconds → declare complete

## How
Tails `%TEMP%\claude\**\tasks\*.output` (the background-bash output files). Recommends scripts use `python -u` for unbuffered streaming.

## Why
When tests run in background bash, terminal output isn't visible. Monitor surfaces live progress without blocking the main work.

## Related
[[scid_fast]] · [[Sierra Chart Setup]]
