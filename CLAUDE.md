# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static brand/marketing website for Maryam Alavi, an AI consultant for private (non-governmental) schools in Iran. No build system, no package manager, no framework — plain HTML/CSS/JS served as-is. The site is in Persian (Farsi) with RTL layout throughout.

Deployment target is Netlify (see memory note on Netlify Drop deploy in progress). Git remote: `https://github.com/maryalavi67/maryam-alavi-website.git`.

## Working with this repo

- No install/build/test/lint commands exist — there's nothing to run. To preview locally, open the HTML files directly in a browser or serve the folder with any static file server.
- All pages are hand-authored, standalone `.html` files (`index.html`, `services.html`, `about.html`, `contact.html`, `data-policy.html`, `demo-founder.html`, `demo-manager.html`). There is no templating engine — shared markup (header/nav, footer, brand SVG mark) is duplicated across every page and must be edited in each file individually when changed.
- Styling is layered: `css/style.css` is the base design system; `css/style-vibrant.css` is the active theme layer, `@import`ing `style.css` and overriding its custom properties with the current colorful palette. Every page links `css/style-vibrant.css` only — never link `style.css` directly. One shared script: `js/main.js`.
- Every page is `<html lang="fa" dir="rtl">`. Keep all new content in Persian and RTL-correct (use `inset-inline-start/end` rather than `left/right` in CSS, as the existing styles do).

## Architecture

**Styling** — `css/style.css` defines the design-system tokens and utility classes as CSS custom properties in `:root` (charcoal/surface/pearl/gold/sage/gray palette, `--radius`, `--maxw`, shadows) plus reusable classes (`.section`, `.card`, `.grid`/`.grid-2`/`.grid-3`/`.grid-4`, `.btn`/`.btn-gold`/`.btn-outline`, `.callout`, `.notice`, `.step`/`.steps`, `.tag`). `css/style-vibrant.css` is the currently active theme: it `@import`s `style.css` then redeclares the same custom properties with the colorful blue→violet→pink palette actually shown to visitors. Reuse the existing tokens/utility classes rather than introducing new one-off styles; if you need a new token or utility, add it to `style.css` so it stays available to any future theme layer. Font is Vazirmatn, loaded via Google Fonts `@import`.

**Behavior** — `js/main.js` is one `DOMContentLoaded` handler covering three concerns for every page: the mobile nav toggle (`.nav-toggle` / `.nav-links.open`), the footer year (`[data-year]`), and a generic scroll-reveal system that auto-tags elements matching `revealSelectors` (and children of any `.grid`) with `.reveal`/`.is-visible` via `IntersectionObserver`, respecting `prefers-reduced-motion`. New sections that should animate in on scroll just need the right class name or to live inside a `.grid` — no JS changes required.

**Contact form** (`contact.html`) submits via Netlify Forms: the `<form>` carries `name="contact"` and `data-netlify="true"`, plus a matching hidden `form-name` input and a `bot-field` honeypot — Netlify's build bot detects these from the static HTML at deploy time and provisions storage/notifications with no server code. The submit handler in `contact.html` does a `fetch('/', {method:'POST', ...})` with form-urlencoded data and shows an inline success/error message; only if that request fails does it fall back to building a `mailto:` link. This only works once the site is actually deployed on Netlify (see `netlify.toml` and `README.md`) — opening the HTML file locally will always hit the fetch failure path and fall through to mailto. There is still no analytics/tracking script anywhere in the codebase — don't assume any exists.

**Demo pages** (`demo-founder.html`, `demo-manager.html`) are explicitly fake/mock dashboards used as sales collateral to show prospective clients what a founder/manager panel could look like. Data on these pages is intentionally fabricated (labelled as such in the UI) — don't treat it as real content to "fix."

## Conventions to preserve

- Brand palette and the circular logo/brand-mark SVG must stay pixel-identical across every page's header and footer — copy the existing `<svg class="brand-mark">` block rather than redrawing it.
- Currency/dates in demo content use Persian numerals and the Jalali calendar year (e.g. `۱۴۰۵`) alongside Gregorian where relevant (see the footer year script).
- Keep new pages consistent with the existing nav structure (`index / خدمات / سیاست داده / درباره من / تماس`) and update the nav + footer link lists in *every* HTML file when adding or renaming a page.
