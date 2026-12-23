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

## Catalog (59 Skills)

### Instagram Reels, Virality & Content Strategy (`@thelinux.dev`)

- `insta-viral-tech-reels` — end-to-end playbook for high-retention 9:16 tech Reels, BT.709 delivery, -14.0 LUFS mixing, and `S1–S10` styles (including `s10-cinema-hardware-teardown`)
- `faceless-tech-reels` — playbook for faceless Instagram tech explainers, hooks, saves, and pacing
- `reel-hook-lab` — hook formulas, Trial-Reels A/B protocol, and `hook_lint.py` scorer
- `instagram-viral-captions` — save/DM-optimised IG captions, hashtags, pinned comments, and strict `caption_lint.py`
- `cover-design` — grid-crop-safe (`1:1` center) Reel covers and A/B cover variants
- `tts-pronunciation` — speak/show caption sync split + technical CLI pronunciation lexicon
- `tech-fact-check` — primary-source command, claim, version, and date verification
- `series-architect` — multi-part Reel arcs, CTA chains, finale recaps, and kill rules
- `carousel-companion` — turn Reels into save-optimised 4:5 multi-slide Instagram carousels
- `trend-radar` — weekly trend scan with relevance/fit scoring
- `reel-analytics-loop` — Reel KPI logging (`reel_log.py`) and 24h/72h weekly review loop
- `viral-tech-video-feels` — pacing, sensory feel, and retention dynamics for technical short-form video
- `viral-tech-video-styles` — repeatable visual styles and color/motion templates for viral tech Reels
- `tech-booster-research` — deep technical research workflow for explainer scripts and comparisons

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
- `hyperframes` — make and render HyperFrames HTML videos
- `hyperframes-cli` — scaffold, preview, render, and recover HyperFrames projects
- `hyperframes-registry` — install ready-made HyperFrames blocks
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

### Resume & Career

- `resume-ats-optimizer` — check ATS compatibility and keyword match
- `resume-bullet-writer` — rewrite bullets around achievements and impact
- `resume-quantifier` — add metrics, including estimates when exact numbers are missing
- `tech-resume-optimizer` — optimize resumes for software engineering, PM, and technical roles
