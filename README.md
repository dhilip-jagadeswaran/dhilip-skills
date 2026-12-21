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

## Catalog

Video and learning:

- `course-finder` — find courses and learning paths for a topic
- `youtube-to-notes` — turn a YouTube video or playlist into study notes
- `ffmpeg-video-editor` — trim, cut, transcode, and assemble video and audio with FFmpeg
- `hyperframes` — make and render HyperFrames videos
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

Resume:

- `resume-ats-optimizer` — check ATS compatibility and keyword match
- `resume-bullet-writer` — rewrite bullets around achievements and impact
- `resume-quantifier` — add metrics, including estimates when exact numbers are missing
- `tech-resume-optimizer` — optimize resumes for software engineering, PM, and technical roles
