# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static brand/marketing website for Maryam Alavi, an AI consultant for private (non-governmental) schools in Iran. No build system, no package manager, no framework — plain HTML/CSS/JS served as-is. The site is in Persian (Farsi) with RTL layout throughout.

Deployment target is Netlify (see memory note on Netlify Drop deploy in progress). Git remote: `https://github.com/maryalavi67/maryam-alavi-website.git`.

## Working with this repo

- No install/build/test/lint commands exist — there's nothing to run. To preview locally, open the HTML files directly in a browser or serve the folder with any static file server.
- All pages are hand-authored, standalone `.html` files (`index.html`, `services.html`, `about.html`, `contact.html`, `data-policy.html`, `demo-founder.html`, `demo-manager.html`). There is no templating engine — shared markup (header/nav, footer, brand SVG mark) is duplicated across every page and must be edited in each file individually when changed.
- One shared stylesheet: `css/style.css`. One shared script: `js/main.js`.
- Every page is `<html lang="fa" dir="rtl">`. Keep all new content in Persian and RTL-correct (use `inset-inline-start/end` rather than `left/right` in CSS, as the existing styles do).

## Architecture

**Styling** — `css/style.css` is a single design-system file built on CSS custom properties defined in `:root` (charcoal/surface/pearl/gold/sage/gray palette, `--radius`, `--maxw`, shadows). Reuse these tokens and existing utility classes (`.section`, `.card`, `.grid`/`.grid-2`/`.grid-3`/`.grid-4`, `.btn`/`.btn-gold`/`.btn-outline`, `.callout`, `.notice`, `.step`/`.steps`, `.tag`) rather than introducing new one-off styles. Font is Vazirmatn, loaded via Google Fonts `@import`.

**Behavior** — `js/main.js` is one `DOMContentLoaded` handler covering three concerns for every page: the mobile nav toggle (`.nav-toggle` / `.nav-links.open`), the footer year (`[data-year]`), and a generic scroll-reveal system that auto-tags elements matching `revealSelectors` (and children of any `.grid`) with `.reveal`/`.is-visible` via `IntersectionObserver`, respecting `prefers-reduced-motion`. New sections that should animate in on scroll just need the right class name or to live inside a `.grid` — no JS changes required.

**Contact form** (`contact.html`) has no backend: on submit, JS builds a `mailto:` link from the form fields and opens it, so the visitor's own email client sends the message. There is no server-side form handling, no Netlify Forms attribute, and no analytics/tracking script anywhere in the codebase — don't assume any exists.

**Demo pages** (`demo-founder.html`, `demo-manager.html`) are explicitly fake/mock dashboards used as sales collateral to show prospective clients what a founder/manager panel could look like. Data on these pages is intentionally fabricated (labelled as such in the UI) — don't treat it as real content to "fix."

## Conventions to preserve

- Brand palette and the circular logo/brand-mark SVG must stay pixel-identical across every page's header and footer — copy the existing `<svg class="brand-mark">` block rather than redrawing it.
- Currency/dates in demo content use Persian numerals and the Jalali calendar year (e.g. `۱۴۰۵`) alongside Gregorian where relevant (see the footer year script).
- Keep new pages consistent with the existing nav structure (`index / خدمات / سیاست داده / درباره من / تماس`) and update the nav + footer link lists in *every* HTML file when adding or renaming a page.
