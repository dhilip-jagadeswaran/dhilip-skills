# dhilip-skills

Personal [Agent Skills](https://agentskills.io/specification) collection. Same layout as [anthropics/skills](https://github.com/anthropics/skills): one folder per skill under `skills/`, plus a template to copy.

Agents load only `name` and `description` at startup. The rest of `SKILL.md` loads when the skill applies. Longer material stays in `references/`, `scripts/`, or `assets/` and is read only when needed.

## Layout

```text
skills/<skill-name>/
├── SKILL.md        # required
├── scripts/        # optional
├── references/     # optional
└── assets/         # optional
template/SKILL.md   # copy this when adding a skill
```

## Add a skill

1. Copy `template/SKILL.md` to `skills/<skill-name>/SKILL.md`.
2. Set `name` to the folder name: lowercase letters, numbers, and hyphens, 1–64 characters, no leading or trailing hyphen, no `--`.
3. Write `description` as what the skill does and when to use it, including the words that should trigger it (max 1024 characters).
4. Keep `SKILL.md` under 500 lines. Put detail in `references/`.

## Install

```bash
npx skills add dhilip-jagadeswaran/dhilip-skills
npx skills add dhilip-jagadeswaran/dhilip-skills --skill <skill-name>
```

List what is in the repo without installing:

```bash
npx skills add dhilip-jagadeswaran/dhilip-skills --list
```

## Catalog (54 Skills)

### Instagram Reels, Virality & Content Strategy (`@thelinux.dev`)

- `insta-viral-tech-reels` — make the Reel, cover, multi-part series or carousel: 9:16 playbook, BT.709 delivery, -14.0 LUFS mixing, `S1–S11` styles, and mobile safe zones
- `reel-hook-lab` — unified hooks & scripting hub combining Story Loop (`Stakes -> Big Question -> Head Fake -> Re-Hook` + Skip-Point audit), 6 Storytelling Levers, 3-Layer muted hooks, ESL international clarity, Trial-Reels A/B protocol, and `hook_lint.py` / `hookscore.py` / `beats.py`
- `instagram-viral-captions` — Track A/B IG captions, hashtags (`<= 5`), pinned comments, anti-bait checks (`viral-captions-and-ctas`), and strict `caption_lint.py` / `caption.py` linters
- `tts-pronunciation` — speak/show caption sync split + technical CLI pronunciation lexicon
- `tech-fact-check` — primary-source command, claim, version, and date verification
- `reel-analytics-loop` — Reel KPI logging (`reel_log.py`), outlier post-mortems (`ig-audit`), zone-by-zone retention audits (`retention-audit`), and channel formula extraction (`channel-formula`)
- `viral-tech-video-styles` — pick one of 27 looks, then plan and build the video with pacing and retention rules
- `tech-booster-research` — niche outlier mining (`swipe.py`), content pillars, booster ideas, and trend scans
- `ig-human` — strip em dashes, AI slop words, and watermark characters with a 5-check detection panel
- `ig-growth` — weekly plan, profile score, Stories, comments, replies, DMs and repurposing
- `viral-tiktok-content` — TikTok FYP-shaped scripts, hooks, and completion-rate pacing
- `viral-youtube-shorts` — YouTube Shorts retention hooks and Shorts-to-long-form routing
- `youtube-stats` — pull YouTube Analytics views, watch time, retention, engaged views, and traffic sources

### Storytelling, Long-Form & Conversion Copy

- `long-form-youtube` — 6–25 min YouTube script structuring with open-loop chains and sag-point re-hooks
- `titles-and-thumbnails` — YouTube titles plus thumbnail concept, design and A/B test plan
- `email-hooks` — newsletter and outreach subject lines, preview text, and opening lines
- `wireframe` — plan a new landing or sales page structure, or review an existing one
- `copywriting` — conversion copy for headlines, CTAs and promises, with an anti-AI-slop check
- `marketing-psychology` — behavioral mental models, curiosity gaps, anchoring, and ethical persuasion
- `seo-audit` — technical SEO, on-page titles, indexing, and search visibility diagnostics

### Motion Graphics, Explainers & 3D (`Canvas` / `SVG` / `Three.js`)

- `animated-infographic` — infographic layout hierarchy, staggered reveals, icons, and counters
- `animation-principles` — easing curves, overshoot/bounce, stagger timing, and natural motion direction
- `chart-animation` — data-driven animated charts, counters, bar chart races, and CSV video generation
- `product-explainer` — product demo or promo video in three styles: calm demo, one-take story, high energy
- `explainer-video` — script → storyboard → scene build → narration/caption sync for 30–90s explainers
- `javascript-animation` — zero-asset seekable HTML5 canvas animations rendered deterministically to MP4
- `lower-thirds` — animated transparent lower thirds, corner bugs, and stream overlays (WebM alpha / ProRes 4444)
- `motion-art-direction` — senior motion creative direction, hierarchy, restraint, and cross-shot consistency
- `motion-video-director` — direct local 2D/3D code-drawn motion graphics, voiceover scripts, and asset workflows
- `object-separation` — local SAM 2 subject separation and rotoscope masks from video
- `repo-launch-video` — build 15–30s launch/release videos directly from a repository's README, code, and CLI
- `sound-effects` — cue-locked CC0 sound design, beat-grid checks, and -16/-14 LUFS loudness mastering
- `talking-head-b-roll` — B-roll for talking-head footage: finished overlay video, or separate continuous-shape clips for an editor
- `synthetic-ui-demo` — rebuild app screens in static React and animate with scripted cursor and camera in Remotion
- `video-design` — act-based palettes, type scales, layout rules, and contact-sheet critique for 16:9 and 9:16 video
- `frontend-design` — distinctive, non-templated HTML/CSS visual design for code-rendered UI screens and cards
- `threejs` — all three.js guides: scene, geometry, materials, textures, lighting, animation, shaders, post-processing, labels

### Video Production (`HyperFrames`, `Remotion` & `FFmpeg`)

- `ffmpeg-video-editor` — trim, cut, transcode, normalize loudness and assemble video/audio with FFmpeg, plus the one-command `ffmpeg-skill` guide
- `playwright-cli` — script repeatable browser actions, screenshots, and UI captures via CLI
- `playwright-recording` — record browser interactions and app walkthrough videos for Remotion compositions
- `hyperframes` — make and render HyperFrames HTML videos
- `hyperframes-cli` — scaffold, preview, render, and recover HyperFrames projects
- `hyperframes-registry` — install ready-made HyperFrames blocks
- `motion-doctrine` — HyperFrames continuity law, seam transitions, seam rendering, caption overlays and cursor choreography
- `changelog-video` — turn weekly changelog Markdown into a branded square video with mock-UI visuals
- `media-use` — get music, images, voiceover, and other media for a HyperFrames video
- `reverse-any-video` — rebuild a video as an editable HyperFrames project
- `style-sampling` — make a new episode in a proven video style
- `remotion-best-practices` — all Remotion guides: create, markup, captions, elements, Studio and render

### Learning & Research

- `course-finder` — find courses and learning paths for a topic
- `youtube-to-notes` — turn a YouTube video or playlist into study notes
- `baoyu-youtube-transcript` — download YouTube video transcripts, chapters, subtitles, and cover images
- `find-skills` — discover, evaluate, and install Agent Skills from skills.sh

### Resume & Career

- `resume` — ATS check, achievement bullets, honest metrics, and technical-role tailoring
