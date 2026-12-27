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

## Catalog (93 Skills)

### Instagram Reels, Virality & Content Strategy (`@thelinux.dev`)

- `insta-viral-tech-reels` — end-to-end playbook for high-retention 9:16 tech Reels, BT.709 delivery, -14.0 LUFS mixing, `S1–S11` styles, and `20:9` mobile safe zones (includes merged `faceless-patterns`, `viral-instagram-reels`, and `viral-short-form` references)
- `reel-hook-lab` — unified hooks & scripting hub combining Story Loop (`Stakes -> Big Question -> Head Fake -> Re-Hook` + Skip-Point audit), 6 Storytelling Levers, 3-Layer muted hooks, ESL international clarity, Trial-Reels A/B protocol, and `hook_lint.py` / `hookscore.py` / `beats.py`
- `instagram-viral-captions` — Track A/B IG captions, hashtags (`<= 5`), pinned comments, anti-bait checks (`viral-captions-and-ctas`), and strict `caption_lint.py` / `caption.py` linters
- `cover-design` — grid-crop-safe (`1:1` center) Reel covers and A/B cover variants
- `tts-pronunciation` — speak/show caption sync split + technical CLI pronunciation lexicon
- `tech-fact-check` — primary-source command, claim, version, and date verification
- `series-architect` — multi-part Reel arcs, CTA chains, finale recaps, and kill rules
- `carousel-companion` — `1080×1350` (`4:5`) educational & narrative carousels with swipe-momentum loops and IG/LinkedIn deltas
- `trend-radar` — weekly trend scan with relevance/fit scoring
- `reel-analytics-loop` — Reel KPI logging (`reel_log.py`), outlier post-mortems (`ig-audit`), zone-by-zone retention audits (`retention-audit`), and channel formula extraction (`channel-formula`)
- `viral-tech-video-feels` — pacing, sensory feel, and retention dynamics for technical short-form video
- `viral-tech-video-styles` — repeatable visual styles and color/motion templates for viral tech Reels
- `tech-booster-research` — niche outlier mining (`swipe.py`), content pillars/matrices (`viral-short-form-ideas`), and technical booster idea research
- `ig-human` — strip em dashes, AI slop words, and watermark characters with a 5-check detection panel
- `ig-profile` — score an Instagram profile out of 100 and rewrite bio, name field, highlights, and pinned three
- `ig-plan` — weekly Instagram posting calendar and engagement plan
- `ig-story` — frame-by-frame Instagram Stories sequence and DM-driving stickers
- `ig-comment` — write human, opinionated comments on other creators' posts and Reels
- `ig-reply` — triage and draft replies to comments on your own Reels and posts
- `ig-dm` — write keyword delivery, warm engagement, collab pitch, and follow-up DMs
- `ig-repurpose` — turn one long asset into a week of Reels and carousels
- `viral-tiktok-content` — TikTok FYP-shaped scripts, hooks, and completion-rate pacing
- `viral-youtube-shorts` — YouTube Shorts retention hooks and Shorts-to-long-form routing
- `youtube-stats` — pull YouTube Analytics views, watch time, retention, engaged views, and traffic sources
- `thumbnail-design` — design mobile-legible, single-focal-point YouTube thumbnails paired with title A/B tests

### Storytelling, Long-Form & Conversion Copy

- `long-form-youtube` — 6–25 min YouTube script structuring with open-loop chains and sag-point re-hooks
- `titles-and-thumbnails` — coupled YouTube title + thumbnail pairing without clickbait
- `email-hooks` — newsletter and outreach subject lines, preview text, and opening lines
- `wireframe-writer` — narrative landing/sales page wireframe builder
- `wireframe-reviewer` — structured landing/sales page critique across 5 conversion axes
- `copywriting` — conversion copywriting for headlines, CTAs, promises, and feature framing
- `antislop-copywriting` — anti-AI-slop prose rules for crisp headlines, CTAs, and human tone
- `marketing-psychology` — behavioral mental models, curiosity gaps, anchoring, and ethical persuasion
- `seo-audit` — technical SEO, on-page titles, indexing, and search visibility diagnostics

### Motion Graphics, Explainers & 3D (`Canvas` / `SVG` / `Three.js`)

- `animated-infographic` — infographic layout hierarchy, staggered reveals, icons, and counters
- `animation-principles` — easing curves, overshoot/bounce, stagger timing, and natural motion direction
- `chart-animation` — data-driven animated charts, counters, bar chart races, and CSV video generation
- `explainer-default` — clean 45–90s product demo video rendered from code to MP4 with music
- `explainer-engaging` — 10–30s continuous-shot hero-object journey explainer rendered to MP4
- `explainer-high-energy` — 12–20s beat-locked kinetic typography hype reel rendered to MP4
- `explainer-video` — script → storyboard → scene build → narration/caption sync for 30–90s explainers
- `javascript-animation` — zero-asset seekable HTML5 canvas animations rendered deterministically to MP4
- `lower-thirds` — animated transparent lower thirds, corner bugs, and stream overlays (WebM alpha / ProRes 4444)
- `motion-art-direction` — senior motion creative direction, hierarchy, restraint, and cross-shot consistency
- `motion-broll` — talking-head transcript-timed continuous one-shape B-roll graphics
- `motion-video-director` — direct local 2D/3D code-drawn motion graphics, voiceover scripts, and asset workflows
- `object-separation` — local SAM 2 subject separation and rotoscope masks from video
- `repo-launch-video` — build 15–30s launch/release videos directly from a repository's README, code, and CLI
- `sound-effects` — cue-locked CC0 sound design, beat-grid checks, and -16/-14 LUFS loudness mastering
- `talking-head-b-roll` — word-timed JavaScript canvas B-roll graphics and alpha overlays for talking-head footage
- `synthetic-ui-demo` — rebuild app screens in static React and animate with scripted cursor and camera in Remotion
- `video-design` — act-based palettes, type scales, layout rules, and contact-sheet critique for 16:9 and 9:16 video
- `frontend-design` — distinctive, non-templated HTML/CSS visual design for code-rendered UI screens and cards
- `threejs-fundamentals` — Three.js scene, camera, renderer, transforms, and WebGL/WebGPU setup
- `threejs-geometry` — built-in shapes, 3D text, buffers, merging, instancing, and point clouds
- `threejs-materials` — PBR, toon, unlit, blending, and WebGPU TSL node materials
- `threejs-lighting` — physical lights, shadow maps, HDR environment maps, and performance
- `threejs-textures` — color spaces, UVs, cubemaps, KTX2, render targets, and memory tuning
- `threejs-animation` — keyframe, skeletal, morph-target, and procedural 3D clip blending
- `threejs-shaders` — custom GLSL shaders, uniforms, chunks, and WebGPU TSL porting
- `threejs-postprocessing` — bloom, DoF, ambient occlusion, color grading, and composer passes
- `threejs-labels` — DOM overlays, canvas sprites, occlusion, and HTML annotations in 3D scenes

### Video Production (`HyperFrames`, `Remotion` & `FFmpeg`)

- `ffmpeg-video-editor` — trim, cut, transcode, normalize loudness, and assemble video/audio with FFmpeg
- `ffmpeg-skill` — single-call local FFmpeg video/audio editor with built-in self-verification checks
- `playwright-cli` — script repeatable browser actions, screenshots, and UI captures via CLI
- `playwright-recording` — record browser interactions and app walkthrough videos for Remotion compositions
- `hyperframes` — make and render HyperFrames HTML videos
- `hyperframes-cli` — scaffold, preview, render, and recover HyperFrames projects
- `hyperframes-registry` — install ready-made HyperFrames blocks
- `motion-doctrine` — HyperFrames continuity law: vector-matched seams, carrier elements, and causal motion
- `cut-the-curve` — velocity-matched HyperFrames seam transitions, waterfall entries, and nudge curves
- `captions-overlay` — HyperFrames overlay caption doctrine (drop / rail / embed) without shifting stage layouts
- `oversized-cursor` — oversized pointer eye-carrier choreography for HyperFrames UI scenes
- `seam-craft` — render-correctness prerequisites and opaque ground rules for HyperFrames transitions
- `changelog-video` — turn weekly changelog Markdown into a branded square video with mock-UI visuals
- `media-use` — get music, images, voiceover, and other media for a HyperFrames video
- `reverse-any-video` — rebuild a video as an editable HyperFrames project
- `style-sampling` — make a new episode in a proven video style
- `remotion-best-practices` — router for the Remotion skills
- `remotion-create` — create a new Remotion video
- `remotion-studio` — preview a Remotion video
- `remotion-render` — export a Remotion video, still, or timeline
- `remotion-markup` — Remotion content, animation, and effects
- `remotion-captions` — transcribe and animate captions
- `remotion-elements` — install reusable Remotion elements

### Learning & Research

- `course-finder` — find courses and learning paths for a topic
- `youtube-to-notes` — turn a YouTube video or playlist into study notes
- `baoyu-youtube-transcript` — download YouTube video transcripts, chapters, subtitles, and cover images
- `find-skills` — discover, evaluate, and install Agent Skills from skills.sh

### Resume & Career

- `resume-ats-optimizer` — check ATS compatibility and keyword match
- `resume-bullet-writer` — rewrite bullets around achievements and impact
- `resume-quantifier` — add metrics, including estimates when exact numbers are missing
- `tech-resume-optimizer` — optimize resumes for software engineering, PM, and technical roles
