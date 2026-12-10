# JL Plastering Services: design system

What the site already uses, written down so later edits stay consistent. The source of truth is the `:root` block at the top of `index.html`; if the two differ, the HTML wins. Made in the UI/UX Pro Max pass (v14, 10 Dec 2026).

## Signature element
Plaster-pink hero with a big pull-quote set in wide Archivo. Keep it. Everything else stays quiet around it.

## Colour tokens
Brand colours were matched to the business's own shopfront, logo or photos (see PHOTO-SOURCES.md). Don't swap them for a generated palette.

| Token | Value |
|---|---|
| `--bead` | `#fbfaf8` |
| `--dry` | `#ecd3c4` |
| `--dry-2` | `#e2c1ae` |
| `--steel` | `#262c30` |
| `--steel-2` | `#535c62` |
| `--rule` | `#d6ccc5` |
| `--black` | `#000` |
| `--cite` | `#5a4a42` |
| `--demo-ink` | `#eee` |
| `--error` | `#b42318` |
| `--field-border` | `#8f8a86` |
| `--flag` | `#ffd166` |
| `--flag-ink` | `#111` |
| `--focus` | `#1d5fbf` |
| `--footer-fine` | `#a7afb4` |
| `--footer-ink` | `#d3d8db` |
| `--on-steel-muted` | `#c9cfd2` |
| `--placeholder` | `#6b6560` |
| `--success` | `#2e7d4f` |
| `--success-bg` | `#f1f8f3` |
| `--success-ink` | `#1c4b30` |
| `--white` | `#fff` |

Rules: no raw hex outside `:root`. Body text and buttons pass WCAG AA (4.5:1). Form errors use `--error`, success uses `--success`, placeholder tags use `--flag`.

## Type
Fonts in use: Archivo. Self-hosted from `fonts/` (OFL licences included). Two weights at most per family. No letter-spacing, no all-caps labels.

## Layout
Breakpoints: 519px, 560px, 639px, 640px, 700px, 760px, 899px, 900px, 1000px. Content width comes from `.wrap`. Radius values in use: 2px.

## Interaction
- Tap areas at least 44px for buttons and phone links that stand on their own line.
- Pressed buttons darken (`filter:brightness(.88)`), they don't move.
- Colour transitions 150ms ease-out only. Reduced motion respected.
- Focus ring uses `--focus`, always visible.
- Light only (`color-scheme: light`); the brand colours are the look, so there is no dark theme.

## Images
Every photo has a WebP copy with the JPEG/PNG as fallback (`<picture>`). Link-preview image: `images/share-1200x630.jpg` (goes live in `og:image` once the site has a domain).
