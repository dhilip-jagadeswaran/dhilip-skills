---
name: reel-hook-lab
description: >-
  Writes, scores and A/B-tests the first 3 seconds of Instagram Reels. Use when
  the user needs hook variants, a stronger opening line or first frame, a hook
  score before publishing, or a Trial-Reels test plan to compare hooks. Works
  for faceless tech/Linux/developer explainers (@thelinux.dev) and any Reels
  channel.
metadata:
  version: "1.0"
includes:
  - scripts/**
---

# Reel Hook Lab

The first 3 seconds decide whether a viewer stays, and skip rate in that window is now a first-class Instagram metric. This skill writes hooks, scores them deterministically, and tests them on cold audiences with Trial Reels.

## What this gives you

- **Hook formulas** by intent (below) with examples from our niche.
- **A scoring rubric** and a linter: [scripts/hook_lint.py](./scripts/hook_lint.py).
- **A Trial Reels A/B protocol** that compares hooks fairly.

## Workflow

### 1. Pin the payoff first
Write one sentence: what the viewer will know or be able to do by the end. A hook that promises more than the video delivers causes drop-off exactly where ranking measures it. If the payoff is weak, fix the idea before the hook.

### 2. Write 3 variants, one per intent
Pick three different intents - never three rewordings of the same line:

| Intent | Formula | Example |
|---|---|---|
| Misconception | "<belief> is wrong: <truth>." | "Your CPU has never seen a line of C." |
| Stakes | "<innocent action> can <costly outcome>." | "One rm in /tmp can kill a running app." |
| Hidden mechanism | "Everyone runs <cmd>. Nobody sees <N> steps." | "gcc is not one program. It's four." |
| Contrast | "<A> vs <B>: the difference is <one word>." | "Threads vs processes: one address space." |
| Question | "Why does <observable> happen when <trigger>?" | "Why is /proc/cpuinfo 0 bytes and full of text?" |
| Command | "`<cmd>` explained line by line." | "`ls -li` explained: the number nobody reads." |
| Number | "<N> <things> that <surprise>." | "3 folders that use 0 bytes on disk." |
| Open loop | "Wait for the last byte - it explains everything." | use sparingly; must resolve |

Rules for every variant:
- <= 12 words on screen, <= 125 characters with the keyword inside.
- Spoken and shown: the first frame already carries the hook text; no logo, no "in this video", no intro.
- Concrete noun + a promise the video keeps.

### 3. Score before shooting
```bash
python scripts/hook_lint.py --text "Your CPU has never seen a line of C." --keyword C --payoff "compiler pipeline"
python scripts/hook_lint.py --file hooks.txt --json
```
It checks length, cliches, keyword presence, specificity, question/number signals, and whether the payoff terms appear. Fix code errors and justify warnings.

### 4. Test on cold audiences with Trial Reels
- Same video body, same caption, same cover style - **only the first 3 seconds change** (and the hook text on the frame).
- Publish both as Trial Reels; they go to non-followers only and show metrics after ~24h.
- Compare **trial vs trial**, never trial vs normal Reel (trials almost always get less reach).
- Wait 24–72h, need at least ~200 views per trial before judging.
- Judge on: skip rate (3s), average watch time, sends, likes - not total views.
- Winner → "Share to everyone". Loser's pattern goes into the ledger anyway.

### 5. Log the result
Append to the hook ledger (see `reel-analytics-loop`): date, video, variant text, intent, skip rate, avg watch time, sends, verdict. After 8–10 tests, keep the 2 intents that win for this audience.

## Interpreting skip rate
- < 40% 3-second view rate (i.e., most people skip) = weak hook `[Practitioner]`
- > 80% = strong `[Practitioner]`
These are heuristics - compare to your own rolling median.

## Output format

```markdown
## Hook lab: <working title>
- Payoff: <one sentence>
- A (<intent>): "<hook>" - lint <score>/100
- B (<intent>): "<hook>" - lint <score>/100
- C (<intent>): "<hook>" - lint <score>/100
- First-frame visual: <what is on screen at 0.0s>
- Test plan: Trial Reels A vs B, judge at 72h on skip rate, avg watch time, sends
```

## Failure modes
- **Hook promises a different video** - viewer stays 3s, leaves at 10s; watch time collapses.
- **Clever but vague** ("The secret nobody tells you") - no topic keyword, no specificity.
- **Three variants of one idea** - you learn nothing from the test.
- **Changing hook + audio + caption at once** - the result is uninterpretable.
- **Judging trials by total views** - trials are designed to get less reach.
- **All-caps shouting or emoji spam** - reads as bait, hurts trust.
- **Text-majority first frame** - Recommendation Guidelines demote majority-text Reels; keep text over a real visual.
