---
name: superdesign
description: Use when building marketing/landing pages, product sites, dev-tool homepages, hero sections, pricing tables, or feature sections and you want the supermemory.ai visual language — "design-canvas" editorial aesthetic with Space Grotesk display type, a single electric blue, monospace section markers, isometric 3D art, and selection-handle/crop-mark motifs. Reference for colors, type, layout, components, and motion.
---

# superdesign

The supermemory.ai design language, reverse-engineered component by component from the live site. A blueprint for building dev-tool / AI-infra marketing surfaces that look intentional and editorial, not template.

**Core idea — "the site is a design file."** Every section is framed as if you're looking at an open design canvas: numbered section headers like coordinates, selection-handle bounding boxes around illustrations, crop marks at card corners, and even prose words boxed in selection handles. The product is infrastructure; the design says *crafted by people who care about the craft.*

**REQUIRED SUB-SKILL for any animated SVG / isometric / icon motion:** use `svg-animations` (supermemory's own skill — `github.com/supermemoryai/skills`). It is the companion to this skill; superdesign defines the static look, svg-animations brings the marks and isometric art to life.
**For UI micro-interactions, transitions, scroll choreography:** use `motion-design`.

## Design tokens (exact, from the live site)

Full copy-paste set in [tokens.css](tokens.css). Essentials:

| Token | Value | Use |
|-------|-------|-----|
| `--bg` | `#F5F9FF` (rgb 245 249 255) | page background — pale blue-white, never pure white |
| `--fg` | `#0B1015` (rgb 11 16 21) | near-black text |
| `--blue` | `#0562EF` (rgb 5 98 239) | the one accent. CTAs, accent words, fills, checks |
| `--blue-2` | `#0263EF` | gradient pair / hover |
| `--blue-tint` | `#7CB7FF` | light accents, code keywords, tints at 8% opacity for hovers |
| `--navy` | deep `#001a4d`→`#0b3bd4` gradient | dark feature cards & footer |
| 3D-only accents | magenta `#E85DD8`, lime `#D4F000` | **only** inside isometric art, never in UI chrome |

**Type — two families do everything:**
- **Display:** `"Space Grotesk", sans-serif`, **weight 500**, tight negative tracking. Hero `72px / -0.058em`, section H2 `~44px / -0.04em`, card H3 `~38px / -0.035em`. The tight tracking at large sizes is what reads as "editorial serif" — keep it.
- **Body:** `"DM Sans", sans-serif`, 400, muted gray for sub-copy.
- **Mono:** `"DM Mono", monospace`, UPPERCASE, letter-spaced — every label, section marker, stat caption, and code block.

Load: `Space Grotesk` (500), `DM Sans` (400/500), `DM Mono` (400) from Google Fonts.

## Signature motifs (this is the whole personality — use 3+)

1. **Section marker bar.** Each section opens with a thin sticky bar: left `) SECTION NAME` in DM Mono uppercase, right `[n/9]` index. Plain, gray, monospace. This single device structures the entire page.
2. **Two-tone headlines.** Black text + one blue accent phrase, often ending in a **blue period**. `How it <blue>works.</blue>` / `Supermemory <blue>runs everywhere.</blue>`
3. **Selection handles & crop marks.** Wrap illustrations/cards in faint blue bounding boxes with small square corner handles (▪), and drop `+` / `⌐` crop marks at card corners. Boxing a *word* of body copy in selection handles is the signature flourish (final CTA: `Your [▪ Agent] needs its Supermemory`).
4. **Isometric 3D art**, blue + white/grey voxel/iso style — building blocks, bar charts, dotted-halftone brain. Magenta/lime allowed here only. → animate via `svg-animations`.
5. **Monospace numbered sub-items.** `01 / PLUG IN`, `02 / INGEST` — blue mono number, gray label.
6. **Dotted/halftone grid backgrounds** fading behind heroes and code panels.
7. **Blue gradient cards** with white text + a device/UI mockup or data-viz inside; big numbers get a subtle grain/noise texture.
8. **Realistic code window** — macOS traffic lights, filename tab, language tabs (TypeScript/Python/cURL), line numbers, syntax highlighting on the dotted grid.
9. **Small blue square bullets** (▪) for all feature lists — never disc bullets.

## Component recipes

**Hero:** announcement pill (`▪ New | … →`) → giant two-tone Space Grotesk H1 with an inline 3D mascot glyph and blue period → muted DM Sans subhead → primary blue CTA + ghost outline CTA → mono install snippet `$ npx … ` with copy icon → "Used by the best teams" + grayscale logos. Dotted grid behind.

**Feature/compare cards:** filled-blue card (white text, for "developers") beside a light card (for "everyone"); mono eyebrow with icon, Space Grotesk H3, DM Sans body, dashed-border stat strip (`<300ms` / `100B+` / `#1` with mono captions), CTA bar full-width at the bottom.

**Comparison table:** feature rows with leading icons; highlight the supermemory column with a soft blue panel + filled blue ✓ circles; others get `PARTIAL` mono badges, thin ✓, or em-dash.

**Pricing:** 4 tiers, highlight one with a filled blue card + `MOST PICKED` mono tab + pixel-grid square decoration in the corner; blue square bullets; ghost CTAs except the highlighted tier.

**Closing CTA + footer:** two-tone headline with a boxed word, big grain-textured stat block (`TOTAL MEMORIES SAVED 1,505,330,265`), a repo-stars card, then a full-blue footer: tagline "Made by humans who care about the craft." + mono column heads + social row.

## Common mistakes

- Pure white background → use `#F5F9FF`.
- A second UI accent color → there is exactly **one** blue; magenta/lime live only inside iso art.
- Loose/default heading tracking → headlines need tight negative tracking or they lose the editorial feel.
- Disc bullets, sans-serif labels → labels and bullets are DM Mono / blue squares.
- Skipping the section-marker bar and crop-mark/selection motifs → that scaffolding *is* the brand; without it the page reads generic.
- Animating SVGs ad hoc → defer to `svg-animations`.
