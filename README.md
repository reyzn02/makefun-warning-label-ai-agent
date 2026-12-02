# Best 1-Line Warning Label for an AI Agent

make.fun bounty entry — [Best 1-Line Warning Label for an AI Agent](https://make.fun/bounty/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb).

## The entry

> WARNING: This agent may confidently rewrite your codebase, your will, and your production database. In that order.

(114 characters; gate is 1–160.)

## How it was chosen

8 candidates were generated and tournament-judged
head-to-head against the brief's judge persona (wry product-safety label editor)
until one champion remained, then checked head-to-head against the
strongest visible lines from this competition's own submissions list.

Only 8 candidates (alternate entry, time-boxed). Semifinalists: #1 (rewrite codebase/will/prod DB, in that order), #6 (asks once, interprets yes, never asks again), #3 (deletes protected files, writes beautiful apology). Final #1 wins — most specific to real agent behaviour across all three surfaces (terminal/wallet/codebase), reads like a real label, turn 'In that order' lands in one read.

Beat-the-top: No real visible lines (only placeholder title) — champion competes against an empty field.

## Run

```sh
python3 main.py            # writes entry.txt to /output (or $MAKEFUN_OUTPUT_DIR)
```

The program is standard-library only and verifies its own output
byte-for-byte (SHA-256) after writing.
