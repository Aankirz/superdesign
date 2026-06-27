# superdesign

A Claude Code skill (and plugin) for a **design-canvas editorial aesthetic**: Space Grotesk display type, a single electric blue, DM Mono section markers, isometric 3D art, and selection-handle / crop-mark motifs.

Use it to build dev-tool / AI-infra landing pages, heroes, pricing tables, and feature sections that look intentional, not template.

## Contents

- `SKILL.md` — design story, exact tokens, signature motifs, component recipes, common mistakes
- `tokens.css` — copy-paste `:root` design tokens + helper classes

## Install — via the plugin marketplace (recommended)

In Claude Code:

```
/plugin marketplace add Aankirz/superdesign
/plugin install superdesign@superdesign
```

Then invoke with `/superdesign`, or let it trigger on landing-page / design work.

## Install — as a plain skill

```bash
git clone https://github.com/Aankirz/superdesign /tmp/superdesign \
  && cp -r /tmp/superdesign/plugins/superdesign/skills/superdesign ~/.claude/skills/superdesign
```

## Companion skills

- [`svg-animations`](https://github.com/supermemoryai/skills) — animated SVG / isometric / icon motion (the static look here, brought to life there)
- `motion-design` — UI micro-interactions, hover/focus states, transitions, scroll choreography
