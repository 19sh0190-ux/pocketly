<div align="center">

  [<img src="icon.svg?v=gold" width="128" height="128" alt="Pocketly logo">][site-link]

  <h3>Pocketly</h3>

  A responsive shopping and budgeting app with 13 tools for comparing prices, evaluating offers, and managing spending.
  <br>
  <strong>[Try Pocketly live »][site-link]</strong>
  <br>
  <br>
  [Report a bug][issue-link]
  ·
  [Request a feature][issue-link]
  ·
  [Android app][android-link]

  [![Deploy website][deploy-badge]][deploy-link]
  [![Made with vanilla JavaScript][js-badge]][files-link]
  [![Installable PWA][pwa-badge]][install-link]
  <br>
  [![No build step][build-badge]][run-link]
  [![Works offline][offline-badge]][offline-link]
  [![Styled with Tailwind][tailwind-badge]][tailwind-link]

</div>

## Overview

[Pocketly][site-link] is a **free, installable shopping and budgeting app** with 13 practical tools for comparing unit prices, decoding offers, spotting marketing tricks, and keeping spending in view. It runs entirely in the browser — there is no backend and no account to create.

The bundled interface and script live in `index.html`; `app.js` and `styles.css` mirror its JavaScript and CSS for easier editing. **No build step is required.**

## Features

### 13 money tools

1. True unit price comparison.
2. Offer decoder for bundles and cashback.
3. Marketing trick scanner.
4. Need-versus-want value check.
5. Shrinkflation detector.
6. EMI and BNPL cost decoder.
7. Subscription and auto-renewal cost check.
8. Smart cart and budget guard.
9. Work-time cost converter.
10. Cost-per-use value estimator.
11. Bundle-versus-single check.
12. Fair bank-offer split.
13. Repair-versus-replace advisor.

### Beyond the calculators

- Add **Decision notes** (reflection) to any tool result, save progress in this browser, and print or save a Pocketly report as PDF.
- Browse a glossary, cited research references, consumer finance resources, and a financial disclaimer from the **Documentation** view.
- Switch between **dark and light themes**, install the app, or share a summary.

## Files

This distribution of Pocketly consists of the following files:

  * [index.html][index-link], the bundled app: interface, styles, and script.
  * [app.js][appjs-link], a mirror of the inline JavaScript for easier editing.
  * [styles.css][styles-link], a mirror of the inline CSS for easier editing.
  * [service-worker.js][sw-link], the offline cache for the app shell.
  * [manifest.json][manifest-link], the web app manifest used when installing.
  * [icon.svg][icon-link], the Pocketly app icon.
  * [.github/workflows/deploy-pages.yml][deploy-link], the GitHub Actions workflow that publishes the site.

## Run the app

[Open `index.html` in a browser][index-link] to use the calculators. Tailwind CSS and the Plus Jakarta Sans / Inter fonts load from their CDNs.

When served from HTTPS or localhost, the app registers `service-worker.js` for offline support. The app shell and external resources need to load successfully at least once before they can be available offline. A `file://` copy still runs without a build step, but browsers do not allow it to register the service worker.

## Install and go offline

On a supported HTTPS host, use **Install app** when the browser offers installation. Otherwise, the button downloads a standalone HTML copy and shows instructions for adding it to a device's home screen.

## Data and learning limits

- When browser storage is available, reflections and report snapshots are stored in local browser storage on that device. They are not uploaded to a server. Use **Clear my data** in the report to remove them.
- Prices and seller terms are entered by the user; the app does not check live listings or merchant terms.
- Results are estimates for learning, not financial advice. Investment-growth examples are illustrative, not promises.

## Deploy to GitHub Pages

The GitHub Actions workflow in `.github/workflows/deploy-pages.yml` deploys the site from the repository root whenever changes are pushed to `main`. To deploy manually, run **Deploy website to GitHub Pages** from the repository's **Actions** tab.

For the first deployment, open **Settings → Pages** in the GitHub repository and set **Build and deployment → Source** to **GitHub Actions**. After deployment, the site URL is shown in the workflow run and in **Settings → Pages**.

## Interface motion

A lightweight motion layer is built into `index.html` as plain CSS and JS (no build step, so the standalone download and offline mode keep working):

- **Hero intro:** the Pocketly wordmark resolves letter by letter after the loading screen.
- **Shiny text:** a soft highlight sweeps across the header eyebrow and the savings total.
- **Rolling counter:** the savings total counts from its previous value to the new one.
- **Spotlight hover:** a cursor-tracked sheen lights panels, cards and the tool rail.
- **Click sparks:** short bursts radiate from clicked controls — white and gold in dark mode, black and gold in light mode.
- **Glint border:** a moving highlight orbits the primary action buttons.
- **Sliding tabs:** a springy gold pill glides between the 13 tool tabs.
- **Floating labels:** input labels sit inside the field and float up when focused or filled.
- **Copy confirmation:** Copy Split Bill and Share summary flip to a green “Copied!” state briefly.
- **Theme switch:** a sun / moon toggle with a sliding knob for dark and light mode.

All motion is skipped when the visitor prefers reduced motion, and the spark canvas and spotlight are hidden in print.

## Related projects

- [Pocketly for Android][android-link] — the same app packaged as an Android app with Capacitor.

[android-link]:      https://github.com/19sh0190-ux/pocketly-android
[appjs-link]:        https://github.com/19sh0190-ux/pocketly/blob/main/app.js
[build-badge]:       https://img.shields.io/badge/build-none%20needed-d4af37
[deploy-badge]:      https://github.com/19sh0190-ux/pocketly/actions/workflows/deploy-pages.yml/badge.svg?branch=main
[deploy-link]:       https://github.com/19sh0190-ux/pocketly/actions/workflows/deploy-pages.yml
[files-link]:        #files
[icon-link]:         https://github.com/19sh0190-ux/pocketly/blob/main/icon.svg
[index-link]:        https://github.com/19sh0190-ux/pocketly/blob/main/index.html
[install-link]:      #install-and-go-offline
[issue-link]:        https://github.com/19sh0190-ux/pocketly/issues
[js-badge]:          https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black
[manifest-link]:     https://github.com/19sh0190-ux/pocketly/blob/main/manifest.json
[offline-badge]:     https://img.shields.io/badge/offline-ready-10b981
[offline-link]:      #install-and-go-offline
[pwa-badge]:         https://img.shields.io/badge/PWA-installable-10b981
[run-link]:          #run-the-app
[site-link]:         https://19sh0190-ux.github.io/pocketly/
[styles-link]:       https://github.com/19sh0190-ux/pocketly/blob/main/styles.css
[sw-link]:           https://github.com/19sh0190-ux/pocketly/blob/main/service-worker.js
[tailwind-badge]:    https://img.shields.io/badge/Tailwind-CDN-06b6d4?logo=tailwindcss&logoColor=white
[tailwind-link]:     https://tailwindcss.com
