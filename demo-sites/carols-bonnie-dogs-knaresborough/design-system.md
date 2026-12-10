# Carol's Bonnie Dogs: design system

What the site already uses, written down so later edits stay consistent. The source of truth is the `:root` block at the top of `index.html`; if the two differ, the HTML wins. Made in the UI/UX Pro Max pass (v14, 10 Dec 2026).

## Signature element
Round photo crops in a trio, echoing the round logo. Keep it. Everything else stays quiet around it.

## Colour tokens
Brand colours were matched to the business's own shopfront, logo or photos (see PHOTO-SOURCES.md). Don't swap them for a generated palette.

| Token | Value |
|---|---|
| `--paper` | `#ffffff` |
| `--ink` | `#000` |
| `--muted` | `#4d4d4d` |
| `--teal` | `#000` |
| `--teal-dk` | `#000` |
| `--tint` | `#f2f2f0` |
| `--rule` | `#dcdcdc` |
| `--lead` | `#b8285e` |
| `--black` | `#000` |
| `--demo-ink` | `#eee` |
| `--error` | `#b42318` |
| `--field-border` | `#8a8a8a` |
| `--flag` | `#ffd166` |
| `--flag-ink` | `#111` |
| `--on-black` | `#f2f2f2` |
| `--on-black-muted` | `#c9c9c9` |
| `--success` | `#2e7d4f` |
| `--success-bg` | `#f1f8f3` |
| `--success-ink` | `#1c4b30` |
| `--white` | `#fff` |

Rules: no raw hex outside `:root`. Body text and buttons pass WCAG AA (4.5:1). Form errors use `--error`, success uses `--success`, placeholder tags use `--flag`.

## Type
Fonts in use: Karla. Self-hosted from `fonts/` (OFL licences included). Two weights at most per family. No letter-spacing, no all-caps labels.

## Layout
Breakpoints: 479px, 519px, 639px, 760px, 899px, 900px, 1000px. Content width comes from `.wrap`. Radius values in use: 2px, 4px, 50%.

## Interaction
- Tap areas at least 44px for buttons and phone links that stand on their own line.
- Pressed buttons darken (`filter:brightness(.88)`), they don't move.
- Colour transitions 150ms ease-out only. Reduced motion respected.
- Focus ring uses `--focus`, always visible.
- Light only (`color-scheme: light`); the brand colours are the look, so there is no dark theme.

## Images
Every photo has a WebP copy with the JPEG/PNG as fallback (`<picture>`). Link-preview image: `images/share-1200x630.jpg` (goes live in `og:image` once the site has a domain).
