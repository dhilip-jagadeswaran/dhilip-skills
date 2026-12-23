---
name: reel-analytics-loop
description: >-
  Logs and reviews Instagram Reels performance and turns it into the next
  video brief. Use when the user wants a tracking sheet, a weekly analytics
  review, send/save/watch-time benchmarks, Trial-Reels comparison, or a
  kill/keep decision for a format or series. Pairs with reel-hook-lab.
metadata:
  version: "1.0"
includes:
  - scripts/**
---

# Reel Analytics Loop

Views are vanity. This skill tracks what Instagram ranks on - **sends, saves, watch time, follows** - normalised per 1K views, compared against your own rolling median, and converts the result into one concrete decision per week.

## What this gives you

- **Metric map** and benchmark context (below).
- **`reel_log.py`** - append posts to a CSV log, then get per-format/topic summaries, rolling medians and above/below verdicts: [scripts/reel_log.py](./scripts/reel_log.py).

## Metric map (Reels Insights, 2026)

| Metric | Maps to | Notes |
|---|---|---|
| Views | all appearances incl. repeats/loops | since Apr 2025 "views" replaced impressions |
| Reach / accounts reached | unique accounts | reach still counts uniques |
| Non-follower % | discovery | the share of reach from people who don't follow you |
| Watch time / avg watch time | ranking (watch) | absolute seconds matter more than % completion |
| Skip rate (3s) | hook quality | share who skip in the first 3 seconds |
| Sends / shares | ranking (#1) | compute sends per 1K views |
| Saves | ranking (#2) | saves per 1K |
| Likes, comments | ranking (lower) | comments still drive community |
| Profile visits, follows | conversion | follows per 1K |

Derived columns (the only ones worth comparing): `sends_per_1k`, `saves_per_1k`, `follows_per_1k`, `avg_watch_s`.

Benchmark context (do not mix methodologies):
- Reels ER ~0.52% in 2025; carousels ~0.55% `[Study n=67.5M posts]` Socialinsider, Feb 2026.
- Reels saves/post by size: 1 (1–5K followers) → 7 (10–50K) → 96 (100K–1M) `[Study]` same.
- No public median for send rate per Reel exists - your own baseline is the benchmark. `[Practitioner]`

## Workflow

### 1. Create the log
```bash
python scripts/reel_log.py init --csv reels.csv
```
Columns: date, url, series, style, hook_type, length_s, topic, trial, views, nonfollowers_pct, avg_watch_s, sends, saves, likes, comments, profile_visits, follows.

### 2. Log each post within 48h, re-check at day 7
```bash
python scripts/reel_log.py add --csv reels.csv --date 2026-12-22 ^
  --url https://www.instagram.com/reel/XXXX/ --series linux-fs --style S9 ^
  --hook-type misconception --length 68 --topic kernel-interfaces --trial no ^
  --views 1200 --nonfollowers 74 --avg-watch 18.5 --sends 21 --saves 34 ^
  --likes 60 --comments 5 --profile-visits 9 --follows 3
```
Insights keep ~90 days - log early or the data is gone.

### 3. Weekly review
```bash
python scripts/reel_log.py report --csv reels.csv --window 8
```
Read it as: each post's sends/saves/follows per 1K vs the rolling 8-week median, grouped by style/topic, with a KEEP / WATCH / CUT verdict.

### 4. Decide, in writing
One decision per week, recorded in the rotation log:
- **KEEP**: format beats the median on sends AND watch time on 2–3 consecutive posts.
- **WATCH**: one metric up, one down - run one more.
- **CUT**: after 6–10 attempts nothing beats the median on both - retire the format, keep the topic.
- **CONVERT**: a winner with high saves → make the carousel companion (`carousel-companion`).

### 5. Feed the next brief
The next video's hook intent and format come from the KEEP list, not from taste. Hand them to `reel-hook-lab` and the style rotation in `MASTER-VIDEO-STYLES.md`.

## Trial Reels rules
- Trials go to non-followers only; they almost always get less reach. Compare **trial vs trial**, never trial vs normal.
- One variable per test; identical caption/tags.
- Minimum ~200 views per trial; wait 24–72h.
- Judge on skip rate, avg watch time, sends - then promote the winner.

## Output format

```markdown
## Weekly review: <date range>
- Posts logged: N | best: <url> (sends/1K …)
- Median sends/1K: … | this week: …
- KEEP: <format>  WATCH: <format>  CUT: <format>
- Next brief: <topic>, hook intent <…>, style <S#>
```

## Failure modes
- **Comparing to industry averages** instead of your own median - different methodologies (Socialinsider vs Hootsuite) disagree by 5×.
- **Judging by views/likes** - the ranking signals are sends, saves, watch time.
- **Averaging trials with normal posts** - they are different populations.
- **One-post decisions** - a single spike is noise.
- **No baseline yet** - with < 8 posts, only absolute observations ("saved 34 times") are meaningful.
- **Mixing ER definitions** - always recompute rates yourself from raw counts.
