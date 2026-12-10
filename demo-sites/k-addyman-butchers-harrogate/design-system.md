# K Addyman Butchers: design system

What the site already uses, written down so later edits stay consistent. The source of truth is the `:root` block at the top of `index.html`; if the two differ, the HTML wins. Made in the UI/UX Pro Max pass (v14, 10 Dec 2026).

## Signature element
Blue fascia with the red-and-white awning edge to edge, and slate boards for the counter. Keep it. Everything else stays quiet around it.

## Colour tokens
Brand colours were matched to the business's own shopfront, logo or photos (see PHOTO-SOURCES.md). Don't swap them for a generated palette.

| Token | Value |
|---|---|
| `--sign` | `#1e4fa3` |
| `--blood` | `#7a1f1f` |
| `--blood-dk` | `#5c1414` |
| `--cream` | `#fdfcf9` |
| `--paper` | `#ffffff` |
| `--black` | `#1a1816` |
| `--slate` | `#2b2d2c` |
| `--chalk` | `#f4f1ea` |
| `--muted` | `#57514c` |
| `--rule` | `#e1ddd5` |
| `--tile` | `#e7e4de` |
| `--blood-tint` | `#efe2d3` |
| `--board-frame` | `#6b4f36` |
| `--board-muted` | `#b9ae9f` |
| `--board-rule` | `#5a514a` |
| `--chalk-gold` | `#f2c76b` |
| `--chalk-muted` | `#d9d5cc` |
| `--demo-ink` | `#eee` |
| `--error` | `#b42318` |
| `--flag` | `#ffd166` |
| `--flag-ink` | `#111` |
| `--focus` | `#1d5fbf` |
| `--footer-fine` | `#9c9287` |
| `--footer-ink` | `#cfc5b6` |
| `--frame-border` | `#bfb3a0` |
| `--on-blood` | `#fbefe6` |
| `--on-blood-muted` | `#f0d9d2` |
| `--on-blood-soft` | `#f3dcc6` |
| `--on-sign` | `#e3ebf8` |
| `--sign-edge` | `#163d80` |
| `--sign-shadow` | `#133a7c` |
| `--success` | `#2e7d4f` |
| `--success-bg` | `#f1f8f3` |
| `--success-ink` | `#1c4b30` |
| `--tile-bg` | `#fbfaf7` |
| `--white` | `#fff` |
| `--pure-black` | `#000` |

Rules: no raw hex outside `:root`. Body text and buttons pass WCAG AA (4.5:1). Form errors use `--error`, success uses `--success`, placeholder tags use `--flag`.

## Type
Fonts in use: Work Sans, Zilla Slab. Self-hosted from `fonts/` (OFL licences included). Two weights at most per family. No letter-spacing, no all-caps labels.

## Layout
Breakpoints: 519px, 620px, 639px, 760px, 859px, 860px, 960px. Content width comes from `.wrap`. Radius values in use: 2px.

## Interaction
- Tap areas at least 44px for buttons and phone links that stand on their own line.
- Pressed buttons darken (`filter:brightness(.88)`), they don't move.
- Colour transitions 150ms ease-out only. Reduced motion respected.
- Focus ring uses `--focus`, always visible.
- Light only (`color-scheme: light`); the brand colours are the look, so there is no dark theme.

## Images
Every photo has a WebP copy with the JPEG/PNG as fallback (`<picture>`). Link-preview image: `images/share-1200x630.jpg` (goes live in `og:image` once the site has a domain).
