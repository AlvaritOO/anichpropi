# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static single-page marketing website for **Senna Aparthotel** — a furnished apartment rental business in Rancagua, Chile. All code lives in a single self-contained file: `index.html`.

## Development

No build step, package manager, or dependencies to install. To preview locally, open `index.html` directly in a browser or serve it with any static file server:

```bash
python3 -m http.server 8080
# or
npx serve .
```

There are no tests, linters, or CI pipelines configured.

## Architecture

Everything — HTML structure, CSS, and JavaScript — is embedded in `index.html` (~950 lines total). The file is organized in this order:

1. **`<head>`** — Google Fonts CDN link (Playfair Display + Lato), embedded `<style>` block
2. **CSS** — CSS custom properties (`--color-gold: #C9A96E`, `--color-dark`, etc.) followed by component styles; responsive breakpoints at `900px` and `600px`
3. **HTML body sections** — `#hero`, `#stats`, `#amenities`, `#pricing`, `#gallery`, `#contact`, `footer`; plus a floating WhatsApp CTA button
4. **Inline `<script>`** at end of `<body>` — hero slideshow timer (5 s auto-rotation), Intersection Observer for scroll-reveal animations, smooth-scroll nav

**External assets**: All property images are loaded from `aparthotelsenna.wordpress.com`. Google Fonts is the only other external dependency.

## Key Conventions

- Use CSS variables defined in `:root` for all colors and spacing — avoid hardcoding values.
- The gold accent color `#C9A96E` (`--color-gold`) is the brand primary; keep it consistent throughout.
- Scroll animations are driven by the `visible` class toggled via Intersection Observer — add `style="opacity:0; transform:translateY(20px)"` to new sections and let the observer handle reveal.
- The site targets Spanish-speaking users in Chile; all copy should remain in Spanish.
