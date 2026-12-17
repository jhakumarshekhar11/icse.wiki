# Home

&lt;div align=&quot;center&quot;&gt;

# 📚 ICSE Class X Resources — Developer Wiki

**A zero-build-runtime static library, PDF reader, timed exam simulator, and Student Arena built for ICSE Class 10.**

[Live Site](https://www.google.com/search?q=https%3A%2F%2Ficse.shekharjha.tech)
[Hosting](https://www.google.com/search?q=https%3A%2F%2Fpages.cloudflare.com)
[Backend](https://www.google.com/search?q=https%3A%2F%2Ffirebase.google.com)
[Catalog](https://www.google.com/search?q=https%3A%2F%2Ficse.shekharjha.tech)
[Branch](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fjhakumarshekhar11%2Ficse%2Ftree%2Fwebsite)

[📖 Getting Started](https://www.google.com/search?q=Getting-Started) · [🏗️ Architecture](https://www.google.com/search?q=Architecture-%26-Directory-Structure) · [⚡ API \& Reference](https://www.google.com/search?q=Usage-%26-API-Reference) · [🛠️ Contributing](https://www.google.com/search?q=Development-%26-Contributing)

&lt;/div&gt;

> [!NOTE]
> **Cost & Scale Philosophy:** Every feature—from PDF delivery and cross-device exam sync to global leaderboards and stranger duels—is engineered to stay within **Cloudflare Pages** and **Firebase Spark free-tier** limits with zero custom backend servers.

## ✨ Key Features

| Module | What It Delivers |
| :--- | :--- |
| 🔍 **Resource Library** | 220+ curated ICSE PDFs across 14 subjects with smart query parsing (subject aliases, years, paper types), bookmarks, and live open/download counters. |
| 📄 **PDF.js Reader & Compare** | In-browser reader with zoom, fit-width, fullscreen, keyboard/touch gestures, reading progress persistence, and split-screen paper comparison. |
| ⏱️ **Timed Exam Mode** | Real ICSE reading + writing timers with audio alerts (`assets/beep.mp3`), automatic marking-scheme page locking (`msFrom`) until submission, and cloud Exam History. |
| 🏆 **Student Hub / Arena (`/acc/`)** | Verified signed-in-only hub featuring **Daily / Weekly / Monthly / All-Time** single-doc leaderboards, public study nicknames (`3–20` chars), and **Async Paper Duels** with a 4-hour **Claim-Lock Stranger Lobby**. |
| 🛡️ **GitHub-Backed Admin CMS (`/admin/`)** | Browser-based CMS authenticated via GitHub PAT to upload PDFs, edit `data/resources.json`, inspect GA4 analytics, and moderate the Arena. |
| 🚀 **Edge-Gated PDFs & Build SEO** | Cloudflare Pages Function (`functions/pdfs/[[path]].js`) blocks direct PDF hotlinking; `scripts/build-seo.js` builds `sitemap.xml`, JSON-LD, and static landing pages on deploy. |

## 🧱 Tech Stack at a Glance

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3 (glassmorphic dark/light themes), ES2020+ JavaScript (no framework runtime) |
| **PDF & QR Engine** | Vendored PDF.js (`assets/vendor/pdf.min.js`, `pdf.worker.min.js`), `qrcode.min.js` |
| **Auth & Database** | Firebase Auth (Google + Email/Password) & Cloud Firestore via vendored `firebase-lite.js` and Firestore REST API |
| **Hosting & Edge** | Cloudflare Pages (`website` branch), `_headers` (strict CSP), `_redirects`, Pages Function (`functions/pdfs/[[path]].js`) |
| **CMS & Storage** | GitHub REST API (`assets/js/admin-gh.js`) committing directly to `data/resources.json` and `pdfs/` |
| **Build & Validation** | Node.js CLI scripts (`scripts/write-firebase-config.js`, `scripts/build-seo.js`, `scripts/check-links.js`) |

## 🗺️ Wiki Navigation

- [[Getting Started]] — Prerequisites, local server setup, environment variables, and Cloudflare Pages deployment.
- [[Architecture & Directory Structure]] — System diagram, annotated file tree, and core data lifecycles.
- [[Usage & API Reference]] — Edge function routes, Firestore schema, client-side JS APIs, and CLI build scripts.
- [[Development & Contributing]] — Validation checks, CSP rules, branching strategy, and troubleshooting.

---

# Getting Started

&lt;div align=&quot;center&quot;&gt;

**Spin up the ICSE Resources library locally in under 60 seconds — zero `npm install` required.**

&lt;/div&gt;

## 📋 Prerequisites

| Tool / Service | Requirement | Purpose |
| :--- | :--- | :--- |
| **Node.js** | `v18+` recommended | Build scripts, link verification (`check-links.js`), and JS syntax checks. |
| **Static HTTP Server** | `python3` or `npx wrangler` | PDF.js requires HTTP/HTTPS and will not execute over `file://`. |
| **Firebase Project** | Spark (Free) Tier | Optional for offline browsing; required for Auth, cloud sync, counters, and Arena. |
| **Cloudflare Pages** | Free Tier | Production hosting, `_headers`, `_redirects`, and edge PDF gating. |
| **GitHub PAT** | Fine-grained / Classic | Required only to publish catalog updates or PDFs from `/admin/`. |

## ⚡ Step-by-Step Installation

All third-party libraries are vendored inside `assets/vendor/`, so there is no runtime dependency installation step:

```bash
# 1. Clone the repository and switch to the production branch
git clone https://github.com/jhakumarshekhar11/icse.git
cd icse
git checkout website

# 2. Verify every PDF path in data/resources.json exists and has a unique ID
node scripts/check-links.js
```

## ⚙️ Configuration Guide

### Build-Time Environment Variables (Cloudflare Pages)

`scripts/write-firebase-config.js` runs before the SEO build and injects environment variables into `assets/js/firebase-config.js` at deploy time, keeping credentials out of Git. If none are set, the script exits cleanly and preserves the committed file.

| Environment Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `SITE_URL` | No | `https://icse.shekharjha.tech` | Canonical base URL used by `scripts/build-seo.js` for metadata and `sitemap.xml`. |
| `ROOT` | No | Repo root (`..` from `scripts/`) | Overrides the working directory scanned by `scripts/build-seo.js`. |
| `FIREBASE_API_KEY` | No* | `""` | Firebase Web API key. *When empty, Auth, Sync, and Arena stay disabled.* |
| `FIREBASE_AUTH_DOMAIN` | No* | `""` | Firebase Auth domain (e.g., `your-project.firebaseapp.com`). |
| `FIREBASE_PROJECT_ID` | No* | `""` | Firebase project ID for `firebase-lite.js` and Firestore REST endpoints. |
| `FIREBASE_APP_ID` | No* | `""` | Firebase Web App ID. |
| `GOOGLE_ONE_TAP_CLIENT_ID` | No | `""` | Optional Google OAuth Web Client ID to enable Google One Tap. |

### Static Configuration Files

| File | Key Settings |
| :--- | :--- |
| `assets/js/config.js` | `portfolioUrl`, `notice`, popularity tier thresholds, and Timed Exam defaults (`schemeWords`, `noSchemeTypes`). |
| `assets/js/firebase-config.js` | `window.ICSE_FIREBASE` keys and `window.ICSE_ACCOUNT` options (`google`, `email`, `minPassword: 8`, `maxProgress: 60`, `maxHistory: 200`, SHA-256 `adminEmailHashes`). |
| `assets/js/admin-config.js` | GitHub target (`owner`, `repo`, `branch: "website"`, `allowedUsers`, `maxPdfMB: 25`, `idleMinutes: 30`, `commitPrefix: "[admin]"`) and GA4 public IDs (`propertyId`, `clientId`). |
| `data/exams.json` | Board exam countdown schedule. `[TODO: Document extended schema if additional fields are added]` |

## 🖥️ Running Locally

### Option A — Quick Static Server (Library, Reader, Timed Exams)

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

### Option B — Full Cloudflare Pages Emulation (Includes `/pdfs/*` Edge Function & `_headers`)

```bash
npx wrangler pages dev .
```

### Production Build Command (Cloudflare Pages)

Configure Cloudflare Pages on branch `website` with build output directory `/` and:

```bash
node scripts/write-firebase-config.js && node scripts/build-seo.js
```

> [!WARNING]
> `scripts/build-seo.js` **rewrites `index.html` in place** and creates static `<subject>/...` folders plus `sitemap.xml`. Run it only in CI or on a temporary copy—never inside your primary working folder before committing.

---

# Architecture & Directory Structure

## 🏗️ System Architecture

The application follows a **thick-client static architecture** backed by three managed cloud services:

1. **Cloudflare Pages + Edge Function**: Serves static HTML/CSS/JS/JSON with strict CSP headers and gates `/pdfs/*` so raw PDFs are only served to same-origin UI fetches (`X-Requested-By: icse-ui`).
2. **Firebase Auth + Cloud Firestore**: Authenticates verified students and stores user state (`users/{uid}`), single-doc leaderboards (`leaderboards/{boardId}`), async duels (`duels/{code}`), the stranger lobby (`stats/duel-lobby`), and debounced counters (`stats/*`).
3. **GitHub REST API (Admin CMS)**: `/admin/` commits `data/resources.json` and `pdfs/*` directly to `website`, automatically triggering a Cloudflare Pages rebuild.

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
  Fn -->|"302 to /?file=id (direct nav)"| Browser
  Fn -->|"Stream PDF bytes"| CF
  Browser -->|"Sign in / ID Token"| FBAuth
  Browser -->|"Sync, Leaderboards, Duels, Counters"| FS
  Admin -->|"PAT Commits (resources.json, PDFs)"| GH
  GH -->|"Webhook Deploy (build-seo.js)"| CF
  Admin -->|"Arena Moderation (Bearer Token)"| FS
```

## 📁 Annotated Directory Structure

&lt;details open&gt;
&lt;summary&gt;&lt;strong&gt;Click to expand / collapse full repository tree&lt;/strong&gt;&lt;/summary&gt;

```text
icse-website/
├── index.html                      # Main library, smart search, PDF reader modal, and #hubBanner
├── _headers                        # Strict CSP (no unsafe-inline scripts), HSTS, and cache rules
├── _redirects                      # Legacy 301 redirects (/resource/* -> /*)
├── robots.txt                      # Crawler rules
├── favicon.svg                     # Site icon
├── README.md                       # Project overview and operations guide
├── about/index.html                # About page (also used as template shell by build-seo.js)
├── acc/index.html                  # Student Hub / Arena (Overview, Leaderboards, Paper Duels)
├── admin/index.html                # Admin CMS (Library, Taxonomy, Requests, Analytics, Arena)
├── auth/action/index.html          # Custom Firebase Auth email verification & password reset page
├── privpol/index.html              # Privacy Policy
├── tos/index.html                  # Terms of Service
├── data/
│   ├── resources.json              # Master catalog (14 subjects, 220 resources, examDefaults, tiers)
│   ├── exams.json                  # Board exam countdown dates
│   └── seo.json                    # Subject/type aliases and search phrases for build-seo.js
├── functions/
│   └── pdfs/[[path]].js            # Cloudflare Pages Function blocking direct PDF hotlinking
├── scripts/
│   ├── write-firebase-config.js    # Injects FIREBASE_* env vars into assets/js/firebase-config.js
│   ├── build-seo.js                # Generates sitemap.xml, JSON-LD, and static subject/paper pages
│   ├── check-links.js              # Verifies all resource PDF paths and checks for duplicate IDs
│   └── firebase-entry.js           # esbuild entry point for rebuilding assets/vendor/firebase-lite.js
└── assets/
    ├── beep.mp3                    # Timed exam audio alert
    ├── og.jpg                      # Open Graph preview image
    ├── css/
    │   ├── style.css               # Core library, reader, modal, and banner styles
    │   ├── acc.css                 # Student Hub / Arena desktop + mobile styles
    │   └── admin.css               # Admin CMS + Arena moderation tab styles
    ├── vendor/
    │   ├── firebase-lite.js        # Minified IIFE bundle of used Firebase Auth + Firestore SDK calls
    │   ├── pdf.min.js              # Vendored PDF.js runtime
    │   ├── pdf.worker.min.js       # Vendored PDF.js Web Worker
    │   └── qrcode.min.js           # Client-side QR generator for share dialogs
    └── js/
        ├── config.js               # Site config, tier thresholds, and lazy script loader
        ├── firebase-config.js      # Firebase project keys & account policy options
        ├── theme-boot.js / theme.js# Flicker-free theme initialization and toggle
        ├── nav.js / to-top.js      # Mobile nav drawer and back-to-top button
        ├── analytics.js            # Deferred GA4 loader and visitor statistics notice
        ├── counter.js              # Batched/debounced Firestore download, open, and exam counters
        ├── viewer.js               # PDF.js reader, lazy page rendering, and marking-scheme lock
        ├── compare.js              # Split-screen PDF comparison viewer
        ├── exam.js                 # Timed exam state machine, PDF metadata scanner, and history
        ├── app.js                  # Main library controller, smart search, nudges, and #hubBanner
        ├── account.js              # Firebase Auth, cloud sync, nickname API, leaderboard auto-sync
        ├── acc.js                  # Student Hub UI (streaks, 4-period leaderboards, Claim-Lock duels)
        ├── action.js               # Email verification & password reset handler for /auth/action/
        ├── paper-page.js           # Helper script for generated static paper landing pages
        ├── admin-config.js         # Admin GitHub repo and GA4 config
        ├── admin-gh.js             # GitHub REST API wrapper (read, commit, history, undo)
        ├── admin-keywords.js       # Client-side PDF keyword extraction for auto-tagging
        ├── admin-analytics.js      # GA4 Data API dashboard inside /admin/
        ├── admin-arena.js          # Admin Arena moderation module (listens to adm:tab)
        └── admin.js                # Core Admin CMS controller
```

&lt;/details&gt;

## 🔄 Core Data Lifecycles

### 1. Edge-Gated PDF Delivery
`viewer.js` and `app.js` fetch `/pdfs/<file>` with `X-Requested-By: icse-ui`. `functions/pdfs/[[path]].js` verifies `X-Requested-By`, `Sec-Fetch-Mode !== 'navigate'`, `Sec-Fetch-Dest !== 'document'`, and same-origin `Sec-Fetch-Site`. Any direct browser visit or external hotlink receives a `302` redirect to `/?file=<resourceId>`.

### 2. Timed Exam → Cloud Sync → Leaderboard Auto-Sync
1. Student finishes a timed paper in `exam.js` and logs a score → saved to `localStorage` and emits `exam:history`.
2. `account.js` merges `saved`, `history`, `progress`, `prefs.nick`, and `duels` into `users/{uid}` (protecting `status === 'done'` duels from being overwritten by older devices).
3. `syncLeaderboards()` computes period XP (`exams * 50 + duelWins * 30 + duelsPlayed * 15 + globalStreak * 10`), runs a **read-before-patch** `GET` on `leaderboards/{boardId}` so another device ahead is never clobbered, and `PATCH`es only the user's `uid` field under a 60s cooldown and anti-tamper step caps (`+150 XP`, `+3 exams`, `+2 wins`).

### 3. Async Paper Duel Claim-Lock Flow
1. **Create**: Creator picks a scored timed attempt (`#duelCreatorScore` is `readonly`), writes `duels/{code}` (`status: "open"`), and optionally lists a compact entry in `stats/duel-lobby`.
2. **Claim-Lock**: Opponent accepts the duel → sets `status: "claimed"`, `oUid`, `oName`, `claimedAt` (4-hour TTL = `14400s`), and removes the code from `stats/duel-lobby`.
3. **Complete / Recover**: Opponent must submit an attempt started *after* `claimedAt` (`status: "done"`). Releasing the lock or hitting the 4-hour expiry automatically restores open public duels to `stats/duel-lobby` via `restoreToLobby()` / `refreshMyDuels()`.

---

# Usage & API Reference

## 🌐 1. Cloudflare Pages Function Endpoint

### `GET /pdfs/:path*`
Implemented in `functions/pdfs/[[path]].js`.

| Request Type | Required Headers | HTTP Response |
| :--- | :--- | :--- |
| **Authorized UI Fetch** | `X-Requested-By: icse-ui`, `Sec-Fetch-Mode != navigate`, `Sec-Fetch-Dest != document`, `Sec-Fetch-Site: same-origin` (or absent) | `200 OK` streaming PDF bytes with `Cache-Control: private, no-cache` and `X-Robots-Tag: noindex, nofollow`. |
| **Direct Navigation / Hotlink** | Missing header or navigation request | `302 Found` → `Location: https://icse.shekharjha.tech/?file=<id>` (or `/` if unmapped), `Cache-Control: no-store`. |

## 🔥 2. Firestore REST Schema

All Arena and Student Hub calls hit the Firestore REST API (`https://firestore.googleapis.com/v1/projects/{projectId}/databases/(default)/documents/...`) with `Authorization: Bearer <firebaseIdToken>`.

| Document Path | Access Policy | Stored Fields |
| :--- | :--- | :--- |
| `users/{uid}` | Owner (`request.auth.uid == uid`) | `saved`, `history`, `progress`, `prefs` (`nick`, theme), `duels` |
| `leaderboards/{boardId}` | Verified signed-in users (`d-YYYY-MM-DD`, `w-YYYY-WNN`, `m-YYYY-MM`, `global`) | Single-doc map keyed by `{uid}`: `{ n, xp, ex, dw, st, at }` |
| `duels/{code}` | Verified signed-in users (6-char code) | `{ rid, mins, total, status, public, cUid, cName, cScore, cMs, oUid, oName, oScore, oMs, claimedAt, at }` |
| `stats/duel-lobby` | Verified signed-in users | Single-doc map keyed by `{code}`: `{ rid, sub, mins, total, cUid, cName, cScore, at }` |
| `stats/downloads` | Public read / restricted increment | Download counts keyed by resource `id` |
| `stats/activity` | Public read / restricted increment | Paper open and timed exam start counters |
| `stats/live` | Session heartbeat (`s_*`) | Active visitor sessions (prunable from `/admin/`) |

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Example Payload: Leaderboard Entry Patch (&lt;code&gt;PATCH /leaderboards/global?updateMask.fieldPaths={uid}&lt;/code&gt;)&lt;/strong&gt;&lt;/summary&gt;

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

&lt;/details&gt;

> [!IMPORTANT]
> `[TODO: Commit firestore.rules to the repository or link its canonical copy]` — `firestore.rules` is managed in Firebase Console and is not currently checked into the repo root.

## 🧩 3. Client-Side Global JavaScript APIs

| Global Object | Source File | Key Methods |
| :--- | :--- | :--- |
| **`window.Account`** | `assets/js/account.js` | `open()`, `openSettings()`, `logout()`, `signedIn()`, `uid()`, `user()`, `isAdmin()`, `nick()`, `setNick(str)`, `getToken()`, `syncLeaderboards(opts)` |
| **`window.Exam`** | `assets/js/exam.js` | `prompt(res)`, `active()`, `history()`, `editAttempt()`, `info(pdfDoc)`, `detect(pdfDoc, words)`, `beep()` |
| **`window.Viewer`** | `assets/js/viewer.js` | `open(res)`, `close()`, `goTo(page)`, `isOpen()`, `setLimit(n)`, `unlock()`, `limited()`, `flush()` |
| **`window.ICSE_COUNTER`** | `assets/js/counter.js` | `ready()`, `fetchAll()`, `open(id)`, `exam(id)` |
| **`window.GH`** | `assets/js/admin-gh.js` | `verify()`, `readJson()`, `fetchBlob()`, `commit()`, `history()`, `undoLast()` |

## 💻 4. CLI & Build Scripts

```bash
# Inject FIREBASE_* environment variables into assets/js/firebase-config.js
node scripts/write-firebase-config.js

# Build sitemap.xml, JSON-LD, and static subject/paper landing pages (CI or temp copy only)
SITE_URL="https://icse.shekharjha.tech" node scripts/build-seo.js

# Verify every PDF path exists and check for duplicate resource IDs
node scripts/check-links.js

# Rebuild vendored Firebase bundle after upgrading the firebase npm package
npm i firebase esbuild
npx esbuild scripts/firebase-entry.js --bundle --minify --format=iife --target=es2019 --outfile=assets/vendor/firebase-lite.js
```

---

# Development & Contributing

## 🧪 Validation & Pre-PR Checks

> [!NOTE]
> `[TODO: Add details if an automated test runner or ESLint/Prettier config is added later.]` There is currently no `package.json` test suite; run the three checks below before opening a PR.

```bash
# 1. Syntax-check every JavaScript file
for f in assets/js/*.js; do node --check "$f" || exit 1; done

# 2. Verify all PDF paths and IDs in data/resources.json
node scripts/check-links.js

# 3. Audit HTML files for inline event handlers blocked by _headers CSP
grep -rnE '\bon[a-z]+\s*=' --include="*.html" .
```

> [!CAUTION]
> **Strict CSP Policy (`_headers`):** `script-src 'self'` does **not** allow `'unsafe-inline'`.
> - Never add inline `<script>` blocks or `on*=` attributes (`onclick`, `onload`, etc.) in HTML.
> - Attach all listeners in external `.js` files using `addEventListener`.
> - Escape hyphens inside `<input pattern>` character classes (e.g., `pattern="[A-Za-z0-9_\-]{3,20}"`) for browser RegExp `/v` mode compatibility.

## 🌿 Branching Strategy & Pull Request Guidelines

- **Production Branch**: `website` — pushes deploy automatically to Cloudflare Pages.
- **Admin Commits**: `/admin/` prefixes commits with `[admin]` (used by Admin Undo). Do not use `[admin]` on manual developer commits.
- **PR Checklist**:
  - [ ] Branch off `website` and keep diffs scoped.
  - [ ] Stay **Firebase Spark free-tier safe** (use single-doc maps, client caching, and signed-in-only reads/writes—avoid unbounded collection queries).
  - [ ] Do not commit generated SEO folders (`<subject>/...`) or `sitemap.xml`.
  - [ ] Never commit private tokens or Firebase production keys if using Cloudflare Pages env vars.

## 🩺 Common Troubleshooting

| Symptom | Root Cause & Fix |
| :--- | :--- |
| **PDF.js fails to load locally** | Opened via `file://`. Run `python3 -m http.server 8000` (or `npx wrangler pages dev .`) and open `http://localhost:8000`. |
| **CSP inline event handler error** | `_headers` blocks inline JS. Replace `onload="this.media='all'"` on Google Fonts `<link>` tags with a standard `<link rel="stylesheet">` and move handlers into `assets/js/`. |
| **`Invalid regular expression: ... /v`** | HTML `pattern` attributes compile with the `/v` flag. Escape literal hyphens (`[A-Za-z0-9_\-]{3,20}`). |
| **Deploy changes not visible** | `_headers` caches `/assets/js/*` & `/assets/css/*` for 1 hour (`max-age=3600`) and `/data/*` for 5 minutes (`max-age=300`). Hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`). |
| **Firestore `403 Forbidden`** | Published `firestore.rules` in Firebase Console is out of date, or the user's email is unverified (`verifiedUser()` requires verification). |
| **Google Sign-In unauthorized domain** | Add your domain (or `localhost`) under **Firebase Console → Authentication → Settings → Authorized domains**. |
| **Admin commits go to `main`** | Ensure `branch: "website"` is set in `assets/js/admin-config.js`. |
| **Direct `/pdfs/*` redirects to `/`** | Expected behavior from `functions/pdfs/[[path]].js`. Open PDFs through the UI (`/?file=<id>`), which sends `X-Requested-By: icse-ui`. |
