# G-Force Security: design system

What the site already uses, written down so later edits stay consistent. The source of truth is the `:root` block at the top of `index.html`; if the two differ, the HTML wins. Made in the UI/UX Pro Max pass (v14, 10 Dec 2026).

## Signature element
Alarm keypad with an LCD screen showing the phone number (VT323). Keep it. Everything else stays quiet around it.

## Colour tokens
Brand colours were matched to the business's own shopfront, logo or photos (see PHOTO-SOURCES.md). Don't swap them for a generated palette.

| Token | Value |
|---|---|
| `--ink` | `#14212e` |
| `--muted` | `#4f5d6b` |
| `--rule` | `#d8dee5` |
| `--soft` | `#f5f6f8` |
| `--blue` | `#1f3fae` |
| `--blue-dk` | `#172f84` |
| `--red` | `#c8312b` |
| `--gold` | `#9a8136` |
| `--black` | `#000` |
| `--blue-tint` | `#eef3f9` |
| `--demo-ink` | `#eee` |
| `--error` | `#b42318` |
| `--field-border` | `#9aa6b2` |
| `--flag` | `#ffd166` |
| `--flag-ink` | `#111` |
| `--focus` | `#1d5fbf` |
| `--footer-ink` | `#c4ccd5` |
| `--keypad` | `#d8dde3` |
| `--keypad-edge` | `#9aa3ae` |
| `--keypad-ink` | `#2a3542` |
| `--lcd` | `#2346e8` |
| `--lcd-edge` | `#142c9e` |
| `--lcd-ink` | `#dfe8ff` |
| `--success` | `#2e7d4f` |
| `--success-bg` | `#f1f8f3` |
| `--success-ink` | `#1c4b30` |
| `--white` | `#fff` |

Rules: no raw hex outside `:root`. Body text and buttons pass WCAG AA (4.5:1). Form errors use `--error`, success uses `--success`, placeholder tags use `--flag`.

## Type
Fonts in use: Public Sans, Source Serif 4, VT323. Self-hosted from `fonts/` (OFL licences included). Two weights at most per family. No letter-spacing, no all-caps labels.

## Layout
Breakpoints: 479px, 519px, 560px, 639px, 640px, 760px, 899px, 900px. Content width comes from `.wrap`. Radius values in use: 2px, 3px, 6px.

## Interaction
- Tap areas at least 44px for buttons and phone links that stand on their own line.
- Pressed buttons darken (`filter:brightness(.88)`), they don't move.
- Colour transitions 150ms ease-out only. Reduced motion respected.
- Focus ring uses `--focus`, always visible.
- Light only (`color-scheme: light`); the brand colours are the look, so there is no dark theme.

## Images
Every photo has a WebP copy with the JPEG/PNG as fallback (`<picture>`). Link-preview image: `images/share-1200x630.jpg` (goes live in `og:image` once the site has a domain).
