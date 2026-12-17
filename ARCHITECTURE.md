# Architecture: BOHAM Praia demo site

## Overview

A static design preview of a website for BOHAM Praia, a beach club in Barra Grande, Brazil. Two hand-written HTML pages and one PDF, served as plain files. There is no backend, build step or package manifest.

## Stack

| Layer | Choice | Notes |
|---|---|---|
| Frontend | Plain HTML with inline CSS and JavaScript | Fonts (Fraunces, Inter) from Google Fonts |
| Backend / API | None | |
| Data | None; `localStorage` and `sessionStorage` for the preview gate | |
| Hosting / deploy | GitHub Pages | Branch `main`, root folder, per `README.md` |
| External services | Google Fonts; outbound links to WhatsApp, Google Maps and Instagram | |

## Layout

```
index.html           the site: one long page (experience, day, eat, sunsets, kite, reviews, vision, visit)
capabilities.html    explainer page for the client: what could be edited through a CMS and which features could be added
CARDAPIO-BOHAM.pdf   the menu, linked from the "menu" buttons
README.md            publishing guide written for a non-technical reader
images/              not in the repo; README lists the eight photo file names the page looks for
```

## Key flows

1. **Preview gate:** an inline script at the end of `index.html` shows a password prompt. A client password allows a limited number of viewing sessions per browser (counted in `localStorage`); an owner password is not counted. `sessionStorage` keeps the tab unlocked.
2. **Links:** the `CONFIG` object in `index.html` holds every outbound URL. A loop wires each `[data-cta]` element to its link and hides buttons whose value is empty.
3. **Photos:** each `.ph[data-src]` slot probes its image in `images/`. If the file loads it replaces the gradient; if not, the gradient stays.

## Data model

None.

## Environments and deployment

One environment: GitHub Pages serving the root of `main`. Files were added through the GitHub web upload ("Add files via upload" commits). No environment variables. The exact live URL is Unknown: confirm with owner.

## Decisions worth knowing

- The repo is public because free GitHub Pages requires it (`README.md`). The gate is friction only; `README.md` says so and suggests Netlify or Vercel if real protection is needed.
- Empty `CONFIG` values hide buttons, so the page can be shown before every link is known.
