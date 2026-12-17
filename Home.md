# Home

**ICSE Class X Resources** (`icse.shekharjha.tech`) is a zero-build-runtime, static web application for ICSE Class 10 students to browse, read, compare, and practice with past board papers, specimen papers, question banks, and study notes. It is engineered to run entirely on **Cloudflare Pages** and the **Firebase Spark (free) tier** with no custom backend server.

## Key Features

- **Searchable Resource Library**: 220+ curated PDFs across 14 ICSE subjects with smart query parsing (subject aliases, years, and paper types), bookmarks, and download/open counters.
- **Built-in PDF.js Reader & Split-Screen Compare**: In-browser reader with zoom, fit-width, fullscreen, keyboard/touch navigation, reading progress persistence, and side-by-side paper comparison.
- **Timed Exam Mode**: Real ICSE reading and writing timers with audio alerts (`assets/beep.mp3`), automatic marking-scheme page locking (`msFrom`) until submission, and local/cloud Exam History.
- **Student Hub / Arena (`/acc/`)**:
  - **Signed-In-Only Gate**: Verified accounts only; zero guest/bot Firestore reads.
  - **Leaderboards**: Daily, Weekly, Monthly, and All-Time XP rankings stored in single-document maps (`leaderboards/{boardId}`) with 5-minute client caching and read-before-patch multi-device sync.
  - **Async Paper Duels & Claim-Lock Lobby**: Challenge friends via 6-character duel codes or claim open public challenges in `stats/duel-lobby` (4-hour exclusive lock, anti-cheat timestamp verification, automatic lock-expiry recovery, and verified creator-only deletion).
  - **Public Study Nicknames**: Cross-device `3–20` character handles synced via `users/{uid}.prefs.nick`.
- **GitHub-Backed Admin CMS (`/admin/`)**: Browser-based management console authenticated with a GitHub Personal Access Token (PAT) to upload PDFs, edit `data/resources.json`, inspect GA4 analytics, and moderate the Arena (leaderboards, lobby pruning, duel inspection).
- **Edge-Gated PDF Delivery & Build-Time SEO**: Cloudflare Pages Function (`functions/pdfs/[[path]].js`) prevents direct hotlinking of raw `/pdfs/*` URLs, while `scripts/build-seo.js` generates `sitemap.xml` and static landing pages at deploy time.

## Tech Stack Summary

| Layer | Technology |
| :--- | :--- |
| Frontend | Vanilla HTML5, CSS3 (glassmorphic dark/light themes), ES2020+ JavaScript (no framework runtime) |
| PDF & QR Rendering | Vendored PDF.js (`assets/vendor/pdf.min.js`, `pdf.worker.min.js`), `qrcode.min.js` |
| Auth & Database | Firebase Authentication (Google + Email/Password) & Cloud Firestore via vendored `firebase-lite.js` and Firestore REST API |
| Hosting & Edge | Cloudflare Pages (production branch `website`), `_headers` (strict CSP), `_redirects`, Pages Function (`functions/pdfs/[[path]].js`) |
| CMS & Storage | GitHub REST API (`assets/js/admin-gh.js`) committing directly to `data/resources.json` and `pdfs/` |
| Build & SEO Tooling | Node.js scripts (`scripts/write-firebase-config.js`, `scripts/build-seo.js`, `scripts/check-links.js`) |

## Wiki Navigation

- [[Getting Started]] — Prerequisites, local server setup, environment variables, and Cloudflare Pages deployment.
- [[Architecture & Directory Structure]] — System diagram, annotated file tree, and core data lifecycles.
- [[Usage & API Reference]] — Edge function routes, Firestore schema, client-side JS APIs, and CLI build scripts.
- [[Development & Contributing]] — Validation checks, branching model, and dependency troubleshooting.

---

# Getting Started

## Prerequisites

- **Node.js** (v18+ recommended) — required for build, link validation, and syntax checks (`scripts/*.js`).
- **Python 3** (or any static HTTP server such as `npx serve`) — PDF.js requires HTTP/HTTPS and will not run over `file://`.
- **Firebase Project (Spark Free Tier)** — optional for pure offline/local browsing; required for Auth, cloud sync, counters, leaderboards, and duels.
- **Cloudflare Pages** — for production hosting, `_headers`/`_redirects`, and `functions/pdfs/[[path]].js`.
- **GitHub Personal Access Token (PAT)** — required only if using the `/admin/` CMS to commit changes to the repository.

## Installation

This repository has no `package.json` runtime dependencies; all third-party libraries are vendored under `assets/vendor/`.

```bash
git clone https://github.com/jhakumarshekhar11/icse.git
cd icse
git checkout website
```

To verify all PDF paths in `data/resources.json` exist and contain no duplicate IDs:

```bash
node scripts/check-links.js
```

## Configuration Guide

### Build-Time Environment Variables (Cloudflare Pages)

`scripts/write-firebase-config.js` injects Firebase credentials into `assets/js/firebase-config.js` at deploy time so keys do not need to be committed to Git. If none are set, the script exits cleanly and leaves the committed file intact.

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `SITE_URL` | No | `https://icse.shekharjha.tech` | Base canonical URL used by `scripts/build-seo.js` for `<link rel="canonical">`, Open Graph tags, and `sitemap.xml`. |
| `ROOT` | No | Repository root (`..` from `scripts/`) | Override working root directory for `scripts/build-seo.js`. |
| `FIREBASE_API_KEY` | No* | `""` (in `firebase-config.js`) | Firebase Web API key. *When empty, Auth/Sync/Arena features stay disabled.* |
| `FIREBASE_AUTH_DOMAIN` | No* | `""` | Firebase Auth domain (e.g., `your-project.firebaseapp.com` or custom auth domain). |
| `FIREBASE_PROJECT_ID` | No* | `""` | Firebase project ID used by `firebase-lite.js` and Firestore REST endpoints. |
| `FIREBASE_APP_ID` | No* | `""` | Firebase Web App ID. |
| `GOOGLE_ONE_TAP_CLIENT_ID` | No | `""` | Optional Google OAuth Web Client ID to enable Google One Tap sign-in. |

### Static Configuration Files

- **`assets/js/config.js`**: Site-wide metadata (`portfolioUrl`, `notice`), popularity tier thresholds, and Timed Exam defaults (`schemeWords`, `noSchemeTypes`).
- **`assets/js/firebase-config.js`**: Public `window.ICSE_FIREBASE` keys and `window.ICSE_ACCOUNT` options (`google`, `email`, `minPassword: 8`, `maxProgress: 60`, `maxHistory: 200`, and SHA-256 `adminEmailHashes`).
- **`assets/js/admin-config.js`**: GitHub target (`owner`, `repo`, `branch: "website"`, `allowedUsers`, `maxPdfMB: 25`, `idleMinutes: 30`, `commitPrefix: "[admin]"`) and GA4 public identifiers (`propertyId`, `clientId`).
- **`data/exams.json`**: Board exam countdown dates. `[TODO: Add details on exact schema if extended beyond exam date entries]`

## Running Locally

### Development Mode

Serve the repository root with any local HTTP server:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Note that `python3 -m http.server` does not execute Cloudflare Pages Functions (`functions/pdfs/[[path]].js`) or `_headers`. To test the edge function and headers locally, use Cloudflare Wrangler:

```bash
npx wrangler pages dev .
```

### Production Build (Cloudflare Pages)

Cloudflare Pages runs the following build command on pushes to the `website` branch with build output directory `/`:

```bash
node scripts/write-firebase-config.js && node scripts/build-seo.js
```

> **Warning:** `scripts/build-seo.js` rewrites `index.html` in place and generates static `<subject>/...` landing directories and `sitemap.xml`. Never run it directly inside your primary working tree unless you intend to discard the generated files before committing.

---

# Architecture & Directory Structure

## High-Level System Architecture

The application uses a **thick-client static architecture** backed by three managed cloud services, keeping operational costs at $0 under normal ICSE traffic:

1. **Cloudflare Pages + Edge Function**: Serves static HTML/CSS/JS/JSON and intercepts `/pdfs/*` requests so raw PDFs are only streamed to same-origin UI fetches (`X-Requested-By: icse-ui`).
2. **Firebase Auth + Cloud Firestore**: Handles student sign-in and stores user progress (`users/{uid}`), single-doc leaderboard maps (`leaderboards/{boardId}`), async duels (`duels/{code}`), the open stranger lobby (`stats/duel-lobby`), and lightweight counters (`stats/*`).
3. **GitHub REST API (Admin Only)**: The `/admin/` SPA commits catalog updates (`data/resources.json`) and new PDFs (`pdfs/*`) directly to the `website` branch, which triggers an automatic Cloudflare Pages rebuild.

```mermaid
flowchart LR
  Browser["Student Browser (HTML/CSS/JS + PDF.js)"]
  CF["Cloudflare Pages (Static Assets + _headers)"]
  Fn["Pages Function (/pdfs/[[path]].js)"]
  FBAuth["Firebase Auth (Google / Email)"]
  FS["Cloud Firestore (SDK + REST API)"]
  Admin["Admin SPA (/admin/)"]
  GH["GitHub REST API (website branch)"]

  Browser -->|"Pages, JS, CSS, JSON"| CF
  Browser -->|"PDF fetch (X-Requested-By: icse-ui)"| Fn
  Fn -->|"302 to /?file=id (if direct nav)"| Browser
  Fn -->|"Stream PDF bytes"| CF
  Browser -->|"Sign in / ID Token"| FBAuth
  Browser -->|"Sync, Leaderboards, Duels, Counters"| FS
  Admin -->|"PAT Commits (resources.json, PDFs)"| GH
  GH -->|"Webhook Deploy (build-seo.js)"| CF
  Admin -->|"Arena Moderation (Bearer Token)"| FS
```

## Annotated Directory Structure

```text
icse-website/
├── index.html                    # Main resource library, search UI, PDF reader modal, and #hubBanner
├── _headers                      # Strict CSP (no unsafe-inline scripts), HSTS, and per-path cache headers
├── _redirects                    # Legacy 301 redirects (/resource/* -> /*)
├── robots.txt                    # Search crawler directives
├── favicon.svg                   # Site icon
├── README.md                     # Project overview and operations guide
├── about/index.html              # About page (also used as template shell by build-seo.js)
├── acc/index.html                # Student Hub / Arena (Overview, Leaderboards, Paper Duels)
├── admin/index.html              # Admin CMS (Library, Taxonomy, Requests, Analytics, Arena tabs)
├── auth/action/index.html        # Custom Firebase Auth email action handler (verify/reset password)
├── privpol/index.html            # Privacy Policy page
├── tos/index.html                # Terms of Service page
├── data/
│   ├── resources.json            # Master catalog (14 subjects, 220 resources, examDefaults, tiers)
│   ├── exams.json                # Board exam countdown schedule
│   └── seo.json                  # Subject/type aliases and keyword phrases for build-seo.js
├── functions/
│   └── pdfs/[[path]].js          # Cloudflare Pages Function blocking direct PDF hotlinking
├── scripts/
│   ├── write-firebase-config.js  # Injects FIREBASE_* env vars into assets/js/firebase-config.js
│   ├── build-seo.js              # Generates sitemap.xml, JSON-LD, and static subject/paper pages
│   ├── check-links.js            # Validates every resource file path and checks for duplicate IDs
│   └── firebase-entry.js         # esbuild entry point for rebuilding assets/vendor/firebase-lite.js
└── assets/
    ├── beep.mp3                  # Timed exam audio alert
    ├── og.jpg                    # Open Graph preview image
    ├── css/
    │   ├── style.css             # Core library, reader, modal, and banner styles
    │   ├── acc.css               # Student Hub / Arena desktop + mobile styles
    │   └── admin.css             # Admin CMS + Arena moderation tab styles
    ├── vendor/
    │   ├── firebase-lite.js      # Minified IIFE bundle of used Firebase Auth + Firestore SDK calls
    │   ├── pdf.min.js            # Vendored PDF.js runtime
    │   ├── pdf.worker.min.js     # Vendored PDF.js Web Worker
    │   └── qrcode.min.js         # Client-side QR generator for share dialogs
    └── js/
        ├── config.js             # Site config, tier calculation, and lazy script loader
        ├── firebase-config.js    # Firebase project keys & account policy options
        ├── theme-boot.js / theme.js # Flicker-free theme initialization and toggle
        ├── nav.js / to-top.js    # Mobile nav drawer and back-to-top button
        ├── analytics.js          # Deferred GA4 loader and visitor statistics notice
        ├── counter.js            # Batched/debounced Firestore download, open, and exam counters
        ├── viewer.js             # PDF.js reader, lazy page rendering, and marking-scheme page lock
        ├── compare.js            # Split-screen PDF comparison viewer
        ├── exam.js               # Timed exam state machine, PDF metadata scanner, and history
        ├── app.js                # Main library controller, smart search, nudges, and #hubBanner
        ├── account.js            # Firebase Auth, cloud sync, nickname API, and leaderboard auto-sync
        ├── acc.js                # Student Hub UI (streaks, 4-period leaderboards, Claim-Lock duels)
        ├── action.js             # Email verification & password reset handler for /auth/action/
        ├── paper-page.js         # Helper script for generated static paper landing pages
        ├── admin-config.js       # Admin GitHub repo and GA4 config
        ├── admin-gh.js           # GitHub REST API wrapper (read, commit, history, undo)
        ├── admin-keywords.js     # Client-side PDF keyword extraction for auto-tagging
        ├── admin-analytics.js    # GA4 Data API dashboard inside /admin/
        ├── admin-arena.js        # Admin Arena moderation module (listens to adm:tab)
        └── admin.js              # Core Admin CMS controller
```

## Core Data Flows

### 1. Edge-Gated PDF Delivery
When a user opens or downloads a paper, `viewer.js` / `app.js` fetches `/pdfs/<file>` with `X-Requested-By: icse-ui`. The Cloudflare Pages Function checks `X-Requested-By`, `Sec-Fetch-Mode !== 'navigate'`, `Sec-Fetch-Dest !== 'document'`, and same-origin `Sec-Fetch-Site`. Direct browser navigations or external hotlinks are redirected (`302`) to `/?file=<resourceId>`.

### 2. Timed Exam → Cloud Sync → Leaderboard Auto-Sync
1. Student completes a timed paper in `exam.js` and logs a score; `exam.js` saves to `localStorage` and dispatches `exam:history`.
2. `account.js` merges local history, progress, bookmarks, preferences (`prefs.nick`), and duels into `users/{uid}` (protecting `status === 'done'` duels from being overwritten by stale devices).
3. `account.js` schedules `syncLeaderboards()`, which computes period XP (`exams * 50 + duelWins * 30 + duelsPlayed * 15 + globalStreak * 10`), performs a `GET` on `leaderboards/{boardId}` to respect higher values from other devices, and `PATCH`es only the user's `uid` field with a 60-second cooldown and per-patch anti-tamper step caps (`+150 XP`, `+3 exams`, `+2 wins`).

### 3. Async Paper Duel Claim-Lock Lifecycle
1. **Create**: Creator selects a scored timed attempt (`#duelCreatorScore` is `readonly`), writes `duels/{code}` (`status: "open"`), and optionally registers a compact summary entry in `stats/duel-lobby`.
2. **Claim-Lock**: An opponent accepts the duel, updating `duels/{code}` to `status: "claimed"` with `oUid`, `oName`, and `claimedAt` (4-hour TTL = `14400s`), and removes the code from `stats/duel-lobby`.
3. **Complete or Recover**: The opponent must complete a timed exam started *after* `claimedAt` to submit their score (`status: "done"`). If they release the lock or the 4-hour TTL expires, `restoreToLobby()` / `refreshMyDuels()` returns open public challenges to `stats/duel-lobby`.

---

# Usage & API Reference

## 1. Cloudflare Pages Function Endpoint

### `GET /pdfs/:path*`
Implemented in `functions/pdfs/[[path]].js`.

| Condition | Required Headers | Response |
| :--- | :--- | :--- |
| Valid UI Fetch | `X-Requested-By: icse-ui`, `Sec-Fetch-Mode != navigate`, `Sec-Fetch-Dest != document`, `Sec-Fetch-Site: same-origin` (or absent) | `200 OK` streaming PDF bytes with `Cache-Control: private, no-cache` and `X-Robots-Tag: noindex, nofollow`. |
| Direct Navigation / Hotlink | Missing header or navigation request | `302 Found` with `Location: https://icse.shekharjha.tech/?file=<id>` (or `/` if unmapped) and `Cache-Control: no-store`. |

## 2. Firestore Collections & REST Schema

All Arena and Student Hub requests use the Cloud Firestore REST API (`https://firestore.googleapis.com/v1/projects/{projectId}/databases/(default)/documents/...`) authenticated with `Authorization: Bearer <firebaseIdToken>`.

| Collection / Doc Path | Access Model | Purpose & Fields |
| :--- | :--- | :--- |
| `users/{uid}` | Owner (`request.auth.uid == uid`) | Synced account state: `saved`, `history`, `progress`, `prefs` (including `nick`), `duels`. |
| `leaderboards/{boardId}` | Verified signed-in users (`d-YYYY-MM-DD`, `w-YYYY-WNN`, `m-YYYY-MM`, `global`) | Single-doc map keyed by `{uid}`: `{ n, xp, ex, dw, st, at }`. |
| `duels/{code}` | Verified signed-in users (6-char code) | `{ rid, mins, total, status, public, cUid, cName, cScore, cMs, oUid, oName, oScore, oMs, claimedAt, at }`. |
| `stats/duel-lobby` | Verified signed-in users | Single-doc map keyed by duel `{code}`: `{ rid, sub, mins, total, cUid, cName, cScore, at }`. |
| `stats/downloads` | Public read / restricted increment | Download counts keyed by resource `id`. |
| `stats/activity` | Public read / restricted increment | Paper open and timed exam start counters. |
| `stats/live` | Public/session heartbeat | Active session presence fields (`s_*`), prunable via Admin. |

**Example Leaderboard Entry Patch (`PATCH /leaderboards/global?updateMask.fieldPaths={uid}`):**

```json
{
  "fields": {
    "abc123uid": {
      "mapValue": {
        "fields": {
          "n":  { "stringValue": "Centum_2027" },
          "xp": { "integerValue": "340" },
          "ex": { "integerValue": "5" },
          "dw": { "integerValue": "2" },
          "st": { "integerValue": "3" },
          "at": { "integerValue": "1765972800" }
        }
      }
    }
  }
}
```

> **Note:** `[TODO: Commit firestore.rules to the repository or link its canonical copy]` — `firestore.rules` is deployed in Firebase Console and is not currently checked into the repo root.

## 3. Client-Side Global JavaScript APIs

### `window.Account` (`assets/js/account.js`)
- `Account.open()` / `Account.openSettings()` / `Account.logout()` — Open auth/settings modals or sign out.
- `Account.signedIn()` / `Account.uid()` / `Account.user()` / `Account.isAdmin()` — Inspect current session state.
- `Account.nick()` / `Account.setNick(str)` — Get or set the student's `3–20` char nickname (`^[A-Za-z0-9_-]{3,20}$`) and trigger sync.
- `Account.getToken()` — Returns a Promise resolving to the current Firebase ID token (initializing Auth if needed).
- `Account.syncLeaderboards(opts)` — Syncs `{ periods: ['daily','weekly','monthly','global'] }` to Firestore; returns `{ synced, skipped, failed }`.

### `window.Exam` (`assets/js/exam.js`)
- `Exam.prompt(resource)` / `Exam.active()` / `Exam.history()` — Launch timed exam dialog, inspect active session, or read attempt history.
- `Exam.info(pdfDoc)` / `Exam.detect(pdfDoc, words)` — Console helpers to test PDF time/marks extraction and marking-scheme page detection.
- `Exam.beep()` — Test audio alert playback (`assets/beep.mp3`).

### `window.Viewer` (`assets/js/viewer.js`)
- `Viewer.open(resource)` / `Viewer.close()` / `Viewer.goTo(page)` / `Viewer.isOpen()` — Control the PDF.js modal reader.
- `Viewer.setLimit(n)` / `Viewer.unlock()` / `Viewer.limited()` — Lock/unlock pages during Timed Exam mode.

### `window.ICSE_COUNTER` (`assets/js/counter.js`)
- `ICSE_COUNTER.fetchAll()` — Fetches download counts from `stats/downloads`.
- `ICSE_COUNTER.open(id)` / `ICSE_COUNTER.exam(id)` — Records paper opens (once per tab session) and timed exam starts.

### `window.GH` (`assets/js/admin-gh.js`)
- `GH.verify()`, `GH.readJson()`, `GH.commit()`, `GH.history()`, `GH.undoLast()` — GitHub REST API wrapper used exclusively by `/admin/`.

## 4. CLI & Build Scripts

```bash
# Inject FIREBASE_* environment variables into assets/js/firebase-config.js
node scripts/write-firebase-config.js

# Generate sitemap.xml, JSON-LD, and static subject/paper SEO pages (run in CI or a copy)
SITE_URL="https://icse.shekharjha.tech" node scripts/build-seo.js

# Validate all resource PDF paths and check for duplicate IDs in data/resources.json
node scripts/check-links.js

# Rebuild vendored Firebase bundle after upgrading the firebase npm package
npm i firebase esbuild
npx esbuild scripts/firebase-entry.js --bundle --minify --format=iife --target=es2019 --outfile=assets/vendor/firebase-lite.js
```

---

# Development & Contributing

## Validation, Linting & Checks

`[TODO: Add details if an automated test runner or ESLint/Prettier config is introduced in the future.]` Currently, the repository has no `package.json` test suite; run the following checks locally before opening a pull request:

```bash
# 1. Syntax-check every JavaScript file
for f in assets/js/*.js; do node --check "$f" || exit 1; done

# 2. Verify all PDF references and IDs in data/resources.json
node scripts/check-links.js

# 3. Audit HTML files for inline event handlers blocked by _headers CSP
grep -rnE '\bon[a-z]+\s*=' --include="*.html" .
```

> **CSP Note:** `_headers` enforces `script-src 'self'` without `'unsafe-inline'`. Never add inline `<script>` blocks or `on*=` HTML attributes (such as `onclick` or `onload`). Attach all listeners via `addEventListener` in external `.js` files, and escape hyphens in HTML `<input pattern>` character classes (e.g., `pattern="[A-Za-z0-9_\-]{3,20}"`) for RegExp `/v` mode compatibility.

## Branching Strategy & Pull Requests

- **Production Branch**: `website` (configured in both Cloudflare Pages and `assets/js/admin-config.js`). Every push to `website` triggers an automatic Cloudflare Pages deployment.
- **Admin Commits**: Commits generated by `/admin/` are prefixed with `[admin]` (used by the Admin CMS **Undo** feature). Avoid prefixing manual developer commits with `[admin]`.
- **Pull Request Guidelines**:
  1. Branch off `website` for feature work or fixes.
  2. Keep changes compatible with the **Firebase Spark free tier** (avoid per-item collection queries; prefer single-document maps, client caching, and signed-in-only gates).
  3. Do not commit generated SEO folders (`<subject>/...`) or `sitemap.xml`—those are built dynamically by Cloudflare Pages.
  4. Do not commit production Firebase secrets if using Cloudflare Pages environment variables.

## Common Troubleshooting

| Issue | Cause & Fix |
| :--- | :--- |
| **PDF.js fails to load locally** | Opened via `file://`. Run `python3 -m http.server 8000` (or `npx wrangler pages dev .`) and open `http://localhost:8000`. |
| **CSP inline event handler error in console** | `_headers` disallows inline JS. Replace `onload="this.media='all'"` on Google Fonts `<link>` tags with a standard `<link rel="stylesheet">` and move any `onclick` handlers into `assets/js/`. |
| **`Invalid regular expression: ... /v` on `<input pattern>`** | Modern browsers compile HTML `pattern` attributes with the `/v` flag. Escape literal hyphens inside character classes (`[A-Za-z0-9_\-]{3,20}`). |
| **Changes not visible after deploy** | `_headers` caches `/assets/js/*` and `/assets/css/*` for 1 hour (`max-age=3600`) and `/data/*` for 5 minutes (`max-age=300`). Perform a hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`). |
| **Firestore `403 Forbidden` on counters, sync, or Arena** | Published `firestore.rules` in Firebase Console is out of date, or the user's email is unverified (`verifiedUser()` requires email verification for Email/Password accounts). |
| **Google Sign-In fails with unauthorized domain** | Add your domain (or `localhost`) under **Firebase Console → Authentication → Settings → Authorized domains**. |
| **Admin commits go to `main` instead of `website`** | Verify `branch: "website"` in `assets/js/admin-config.js`. |
| **Direct `/pdfs/*` URL redirects to homepage** | Expected behavior from `functions/pdfs/[[path]].js`. PDFs must be opened through the UI (`/?file=<id>`) which sends `X-Requested-By: icse-ui`. |
