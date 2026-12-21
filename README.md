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

No skills yet.
