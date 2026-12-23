---
name: insta-viral-tech-reels
description: >-
  End-to-end playbook for creating viral 100% faceless Instagram Reels and
  Carousels for tech, Linux, AI, and developer channels (such as @thelinux.dev).
  Use when creating or upgrading a tech Reel, 9:16 explainer, Reels cover image,
  educational Carousel deck, Google/IG SEO caption, or pre-publish audit
  covering 3s Skip Rate, DM Shares, Saves, pacing, SFX, BT.709/libx264 delivery,
  and broadcast audio loudness (-14.0 LUFS).
---

# Viral Instagram Faceless Tech Reels & Carousels

Build high-retention `9:16` faceless developer Reels and `4:5` educational
Carousels engineered for Instagram's 2025–2026 ranking signals: **3-second Skip
Rate (`< 35%`, `< 45%` healthy, `> 40%` triggers rewrite)**, **Watch Time /
seamless loops**, **Sends per Reach (DM shares)**, **Saves**, and **Comment-to-DM
velocity**.

## Stack Selection & Handoff Contract

Pick the rendering engine once during Step 0 (never mix uncalibrated defaults):
- **Default (`S1–S7, S9` — CLI, Linux, code, architecture series):** `HTML + Playwright + edge_tts` driven by [script-blueprints.md](./references/script-blueprints.md), handed off to `ffmpeg-video-editor` (or Windows PowerShell `ffmpeg` commands in [banks-and-validation.md](./references/banks-and-validation.md)) for audio ducking, two-pass `loudnorm`, `BT.709` color muxing, and atomic `*.rendering.mp4 -> *.mp4` rename.
- **Motion / Chart / 3D / Remix (`S8`, `reverse-any-video`, `style-sampling`):** Read `hyperframes` + `hyperframes-registry`. Override HyperFrames' default `1920×1080` to **`1080×1920`**, skip its 3-storyline pause once your `insta-viral-tech-reels` blueprint is locked, enforce `@thelinux.dev` stage (`x: 76–940, y: 225–1225`) & caption band (`y: 1245–1395`), obey `<template>` / `window.__timelines`, and finalize audio/colorspace via `ffmpeg-video-editor`.
- **React / Element Packs (`remotion-elements`):** Use `remotion-create` + `remotion-markup` + `remotion-captions` locked to `1080×1920`, `30 fps`, `libx264 BT.709 tv`, matching the same stage/caption safe zones, then master audio to `-14.0 LUFS`.
- **Artifact Handoff Interface:** Renderers output `video_silent.mp4` (`1080×1920`, `30 fps` CFR), `voice.wav` (`48 kHz` stereo), `bgm.wav`, and `sfx_cues.json` → FFmpeg mastering pipeline outputs delivery MP4.

---

## Workflow

### 0. Scope, Runtime & Style Rotation
- **Runtime discipline:** Either **`15–30s`** (Prod Bug Paradox / Flag Myth-Buster / CLI Benchmark Race) OR **`42–58s` (`<= 60s`)** (Single-Mechanism Deep Dive). Never bloat into `70–95s` multi-topic dumps or vague `30–42s` pacing.
- **Style rotation:** Consult [video-style-rotation.md](./references/video-style-rotation.md) and `MASTER-VIDEO-STYLES.md` (if absent in another repo, maintain a local `.reel-rotation.json` log) — never repeat a style ID or color mood back-to-back.

### 0.5. Technical Fact-Check & Deliverable Folder (Resource-First Gate)
- **Verify every claim first:** Execute commands in a real shell / inspect `man`/official docs before scripting. Ban unmeasured speed claims (`"14x faster"` without measured run or cited benchmark) and include accurate qualifiers (`"on one filesystem"`, `"many modern distros"`, `"not guaranteed"`). Use universal paths (`/etc/hosts`, `/mnt/usb`, `photo.png`) — never personal host paths.
- **Build deliverable pack:** Create `deliverables/<KEYWORD>/` containing `cheatsheet.md`, verified runnable snippets (`commands.sh` / `Dockerfile.slim`), and a 1-page summary before batch-rendering so Comment-to-DM fulfills immediately.

### 1. Faceless Hook & Script Lock (`s1 <= 3.5s`)
- **Mute-First Frame 0 (`0.0–1.5s`) & Focal Shift (`<= 2.0s`):** Never open on raw `/paths`, study tips, or a 3-card Table of Contents. Display a bold `3–6` word pain/paradox headline + accent pill or red strikethrough (`~~C:\\~~`) inside `y: 300–1225` (clears `4:5` Feed auto-play crop `y: 285–1635`) and open a visual contrast/failure state readable with sound off.
- **Beat Blueprint & Formula Banks:** Draft short `8–12` word sentences (~`2.5 words/sec`) using [script-blueprints.md](./references/script-blueprints.md) (`20s`, `45s`, `55s` timelines) and [banks-and-validation.md](./references/banks-and-validation.md). End with a `2.5–3s` payoff solving Frame 0 + DM-share hook + verbal/audio bridge looping back into `t=0.0s`.

### 2. TTS Synthesis & Word-Timestamp Lock (Run BEFORE Graphics)
- **Voice cadence:** Synthesize `48 kHz` stereo WAVs at **`RATE = "+0%"` to `"+4%"`** (never negative like `"-8%"`). Keep `gap_after = 0.14–0.20s` between scenes, allowing **at most one** intentional `0.30–0.35s` beat pause immediately before a benchmark/command punchline.
- **Caption token normalization:** Spell out symbols via a reversible `tts_map` (`"eye-node" -> "inode"`, `"L-S dash L, I" -> "ls -li"`), re-merge tokens into intact paths/flags while preserving trailing punctuation outside the merge (never split paths across lines), and inspect outputs cleanly.
- **Cue-locked SFX timestamps:** Bind SFX strictly to `(scene_id, cue_key)` word timestamps (`33–100 ms` ahead of visual hits). Ban global single-letter substring matching (`"M"`, `"D"`, `"L"`).

### 3. Build 9:16 Motion Graphics & Cover (`1080×1920`, `30 fps`)
- **Safe stage & HUD:** Top HUD `y: 0–220` (`episode pill` + `@handle` only — no top segmented timer bar). Content inside `x: 76–940, y: 225–1225` (critical `s1` titles at `y >= 300`). Karaoke bar at `y: 1245–1395`.
- **Anti-static faceless motion:** Target a visual focal transition every **`1.5–2.5s` (hard max `3.0s` static hold)**: animated mouse cursor, glowing packet flight, SVG wire draw (`stroke-dashoffset`), active `tilt3D()`, spotlighted typing (`>= 22–24px`), camera push (`1.00 → 1.04`, `1.00 → 1.08` punch-in), or red→green flips. Dimmed cards keep `opacity >= 0.45`.
- **Compression & WCAG guards:** Apply `>= 24px` card labels, `>= 2px` SVG strokes, `>= 600` weight on colored labels (`>= 700` on neon karaoke captions to prevent OLED halation), `1.5–2%` dark background dither, SVG `<g>` lockstep with target cards, and WCAG AAA caption pills (`#070B14` text on solid `#22D3EE`/`#F59E0B` pills, or `#070B14` backing pill + bright keyword — **never** `#FFFFFF` on solid `#F59E0B`).
- **Cover Continuity & Dual Safe-Zone:** Derive the `1080×1920` cover directly from Frame 0 (`y: 300–1225`) with all giant hook text, `@handle | PART X` badge, and mini-visual inside **`y: 420–1500` (`1:1` profile grid center)** so zero jump occurs when tapped.
- **10-Slide Educational Carousels (`1080×1350` `4:5`):** `80px` outer horizontal/vertical safety margins (`920×1190` usable area; keep Slide 1 core title + `<svg>` inside `920×1080`, `y: 135–1215`, with clear `Swipe →` cue). Make Slides 2 & 3 standalone re-entry hooks (24–48h IG re-serving), put real `<svg>` diagrams/contrasts on Slides 4–8 (`>= 24–26px` body, `<= 40` words/slide), add a copy-pasteable CLI cheatsheet on Slide 9, and pair Save + DM-Share + Comment CTA on Slide 10. Never use AI cartoon/slop memes.

### 4. Audio Mastering & IG-Ready Video Encoding
- **Audio DSP chain:** Voice `highpass=f=85`, `+2 dB @ 3 kHz`, `2.5:1` compressor (`48 kHz` stereo). BGM low-passed at `1.8 kHz`, ducked relative to voice RMS (`-18 to -21 dB` below voice during speech; `-12 to -14 dB` in gaps; `80ms` attack / `350ms` release). Layer `200–400 Hz` sub-harmonics + `150 Hz` HPF on `whoosh` + `2–5 kHz` snap on keyboard foley for phone speakers. Two-pass EBU R128 `loudnorm` targeting **`-14.0 LUFS` ± 0.2**, **`TP <= -1.5 dBTP` pre-AAC** (`<= -1.0 dBTP` final), `LRA <= 3.0 LU`.
- **Video encode flags (BT.709 matrix fix + compression guard):** Render atomically (`*.rendering.mp4 -> *.mp4`) using **`libx264 -preset slow -crf 18 -maxrate 10M -bufsize 20M -g 60 -keyint_min 30 -sc_threshold 0 -aq-mode 3 -r 30 -fps_mode cfr`**, filter `-vf "scale=1080:1920:in_range=full:out_color_matrix=bt709:out_range=tv,noise=alls=1.5:allf=t,format=yuv420p,setsar=1"`, `-pix_fmt yuv420p -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart`. Keep `<= 60s` Reels around `15–50 MB`.

### 5. Pre-Render Sanity, Media Verification & Companion Skill Gates
- **Companion quality chain (`Learnings/.agents/skills/`):** Validate every new Reel/Carousel before rendering/publishing using the companion skills:
  - `reel-hook-lab` (`scripts/hook_lint.py --text "..." --keyword ... --payoff ...`) for first-3s hook score & Trial-Reel A/B variants;
  - `instagram-viral-captions` (`scripts/caption_lint.py <caption.txt> --keyword ... --strict`) enforcing `<= 5` hashtags (no literal `#include`), `<= 125`-char fold, DM-share trigger, and `<= 3` emojis;
  - `tts-pronunciation` (`references/lexicon.md`) for speak/show token maps before TTS synthesis;
  - `tech-fact-check` for primary-source command/version claim tables;
  - `cover-design` for `y: 420–1500` (`1:1` crop) and `360px` squint-test compliance;
  - `series-architect`, `carousel-companion`, `trend-radar`, and `reel-analytics-loop` (`scripts/reel_log.py`) for multi-part arcs, carousel companions, trend fit scoring, and 24h/72h KPI logging.
- **Pre-render Python gate:** Run `python scripts/preflight_check.py <part_dir>` before Playwright rendering to enforce `RATE`, `gap_after`, `s1`, duration, token merges, contrast, and Blueprint SVG markers.
- **Post-render media audit:** Run `ffprobe` + `ebur128` verification commands in [banks-and-validation.md](./references/banks-and-validation.md); inspect extracted decoded PNGs at `t=0.0s` (silent Feed/Cover legibility at `360px` width), midpoint (`<= 3.0s` static check + caption clearance), and `t=end-0.5s` (loop continuity).
- **Series, Keyword & Grid Check:** Confirm `PART X` continuity (`Link a Reel` series title `<= 15` chars), unique `"<KEYWORD>"` across active DM triggers matching `deliverables/<KEYWORD>/`, and distinct thumbnail alternation against the previous 2 posts in the 3-column grid.

### 6. SEO Package, Publishing, Trial Reels & 24h/72h KPI Loop
- **Caption + Meta:** Line 1 `<= 125 chars` (`<= 12` words, keyword early for `...more` fold + Google SERP), `300–800+` char searchable body (zero raw Markdown backticks), 3-line Save rule, DM-Share line (`"📤 Send this to..."`), `Follow @handle & Comment "<KEYWORD>"`, **`<= 5` hashtags total (caption + comments combined)**, **Pinned Comment** (0 hashtags), **Alt Text**, and **3 IG Topics**. Keep Search Engine Indexing enabled on Public Creator/Business accounts.
- **Publish & Amplify:** Default Reels to **Original Audio** (voice + SFX; optional `1–5%` trending bed) with zero third-party watermarks; attach subtle native IG music on **Carousels** for Reels-tab indexing; stay active 30–60m replying (`> 3–4` words) and repost to Stories without covering the preview; use **Link a Reel** / Collabs cleanly; follow ManyChat/Meta API & Trial Reel (`1–3/day`, 24h eval before 72h graduation) rules and diagnose performance via the **24h/72h KPI Tree** in [audio-and-seo.md](./references/audio-and-seo.md).
