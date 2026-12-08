# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is the marketing site for **Neiley Law** (Neiley Law LLC), a family-law firm with offices in Carbondale and Rifle, Colorado, at **https://www.neiley.com**. It's a static site in plain HTML/CSS/JS with no build step, package manager, tests or linter. It's served by GitHub Pages (`git@github.com:Mica-Oz/Neiley.git`, with the domain set in `CNAME`), so pushing to the default branch deploys it.

The site was previously Aspen Valley Law and then Neiley & Morris (neileymorris.com: Aspen/Telluride, criminal defense/DUI). The criminal defense pages and the Telluride office are gone. Don't bring back old names, the old domain, or the camel-brown/navy branding. The brand source files (logos, palette, letterhead) are in `/Users/mica_oz/Documents/Design/brands/NL`.

## Running locally

There's nothing to build. Serve the repo root (VS Code Live Server is set to port 5502 in `.vscode/settings.json`), or:

```
python3 -m http.server 5502
```

Serve it over HTTP rather than opening files directly, because `main.js` is loaded from the absolute path `/assets/js/main.js`.

## Architecture

- **Every page is self-contained.** There are no templates or includes. The navbar, footer, Quick Exit safety bar, the inline `<head>` boot script, SEO meta and JSON-LD are copied into each of the ~40 HTML files. A change to shared chrome has to be made in every file (use grep), 
- **URL structure:** top-level pages (`attorneys.html`, `careers.html`, `privacy.html`, `thank-you.html`, `404.html`) plus directory-style pages (`family-law/<topic>/index.html`, `locations/{carbondale,rifle}/`). The Spanish pages (`es/`) and the Resources page were removed in Dec 2026 at the firm's request, so don't bring them back unless asked.
- **Paths:** CSS and internal links are relative (`../../assets/css/style.css`, `../../index.html#practice`), so they depend on page depth, but the script tag uses `/assets/js/main.js`. Keep that in mind when adding pages at a new depth.
- **Cache busting:** every page links `style.css?v=YYYYMMDD<letter>` and `main.js?v=...` with the same version string (currently `20261208a`). When you change the CSS or JS, bump the version in every HTML file.
- **SEO per page:** `<link rel="canonical">`, OG/Twitter meta, and a `<script type="application/ld+json" data-seo>` block (LegalService, Attorney, BreadcrumbList). When you add or remove a page, update `sitemap.xml` too . URLs are canonically `https://www.neiley.com/...` with www and a trailing slash for directories.
- **Head boot script** (inline, at the top of every page): sets `data-theme` (light by default, from `localStorage` `nl-theme`) and `data-motion` (`nl-motion` or prefers-reduced-motion), runs the once-per-session intro loader (`sessionStorage` `nl-intro`), handles cross-document view transitions (skipped when the URL has a `#hash`), and has a 7s fallback that clears `is-loading` in case `main.js` fails.
- **`assets/js/main.js`** is one IIFE with sections for preference toggles (theme, motion), motion (the hero video is attached in JS so phones get `hero-540.mp4` and data-saver/reduced-motion users get only the poster), navbar, contact intake, resources tools (now unused), homepage review rotator, Quick Exit, mobile menu, mobile call bar, and the loading screen.
- **Quick Exit** is on every page (a button plus the Esc key) and uses `location.replace()` to leave for a neutral site. The dismissible note ("For your privacy: …") is part of each page's markup. This is a safety feature for domestic-violence situations, so don't remove or weaken it.
- **Contact form** (only on `index.html`) posts to Web3Forms (`api.web3forms.com`) and goes to office@neiley.com. If the `data-intake-key` value starts with `YOUR_`, the JS blocks the submit and shows the phone number and email instead. On success it redirects to `thank-you.html`, which serves as the conversion page.
- **`assets/css/style.css`:** design tokens are at the top. The brand palette is `--g1`…`--g6` greens, `--nd`/`--n` neutrals and `--nl` off-white. Fonts are `--font-title: Perpetua` and `--font-base: Times`. Light and dark themes are switched by `:root[data-theme]`, and reduced motion by `:root[data-motion="reduce"]`.
- **Images:** `assets/images/new/` has the 2026 logo PNGs (named by palette code) and `assets/images/opt/` has optimized photos.

## Working conventions

- Commit messages are short, imperative, plain-English sentences (e.g. "Skip the page cross-fade when a link targets a #section").
- Analytics and Ads tags were removed during the rebrand. If tracking is added back, `privacy.html` has to stay accurate about third-party data sharing.

- The firm doesn't want roman numerals anywhere on the site.
