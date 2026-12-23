---
name: carousel-companion
description: >-
  Turns a Reel's content into a save-optimised Instagram carousel (1080x1350)
  - slide copy, diagram notes, alt text and hashtags. Use when a Reel performed
  well and should become a carousel, when carousels lead saves, or when the
  user asks for a carousel version of a video, a 10-slide cheatsheet, or a
  series poster deck.
metadata:
  version: "1.0"
---

# Carousel Companion

Reels buy reach; carousels buy saves. Carousels averaged 0.55% ER vs Reels 0.52% and lead saves at every size (98 vs 96 per post at 100K–1M; 9× saves vs single images). This skill converts a Reel into the companion carousel that captures the save audience.

## Workflow

### 1. Pick the payload
From a Reel (or its script), extract:
- the hook (slide 1),
- one idea per slide (mechanism, example, caveat),
- the 3-line rule (second-to-last slide),
- the CTA and keyword (last slide).

Sweet spot: **7–10 slides**. Fewer than 5 = not worth the swipe; more than 10 = drop-off.

### 2. Write the slides
```
Slide 1  HOOK      big claim + one visual, <= 8 words + subtitle
Slide 2  WHY       what's at stake (the pain)
Slide 3-N MECHANISM one idea per slide, one diagram or code block each
Slide N-1 RULE      the numbered 3-line takeaway
Slide N  CTA       Comment "<KEYWORD>" + Follow @thelinux.dev + what they get
```
Rules per slide:
- <= 25 words of body text; headline <= 8 words.
- One visual per slide - a diagram beats a paragraph.
- Exact commands/paths allowed, but never split a path across slides.
- Slide 1 must work as a standalone post in the feed.
- Consistent background/palette from the Reel's style kit (S1–S9).

### 3. Design constraints (1080×1350, 4:5)
- Keep text inside ~80 px margins; top 120 px and bottom 200 px are chrome-prone.
- Body text >= 28 px at 1080 width; never rely on zoom.
- Same fonts/palette as the Reel; one accent color per slide.
- Number the slides subtly (1/8) - it invites swiping.

### 4. Package
- Caption: hook + 3-line rule + CTA + <=5 hashtags (`instagram-viral-captions`).
- Alt text per slide if the platform allows it (accessibility + classification); at minimum describe the deck.
- Optional: add a licensed audio track - reported to make carousels eligible for the Reels feed; verify current behaviour before relying on it.

### 5. Optional: series poster deck
For a finished series: `Poster-00` master map + one card per part at 1080×1350, all with the same header/badge, so the profile grid reads as one set.

## Output format
```markdown
## Carousel companion: <Reel title>
- Slides: N | Size: 1080x1350 | Style: S#
- Slide 1: <headline> / <sub> / <visual>
- ...
- Caption: <text>
- Tags: #a #b #c
```

## Failure modes
- Wall of text per slide.
- Slide 1 weaker than the Reel's first frame - the carousel is only as good as its cover.
- Duplicating the Reel word for word instead of re-cutting for reading.
- 20 tags (5 max).
- No CTA or no saved-value promise.
- Inconsistent styling across slides - looks like a slideshow, not a deck.
