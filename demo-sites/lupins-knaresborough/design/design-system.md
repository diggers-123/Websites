# Lupins Coffee & Cake House: design system

What the site already uses, written down so later edits stay consistent. The source of truth is the `:root` block at the top of `index.html`; if the two differ, the HTML wins. Made in the UI/UX Pro Max pass (v14, 10 Dec 2026).

## Signature element
Teal and gold fascia header taken from the shopfront. Keep it. Everything else stays quiet around it.

## Colour tokens
Brand colours were matched to the business's own shopfront, logo or photos (see PHOTO-SOURCES.md). Don't swap them for a generated palette.

| Token | Value |
|---|---|
| `--paper` | `#fcfbf8` |
| `--card` | `#fffefb` |
| `--ink` | `#1c2b30` |
| `--muted` | `#4f5c5f` |
| `--lupin` | `#1f5f6b` |
| `--lupin-dk` | `#164a54` |
| `--fascia` | `#174a53` |
| `--gold` | `#d8b25a` |
| `--gold-dk` | `#7d5a10` |
| `--wash` | `#f4ead2` |
| `--rule` | `#ddd3c0` |
| `--board` | `#143f47` |
| `--black` | `#000` |
| `--demo-ink` | `#eee` |
| `--error` | `#b42318` |
| `--flag` | `#ffd166` |
| `--flag-ink` | `#111` |
| `--focus` | `#1d5fbf` |
| `--gold-hover` | `#e7c87e` |
| `--lupin-tint` | `#e6eff0` |
| `--on-board` | `#f3eee6` |
| `--on-board-muted` | `#c8d3d4` |
| `--on-fascia` | `#efe3c2` |
| `--photo-bg` | `#cfdcdc` |
| `--rule-strong` | `#a99a82` |
| `--success` | `#2e7d4f` |
| `--success-bg` | `#f1f8f3` |
| `--success-ink` | `#1c4b30` |
| `--white` | `#fff` |

Rules: no raw hex outside `:root`. Body text and buttons pass WCAG AA (4.5:1). Form errors use `--error`, success uses `--success`, placeholder tags use `--flag`.

## Type
Fonts in use: Figtree, Young Serif. Self-hosted from `fonts/` (OFL licences included). Two weights at most per family. No letter-spacing, no all-caps labels.

## Layout
Breakpoints: 519px, 639px, 699px, 700px, 760px, 899px, 900px, 1000px. Content width comes from `.wrap`. Radius values in use: 2px, 3px.

## Interaction
- Tap areas at least 44px for buttons and phone links that stand on their own line.
- Pressed buttons darken (`filter:brightness(.88)`), they don't move.
- Colour transitions 150ms ease-out only. Reduced motion respected.
- Focus ring uses `--focus`, always visible.
- Light only (`color-scheme: light`); the brand colours are the look, so there is no dark theme.

## Images
Every photo has a WebP copy with the JPEG/PNG as fallback (`<picture>`). Link-preview image: `images/share-1200x630.jpg` (goes live in `og:image` once the site has a domain).
