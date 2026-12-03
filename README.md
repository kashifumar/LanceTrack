# LanceTrack

**Track smarter. Bid better.**

LanceTrack is a Chrome extension for freelancers on Freelancer.com. It tracks which projects you have already reviewed and automatically hides them from future listings — so every time you search, you only see fresh, unreviewed projects.

It's the Freelancer.com sibling of [UpTrack](https://github.com/kashifumar/UpTrack), which does the same for Upwork.

## Built by

**Kashif Umar**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kashif%20Umar-blue?logo=linkedin)](https://www.linkedin.com/in/kashif-umar/)
[![GitHub](https://img.shields.io/badge/GitHub-kashifumar-181717?logo=github)](https://github.com/kashifumar)
[![X](https://img.shields.io/badge/X-@kashif__umar-black?logo=x)](https://x.com/kashif_umar)

[![Support my work](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/kashifumar)

---

## Contents

- [The Problem It Solves](#the-problem-it-solves)
- [Features](#features)
- [How It Works](#how-it-works)
- [Search](#search)
- [Installation](#installation)
- [Support This Project](#support-this-project)
- [Known Limitations](#known-limitations)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Challenges Solved](#challenges-solved)
- [Changelog](#changelog)
- [Privacy & Legal](#privacy--legal)
- [Privacy Policy](#privacy-policy)
- [Terms of Use](#terms-of-use)
- [Disclaimer](#disclaimer)

---

## The Problem It Solves

Freelancers on Freelancer.com often review dozens of projects in a session. The platform provides no built-in way to mark a project as reviewed, bid on, or skipped — every search refresh presents the same cards again. This leads to redundant reading, missed opportunities, and decision fatigue.

This extension fixes that by saving a decision against every project you interact with and acting on it automatically on future visits.

---

## Features

### Project Tracking

Mark any project with one of three statuses, either straight from the listing or from the project page:

| Status        | What it does                                                      |
| ------------- | ----------------------------------------------------------------- |
| ✓ Bid Done    | You placed a bid. Project is hidden from future listings.         |
| ✗ Skip        | You decided not to bid. Project is hidden from future listings.   |
| ⏱ Check Later | Still undecided. Project stays visible, with a status indicator.  |

### Budget-change flag

LanceTrack remembers the budget a project had when you marked it. If the client changes the budget later, a **Budget changed: old → new** flag appears on the project's listing card, on its project page and in the popup — so you can see it before opening the project again. Marking the project again (or clicking **Dismiss** in the popup) accepts the new budget.

Budgets are read wherever Freelancer.com shows them with a currency code: signed-in search cards and project pages. The public Browse Projects cards don't show a currency code, so they're not used for comparison.

### Smart Listing Filtering

- Already-reviewed projects are hidden the moment listings load
- Only fresh, unreviewed projects and Check Later projects remain visible
- Works on Freelancer.com's signed-in project search, the public **Browse Projects** pages, and skill listings
- Mark projects directly from the listing — no need to open each one
- Open your saved search with one click from the popup

### Data Portability

- Export your full project history and search settings to a JSON file
- Import that file back into any browser where LanceTrack is installed — merges by project, keeping the most recently updated record
- Export your project list to Excel at any time

### Privacy First

- All data is stored locally in your browser using `chrome.storage.local`
- No account required
- No project titles, search history, or personal data ever leave your machine
- Only an anonymous analytics ping is sent (on install, update, and browser startup), with no personal data — see [Privacy & Legal](#privacy--legal)

### Excel export

- One-click `.xlsx` export of the full tracked list via SheetJS

### Zero dependencies

- Pure vanilla JS — no bundler, no npm, no build step

---

## How It Works

### On Project Listings

Each project card is scanned automatically. Projects you have already marked **Bid Done** or **Skip** are hidden immediately, now and on every future visit. Every other card gets a small **✓ Bid Done · ✗ Skip · ⏱ Later** bar, so you can mark it without opening it. Cards marked **Check Later** stay visible with a status pill.

### On a Project Page

The same three buttons appear under the project title. Click one to mark the project — the button confirms your choice. If the budget has changed since you marked it, a flag next to the buttons shows the old and new budget. The toolbar re-injects itself if Freelancer.com's Angular frontend re-renders the page, and stays in place when you switch between the project's **Details** and **Proposals** tabs.

### The Popup

Click the extension icon to open the LanceTrack dashboard — four tabs:

**Projects** — Live stats (total tracked / bid / skipped / later), filterable by status, searchable by title. Each row has a status dropdown and a remove button. Export to Excel or reset everything from the footer.

**Search** — Save your search keywords, or paste a Freelancer.com search URL that already has your filters applied. Hit **Open Search** to open it in one click.

**Export / Import** — Export everything (projects + search settings) to a single JSON file, or import a previously exported file. Also a dedicated Excel export for projects only.

**About** — Version, author links, and legal links.

---

## Search

The **Search** tab gives you two ways to open your usual search in one click:

| Option          | What it opens                                                                 |
| --------------- | ----------------------------------------------------------------------------- |
| Search Keywords | Freelancer.com's project search for your keywords (`/search/projects?q=…`)    |
| Saved search    | Any `https://www.freelancer.com` search URL you paste — used instead of the keywords when filled in |

**Why a saved search URL instead of individual filters?** Freelancer.com identifies skills by numeric IDs (`projectSkills=3,9,13…`), and its budget and project-type parameter names aren't publicly documented. Rather than guess and risk filters being silently ignored, LanceTrack lets you set up filters on Freelancer.com itself — budget, project type, skills, languages, countries — and save that exact URL. It can never drift out of sync with Freelancer.com's own parameters.

---

## Installation

| Browser | Store                 |
| ------- | --------------------- |
| Chrome  | Chrome Web Store — coming soon |

> The store link will be added here once the listing goes live.

---

## Support This Project

I build and maintain free browser extensions and addons independently. I'm committed to keeping LanceTrack free — no paywalls, no premium lock-ins on core features.

If LanceTrack has saved you time or made bidding on Freelancer.com easier, consider supporting its continued development and maintenance.

[![Support my work](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/kashifumar)

Every contribution is genuinely appreciated — it directly supports the time spent on updates, bug fixes, and new features.

---

## Known Limitations

- **Chrome only** — Firefox and Edge versions are not available yet.
- **`www.freelancer.com` only** — Regional sites (such as freelancer.in or freelancer.co.uk) are not supported yet.
- **Contests are not tracked** — Only projects can be marked; contest cards in listings are left as they are.
- **No filter-by-filter search builder** — The Search tab uses keywords or a URL you copy from Freelancer.com (see [Search](#search)).
- **DOM dependency** — The extension relies on Freelancer.com's current page structure. If Freelancer.com updates its frontend, selectors may need to be updated. The relevant selectors are documented in the content script source.

---

## Architecture

```
lancetrack/
├── manifest.json            # MV3 manifest — host permissions + content script config
├── background.js            # Service worker — anonymous analytics ping on install, update and browser startup
├── shared/
│   ├── chrome-shim.js       # Aliases browser.* to chrome.*
│   └── project-utils.js     # Project key parsing, page detection, shared marking logic
├── db/
│   └── db.js                # Storage layer — chrome.storage.local wrapper
├── content/
│   ├── search.js            # Listings — hides marked projects, adds the card bar
│   ├── detail.js            # Project page — injects the action toolbar
│   └── content.css          # Injected styles — prefixed with .ltk- to avoid collisions
├── popup/
│   ├── popup.html           # Extension popup — four tabs
│   ├── popup.js             # Popup logic — render, filter, search, export, reset
│   ├── popup.css            # Popup styles
│   └── xlsx.full.min.js     # SheetJS bundled locally (MV3 CSP blocks external CDN scripts)
├── pages/
│   ├── import.html / .js    # Import runs in its own tab (a file picker closes the popup)
│   └── privacy.html         # Privacy Policy, Terms of Use, Disclaimer
└── icons/
    └── icon-16 / 32 / 48 / 96 / 128.png
```

### Storage Layer (`db/db.js`)

All persistence goes through `chrome.storage.local` — **not** `indexedDB`. This is a deliberate architectural choice.

Content scripts run in the origin of the host page (`https://www.freelancer.com`), so any `indexedDB` call from a content script writes to Freelancer.com's database, not the extension's. The popup runs in the extension origin (`chrome-extension://...`), so it would read from a completely separate database and see zero records. `chrome.storage.local` is scoped to the extension and accessible from all contexts — eliminating this split-brain problem entirely.

### Content Scripts

Two separate scripts handle two separate responsibilities, sharing helpers from `shared/project-utils.js`:

**`search.js`** — active on `/search/projects`, `/jobs` and `/job-search/projects`. Loads the set of hidden projects from storage, then watches the page with a `MutationObserver` for new cards as you scroll, filter or page through results. Hidden projects are collapsed immediately; every other card gets the action bar. A `cacheReady` flag gates all card processing until the storage read completes — preventing cards from being stamped as processed against an empty cache. Changes made in the popup or another tab are picked up live through `chrome.storage.onChanged`.

**`detail.js`** — active on `/projects/<skill>/<slug>` and its sub-pages (`/details`, `/proposals`). A `MutationObserver` waits for the project title to render, since Freelancer.com's Angular pages hydrate after the page loads. Once the title is found, the toolbar is injected beneath it. A second guard observer watches for Angular re-rendering removing the toolbar and automatically re-injects it.

### SPA Navigation Detection

Signed in, Freelancer.com is an Angular single-page application — moving from your dashboard to search, or from search to a project, doesn't reload the page. So the content scripts are injected on every `www.freelancer.com` page and decide what to do from the current URL, using a persistent `MutationObserver` that compares `location.href` on every DOM mutation.

### Project Identification

Freelancer.com project URLs look like `/projects/<skill>/<slug>`:

- **Listing link:** `/projects/full-stack-development/Digital-Assets-Marketplace-Development`
- **Project page:** `/projects/full-stack-development/Digital-Assets-Marketplace-Development/details`

Each project is stored under the lower-cased `<skill>/<slug>` pair, ignoring any sub-path.

---

## Tech Stack

| Layer              | Choice                        | Reason                                                                              |
| ------------------ | ----------------------------- | ----------------------------------------------------------------------------------- |
| Extension API      | Chrome Extensions (MV3)       | Current Chrome extension platform                                                   |
| JS                 | Vanilla ES2020                | No build step, no bundler, no dependencies                                          |
| Storage            | `chrome.storage.local`        | Shared across content scripts, popup, and service worker — no origin-scoping issues |
| DOM observation    | `MutationObserver`            | Only reliable way to detect Angular SPA route changes and async content rendering   |
| Spreadsheet export | SheetJS (`xlsx`)              | Bundled locally — MV3 CSP blocks external CDN scripts in extension pages            |
| Styles             | Plain CSS with `.ltk-` prefix | Avoids collisions with Freelancer.com's class names                                 |

---

## Challenges Solved

Building this extension against Freelancer.com's Angular frontend surfaced several non-obvious problems worth documenting.

**No project ID on listing cards** — Freelancer.com's numeric project ID only appears in the text of the project page itself, never on listing cards. Solved by identifying each project by its URL path instead: the `<skill>/<slug>` pair. Both parts are needed — the same slug under a different skill is a 404.

**Inconsistent URL casing** — Signed-in pages link to capitalised slugs (`Digital-Assets-Marketplace-Development`) while public pages use lower case, and project pages add sub-paths like `/details`. Solved by lower-casing the key and ignoring any sub-path, so a project marked on one page is recognised everywhere.

**Cards with no stable class names** — The signed-in search renders each card as a bare Angular element with generated classes only. Solved structurally: from a project's link, LanceTrack climbs to the largest element that still links to only that one project. The next level up — the result list — links to many projects, so that boundary is always the card, without depending on any class name.

**The whole card is a link** — On the signed-in search, each card is a single clickable link, so clicking an injected Skip button would also open the project. Solved by stopping clicks on the action bar from reaching the card.

**Two page layouts for the same project** — Signed-in and public project pages use completely different markup, and the signed-in page has a second heading in its chat widget. Solved with an ordered search for the title — signed-in header first, then the public header, then any heading outside the site's chrome — so the toolbar always lands under the real project title.

**Angular re-render wiping injected UI** — Angular can silently remove nodes that external scripts have injected. Solved with a toolbar guard observer that detects removal and automatically re-injects.

**Cache-before-DOM race condition** — The `MutationObserver` fires card-processing callbacks before the storage read completes, which would stamp cards as processed against an empty cache. Solved with a `cacheReady` flag that gates all scanning until storage has loaded.

**MV3 Content Security Policy** — Manifest V3 extension pages block scripts loaded from external CDNs. Solved by bundling SheetJS locally rather than loading it from a CDN URL.

---

## Changelog

**1.1.0** (Chrome)

- New: budget-change flag. LanceTrack saves a project's budget when you mark it, and flags the project on listings, on its page and in the popup if the client changes the budget later.
- Excel export now includes the budget when marked and the current budget.

**1.0.0** (Chrome)

- Initial release.

---

## Privacy & Legal

LanceTrack sends one anonymous ping when the extension is installed or updated, when your browser updates, and each time your browser starts. This contains: the event type, a random install ID (used only to count distinct installs), browser name and version, operating system, country (derived from your IP at request time — the IP itself is not stored), extension name, extension version, and an anonymous timestamp.

Everything you track — projects, statuses, budgets, search settings — is stored locally in your browser using `chrome.storage.local`, taken directly from the Freelancer.com pages you visit (project title, URL, budget) or entered by you (search settings). It is never transmitted to us or anyone else — but because it's still handled by the extension, it's disclosed below as its own category, separate from the analytics ping.

Full details below.

---

## Privacy Policy

### What we collect

**Sent to us** (one anonymous ping when the extension is installed or updated, when your browser updates, and each time your browser starts; used for aggregate analytics):

- Browser name and version
- Operating system
- Country — derived from your IP address at request time. The IP address itself is not logged or stored.
- Extension Name
- Extension version
- An anonymous session timestamp
- The event that triggered the ping (install, extension update, browser update, or browser startup)
- A random install ID, generated by the extension when it is installed. It is not derived from you, your device, or your browser, contains no personal information, and is used only to count how many distinct installs exist. It is deleted when you uninstall the extension; reinstalling creates a new one.

**Stored locally on your device only** (never sent to us or anyone else):

- Project titles and URLs, taken from the Freelancer.com pages you visit, for projects you mark Bid Done, Skip, or Check Later
- The status and timestamps you assign to each tracked project
- The budget shown for each tracked project when you marked it, and a changed budget if one is seen later
- Your saved search keywords and saved search URL

You can view, export, or permanently delete all of this local data at any time from the extension's popup.

### What we do NOT collect

- Personal data of any kind (name, email, address, or similar)
- Any information that could identify you as an individual
- Anything beyond what's listed above — no keystrokes, clicks, browsing history outside of projects you've explicitly marked, or content from any site other than the Freelancer.com pages this extension is designed to work with

### How data is used

The data sent to us (the analytics ping) is used solely for aggregate analytics — understanding which regions use the extension and which browsers need to be supported. It is never used to identify an individual user and never influences the product in a user-specific way.

The data stored locally on your device is used only to power the extension's own features — showing your tracked projects, hiding ones you've already reviewed, and opening your saved search. It never leaves your browser.

### Data retention

Individual analytics pings (the fields listed above — never your IP address) are retained for up to 90 days so distinct installs can be counted, then deleted. Aggregated counts may be kept longer. The IP address is discarded immediately after the country is derived.

### Third parties

None. Data is not shared with, sold to, or processed by any third party.

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kashif%20Umar-blue?logo=linkedin)](https://www.linkedin.com/in/kashif-umar/)
[![GitHub](https://img.shields.io/badge/GitHub-kashifumar-181717?logo=github)](https://github.com/kashifumar)
[![X](https://img.shields.io/badge/X-@kashif__umar-black?logo=x)](https://x.com/kashif_umar)

---

## Terms of Use

- LanceTrack is provided as-is, free of charge, for personal productivity use.
- The user is solely responsible for complying with Freelancer.com's own Terms of Service while using this extension.
- The developer is not liable for any action taken by Freelancer.com against a user's account as a result of using this extension.
- The extension may stop functioning if Freelancer.com makes changes to its website structure. No guarantee is made regarding continued compatibility.
- There is no guarantee of uptime, feature availability, or continued maintenance of the extension.
- The developer reserves the right to discontinue the extension at any time without notice.

---

## Disclaimer

- LanceTrack is an independent tool and is not affiliated with, endorsed by, sponsored by, or connected to Freelancer Technology Pty Limited (Freelancer.com) in any way.
- "Freelancer" and "Freelancer.com" are trademarks of Freelancer Technology Pty Limited. All rights belong to their respective owners.
- All project listings and data displayed by this extension are sourced from Freelancer.com's own website. LanceTrack does not generate, modify, or misrepresent any project listing content.

---

_Last updated: November 2026_
