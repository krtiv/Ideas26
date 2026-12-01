# Reference: "Muslims Day" UI/UX Hackathon 2026 submission

Source: https://abiruiux.github.io/muslims-day-ui-2026/final-ui.html
Fetched: 2026-12-01

Saved locally in this folder:
- `final-ui.html` — Home Screen & live interactive prototype
- `design-system.html` — Design System & Theme Guide
- `rationale.html` — Design Rationale (1-page, print-to-PDF)

## What it is

Not a slideshow of screenshots — a fully coded, live, interactive 3-page HTML
micro-site submitted for a hackathon (prayer-times / Islamic companion app,
Bengali UI). All three pages share a top "suite nav" so a reviewer can hop
between them.

## 1. Presentation format for the UI (`final-ui.html`)

- Real HTML/CSS/JS rendered inside device-frame shells (390×844 phone,
  360×800 compact, 800×1280 tablet) — not static images.
- A sticky "judges' verification toolbar" lets the viewer toggle, live:
  - Device size (phone / compact / tablet, side-by-side)
  - Light/dark theme
  - Time-of-day sky (morning/day/dusk/night) — drives animated SVG
    sun/stars/mosque-silhouette backgrounds
  - Free vs Premium plan (toggles ad placements on/off)
  - Text scale 90–150% (accessibility stress test)
  - Module show/hide modal (toggle any of the 17 home-screen modules)
  - A live brand color-token picker to re-skin the whole screen
- Makes the presentation interactive rather than static — the strongest
  technique in the whole piece.

## 2. How UX rationale is explained (`rationale.html`)

- Lives on its own page, styled as a printable one-pager (real
  `@media print` CSS + a "Save as PDF" button).
- Numbered sections tied to named UX principles, e.g.:
  1. Core problem & decision → *Progressive Disclosure*
  2. Feature discovery → three-tier navigation
  3. Six-zone information hierarchy (Zone A = first viewport, etc.),
     shown as a small card grid
- Short paragraphs: problem → principle → concrete implementation. No essays.

## 3. Design system page (`design-system.html`)

Sections: semantic color tokens (light/dark), type scale across 3 scripts
(Latin/Bangla/Arabic) with tabular numerals, spacing/radius/icon scale,
core components & interactive states, a "3 content states" stress test
(hackathon-required), and multiplatform token export (Flutter/KMP).

## 4. Visual/technical style

CSS custom-property design tokens, WCAG-contrast notes inline, custom
webfonts (Bornomala for Bangla, Amiri for Arabic), SVG icon sprite sheet,
animated day/night sky scenes, smooth transitions throughout.

## Takeaways for presenting our own app's UI/UX

Reusable techniques, roughly by ROI if scaling down from the full approach:

1. **Separate the three concerns** — prototype / design system / rationale —
   into distinct pages or sections. Cheap, big clarity win, no code needed.
2. **A one-page rationale doc** that names the UX principle behind each
   decision (progressive disclosure, hierarchy, discovery). Cheap, high
   value, works even with static screenshots instead of a live prototype.
3. **A toggle toolbar** (theme / device size / states) — only worth building
   if we already have a live HTML prototype to drive; skip for
   Figma/screenshot-based presentations.
4. **Device-frame live rendering instead of screenshots** — most expensive
   part. Only worth it if there's already a working web/React prototype.
   For native apps (iOS/Android/Flutter), prefer embedding real screen
   recordings or a Figma interactive prototype instead of hand-coding this.

Open question to resolve before applying this to our app: what stack is our
app's UI built in (web, React Native, Flutter, native)? That determines
whether technique #4 is realistic or whether we substitute Figma/video.
