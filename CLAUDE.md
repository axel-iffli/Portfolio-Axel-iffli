# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page French-language portfolio for Axel Iffli (Strategy & Design / Marketing). The entire site — HTML structure, CSS styles, and JavaScript — lives in one self-contained file: `portfolio-axel fini.html` (note the space in the filename). There are no build tools, frameworks, dependencies, or package managers.

## Development Workflow

To preview the site, open the file directly in a browser:

```bash
# Linux/macOS
xdg-open "portfolio-axel fini.html"
open "portfolio-axel fini.html"

# Or serve locally to avoid CORS issues with any future assets
python3 -m http.server 8080
```

No build step, no compilation, no `npm install`.

## Architecture

The single HTML file is structured in this order:
1. `<head>` — Google Fonts imports (Bebas Neue, DM Serif Display, Space Mono) + all CSS in a `<style>` block
2. `<body>` — custom cursor elements, `<nav>`, then sections in order: hero → `#profile` → `#business` → `#impact` → `#creative` → unnamed skills/tools section → `#contact`
3. `<script>` block at the end of `<body>` — all JavaScript

## Design System (CSS Custom Properties)

All colors and fonts are defined as CSS variables on `:root` and must be used consistently:

| Variable | Value | Usage |
|---|---|---|
| `--acid` | `#C8FF00` | Primary accent — borders, highlights, interactive states |
| `--black` | `#050505` | Page background |
| `--dark` | `#0d0d0d` | Alternate section background |
| `--card` | `#111111` | Card backgrounds |
| `--border` | `#1e1e1e` | Dividers, borders |
| `--grey` | `#555` | Secondary/muted text |
| `--white` | `#f0f0f0` | Primary text |
| `--font-display` | Bebas Neue | Large titles and numbers |
| `--font-serif` | DM Serif Display | Decorative italic headings |
| `--font-mono` | Space Mono | Body text (default `font-family`) |

## JavaScript Patterns

Three behaviours are implemented via vanilla JS at the bottom of the file:

1. **Custom cursor** — `#cursor` (dot) and `#cursorRing` (ring) track the mouse. The dot follows exactly; the ring lerps with a 0.12 factor via `requestAnimationFrame`. The body has `cursor: none`.

2. **Scroll-reveal** — Any element with class `reveal` is observed by an `IntersectionObserver` (threshold 0.12). When it enters the viewport, `visible` is added, triggering the CSS transition (`opacity 0s→1, translateY 30px→0`). Stagger with `reveal-delay-1/2/3` (0.1s / 0.2s / 0.3s delays). To animate new elements, add `class="reveal"` (and optionally a delay class) to the element — no JS changes needed.

3. **Skill bar animation** — Elements with class `skill-bar-fill` must have a `data-width` attribute (numeric percentage). A separate `IntersectionObserver` (threshold 0.5) sets `bar.style.width` when the bar enters view.

4. **Hero parallax** — On scroll, the `.hero` section translates down at 30% scroll speed and fades out (fully gone at 600px scroll).

## Responsive Breakpoint

One breakpoint at `max-width: 768px`:
- Nav links hidden on mobile
- All multi-column grids (`profile-grid`, `business-layout`, `social-layout`, `strategy-grid`, `skills-grid`, `projects-visual-grid`, `metrics-row`) collapse to `grid-template-columns: 1fr`
- Padding reduced throughout
- Scroll hint hidden

## Section/Component Conventions

- Each content section starts with a `.section-label` (uses `data-num` attribute for the displayed number via `::before`) and a `.section-title` using `var(--font-display)`.
- Alternating section backgrounds: most sections use `var(--black)`; `#business` uses `var(--dark)` via `.business-section`.
- `.divider` elements are placed between sections as horizontal accent lines.
- Hover interactions consistently use `var(--acid)` as the highlighted color and `0.2s–0.4s` transitions.
- The marquee in `#business` works by duplicating content inside `.marquee-track` so the infinite `marquee` CSS animation appears seamless (the track is `width: max-content` and animates `translateX(0)` → `translateX(-50%)`).
