# Nibras (نبراس)

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PixiJS](https://img.shields.io/badge/PixiJS-8-E72264?logo=pixijs&logoColor=white)](https://pixijs.com)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**An interactive Islamic history educational platform with a cinematic battle replay engine.**


---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Battle Engine](#battle-engine)
- [Available Battles](#available-battles)
- [Configuration](#configuration)
- [Verify](#verify)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

Nibras (نِبْرَاس — "lamp" or "light" in Arabic) is an interactive web application that illuminates Islamic history through dynamic timeline visualization, geographical mapping, and cinematic battle replays. It covers 571–661 CE — the Meccan period, the Medinan period, and the four Rashidun caliphates (Abu Bakr, Umar, Uthman, Ali) up to `عام الجماعة` in 41 هـ.

131 chapter-events are laid out on an interactive Leaflet map with time-varying territorial polygons, linked Quranic and hadith references, ~150 companion biographies at classical-source depth, and Arabic TTS narration on every title and description. Twelve decisive battles are rendered as full cinematic replays through a custom PixiJS engine.

---

## Features

- **Interactive Timeline** — 131 chronological events spanning the Prophetic era (571 CE) and all four Rashidun caliphates (632–661 CE). Filter by era (the Prophet's or the Rashidun caliphs') and by type (battles or other events). Events with a playable cinematic battle are marked with a gold ▷ badge on the timeline diamond, the search list, and the map pin so watchable moments are recognizable at a glance.
- **Battle Videos** — a narrated video per battle is replacing the replays, one battle at a time (Badr, Uhud, Khandaq and the conquest of Mecca so far). It plays from YouTube with Nibras's own Arabic controls and the reviewed Arabic captions (on by default, Qur'an recitations in Quran.com text); battles without a video yet open their replay. Adding one: `docs/CONTENT_GUIDE.md`, "Adding a battle video".
- **Cinematic Battle Replay Engine** — 12 fully scripted battles rendered with PixiJS WebGL at 60fps. Each unit is a stylized soldier silhouette per troop type (infantry, cavalry, archers, elephant, camel rider, …). Includes:
  - **Autonomous combat resolution** — units close to melee range, exchange damage, take visible casualties (fallen-soldier silhouettes appear in formation as numbers drop)
  - **Cinematic auto-camera** — pans + zooms onto engagements, snaps to dying units, yields to authored keyframes. Every scenario opens at the "fit the whole battlefield" zoom, which is also the widest view the camera can reach — the reset-view button snaps back to it, and no cinematic keyframe can pan wider. Mobile viewports reserve space for the top header + narration + controls so no unit ends up behind the chrome.
  - **Day/night + weather** — sandstorm, storm, dust haze, plus dayPhase tinting (e.g. Khandaq night)
  - **Time compression UI** — day counter for siege-length engagements (Khandaq 27d, Khaybar 20d, Tabuk 30d)
  - **End-of-battle summary** — Arabic verdict badge (نصر / انسحاب تكتيكي / غزوة بدون قتال) + casualty grid + historical significance
- **Arabic-only UI** — Full RTL support with Arabic calligraphy intro (Amiri / Tajawal; first visit only, a tap or any key skips it). All user-facing strings, narration, and aria-labels are Arabic; numerals use Arabic-Eastern digits in summary panels.
- **Map Visualization** — Leaflet-based interactive map with event markers, route polylines, a territory map built from a sourced ledger of who held what (precomputed with Turf.js, on self-hosted Natural Earth relief tiles), and marker clustering via Supercluster
- **Companion Profiles** — ~150 Sahaba biographies at Ibn Hajar / Ibn al-Athir / Ibn Sa'd source depth, indexed by name and alias for cross-event lookup
- **Quran & Hadith References** — Events linked to relevant Quranic verses and canonical hadith (Bukhari, Muslim, Ahmad, Tirmidhi) with modal display
- **Text-to-Speech Narration** — 262 recordings in the Charon voice (Gemini TTS, 2026; AAC 48 kbps) covering every event's title and full description, found by event id in `public/audio/manifest.json` and served as static files
- **Synthesized Battle Audio** — Web Audio API generates clash, charge, defeat, takbir, and horn SFX for the battlefield engine — no asset files needed
- **Diacritic-tolerant Arabic search** — Type `معركه بدر` or `بدر الكبرى` and match the vocalized title `مَعْرَكَةُ بَدْرٍ الْكُبْرَى`. Normalizes tashkeel, alef/yeh/teh-marbuta variants, and matches whitespace-separated tokens (all-of), against title, summary, full description, location, and year.
- **Narrated tours** — Nibras and «تحدي اليوم» each have a short tour of illustrated cards (a small moving drawing, a title and one line read in the Charon voice). A first visit's first card asks; the compass button (Nibras) and «إزاي ألعب؟» (the game) replay it; «وريني فين» lights the real part of the page. Text in `content/tours/`, recordings in the narration manifest
- **Keyboard Shortcuts** — Full keyboard navigation; gated when modals are open
- **Dark/Light Mode** — Follows the system until the visitor chooses; the choice is remembered. WCAG AA contrast verified in both modes
- **Autoplay Mode** — Sequential event playback with narration

---

## Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | React 19, TypeScript 5.8 |
| Build | Vite 6 |
| Battle Renderer | PixiJS 8 (WebGL) |
| State Management | Zustand 5, XState 5 |
| Animation | Framer Motion 12, GSAP 3 |
| Styling | Tailwind CSS 4 |
| Maps | Leaflet, React-Leaflet, Supercluster |
| AI/TTS | Google Generative AI (Gemini) |
| Geo Utilities | Turf.js |
| Testing | Playwright |

---

## Getting Started

### Prerequisites

- Node.js >= 18
- npm >= 9

### Installation

```bash
git clone https://github.com/mdSHash/Nibras.git
cd Nibras
npm install
cd server && npm install && cd ..
```

### Environment Variables

Runtime doesn't require any secrets — the 262 narration recordings (AAC `.m4a`) are committed under `public/audio/` and served with the site. Recording new narration reads its settings from `.env.local`:

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key: `npm run narration -- generate` records with Gemini TTS, voice Charon (spends free-tier quota; ask first), and the chat embeddings use it. Get one at https://aistudio.google.com/apikey. |
| `VITE_CHALLENGE_API_URL` (+ `VITE_SUPABASE_*`) | «تحدي اليوم» accounts; deploy build only. The function's own `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` live in Vercel (`.env.example`). |
| `VOICESTUDIO_PROFILE` | Only for `--engine voicestudio` (local fallback). Optional: `VOICESTUDIO_URL`, `VOICESTUDIO_ENGINE`, `VOICESTUDIO_LANGUAGE`, `VOICESTUDIO_SEED`. |

### Running Locally

```bash
# Frontend dev server (port 3000)
npm run dev
```

The app will be available at `http://localhost:3000`.

---

## Usage

1. **Timeline Navigation** — Use the vertical timeline on the right to browse events chronologically. Filter by era (Meccan, Medinan, Rashidun) or event type.
2. **Map Exploration** — Click markers on the map to view event details. Territorial polygons update as you move through time.
3. **Event Details** — Select any event to open the detail panel with full description, companion roles, Quran references, and TTS narration.
4. **Battle Video or Replay** — Battles show «مشاهدة المعركة» under the summary. It opens the battle's narrated video with Arabic captions where one exists (keyboard: Space/K play, ←/→ seek, M mute, C captions, F full screen, Esc close), else the full-screen cinematic replay.
5. **Search** — Open the search drawer (Ctrl+K on desktop, magnifier icon on mobile) to filter events by keyword, era, or type. Search is diacritic-tolerant Arabic: `معركه` matches `معركة`, `بدر الكبرى` matches `غزوة بدر الكبرى`, and tokens can appear in any order across title, summary, description, location, or year.
6. **Autoplay** — Enable player mode to auto-advance through events with narration.

---

## Project Structure

```
nibras/
├── content/                   # All content as JSON files: events, people, cities, eras, categories,
│                              #   Qur'an passages, territories (see docs/CONTENT_GUIDE.md)
├── shared/                    # Code shared by the app, the chat API and scripts (content schemas, Arabic text)
├── public/                    # Static assets — includes public/audio/ (262 narration .m4a files and manifest.json)
├── scripts/                   # Content build, chat KB, narration, baseline and verify scripts (retired ones in scripts/archive/)
├── src/
│   ├── App.tsx                # Root application component
│   ├── data.ts                # Loads the generated content (src/generated/, built from content/)
│   ├── types.ts               # Shared TypeScript types
│   ├── battlefield/           # Battle replay engine (see below)
│   │   ├── README.md          # Engine architecture + scenario authoring guide
│   │   ├── audio/             # BattleAudio — Web Audio synthesized SFX
│   │   ├── camera/            # CameraController (GSAP) + CameraDirector (cinematic)
│   │   ├── core/              # Engine, Clock, EventBus
│   │   ├── entities/          # Entity manager (ECS)
│   │   ├── formations/        # Unit formation calculators
│   │   ├── machines/          # XState machine (defined, currently unused)
│   │   ├── react/             # BattlePlayer + AtmosphereOverlay
│   │   ├── renderer/          # PixiJS WebGL renderer + 5-layer scene graph
│   │   ├── scenarios/         # 13 battle scenario data files + registry
│   │   ├── scripting/         # ScriptInterpreter for scenario phase actions
│   │   ├── state/             # Zustand stores (playback, camera, simulation, UI)
│   │   ├── systems/           # ECS systems (Movement, Combat, Render, Terrain)
│   │   ├── timeline/          # Playback timeline controller
│   │   └── types/             # Engine type definitions
│   ├── components/            # UI components
│   │   ├── AppTour.tsx        # Opens the tour (src/tour/) on demand
│   │   ├── EventPanel.tsx     # Event detail panel with TTS
│   │   ├── IntroScreen.tsx    # Arabic calligraphy intro animation (first visit; skippable)
│   │   ├── Map.tsx            # Leaflet map with territories
│   │   ├── Timeline.tsx       # Vertical timeline with autoplay
│   │   ├── CompanionModal.tsx # Sahaba biography modal
│   │   ├── QuranModal.tsx     # Quran reference modal
│   │   ├── SearchMenu.tsx     # Event search + filter drawer
│   │   └── timeline/          # Timeline subcomponents (Rail, DesktopDock, MobileDock, Diamond, EraPill)
│   ├── contexts/              # React contexts (Tour)
│   ├── tour/                  # The narrated tour cards, their drawings and styles (shared with the game)
│   ├── hooks/                 # Custom hooks (gestures, keyboard, focus trap)
│   ├── services/              # TTS service layer (Gemini)
│   ├── constants/             # App-wide constants (z-index, etc.)
│   ├── utils/                 # Utilities (animations, formatting, era colors, people lookup)
│   ├── index.css              # Tailwind, the theme's color tokens (light and dark) and global styles
│   └── themeColors.ts         # The few theme colors JS must interpolate (framer-motion, Leaflet)
├── .env.example               # Environment variable template
├── package.json               # Dependencies and scripts
├── docs/                      # PRD, content guide, refactor plan and log, owner dashboard
└── index.html                 # Entry HTML
```

---

## Battle Engine

A 2D PixiJS replay engine for Islamic historical battles. Each scenario is a TypeScript data file describing forces, scripted phases, narration, and camera choreography; the engine plays them back as a 50-60-second cinematic with autonomous combat and an auto-cinematic camera.

This is **not a game** — outcomes are predetermined by the scenario; the simulation animates the path between deployment and the historical result.

### Architecture

- **ECS (Entity-Component-System)** — Units are entities with transform, movement, combat, formation, visual, and unit components. Systems process them each frame.
- **Fixed-timestep simulation** — Movement → Combat → Timeline (scripted actions) → CameraDirector → Render, in that order, at 60 fps.
- **PixiJS v8 WebGL rendering** — 5-layer scene graph (background terrain → tactical → entity → effects → UI). Each soldier is a stylized silhouette per troop type with faction-tinted palette.
- **Autonomous CombatSystem** — Detects unit-vs-unit engagement at melee range, exchanges damage as a fraction of `maxSoldiers/sec`, scaled by attack/defense ratio + troop-type matchup multipliers. Casualties become visible as fallen-soldier figures in formation.
- **CameraDirector** — Listens to combat events (engagement_started, unit_destroyed, unit_routed) and cinematically pans/zooms onto the action, yielding to authored `cameraScript` keyframes when they're active.
- **GSAP CameraController** — Smooth pan / zoom / focus tweens with keyframe support, driven by both the scenario's `cameraScript` and the autonomous director.
- **BattleAudio** — Web Audio API synthesized clash / charge / defeat / takbir / horn SFX. Listens to the EventBus, no asset files required.
- **Zustand Bridge** — Engine writes to four Zustand stores (`playback`, `camera`, `ui`, `simulation`) at ~10 fps. React UI subscribes without coupling to the render loop.
- **AtmosphereOverlay** — CSS-based dayPhase tinting + weather effects (sandstorm, storm, rain, dust) above the Pixi canvas.

### Data Flow

```
Scenario (.ts) → Engine.loadScenario() → ECS entities + Pixi sprites
                       ↓
               rAF loop @ 60fps
                       ↓
        Movement → Combat → Timeline → CameraDirector → Render
                       ↓
        syncToStores @ 10fps  (muslim/enemy strength, morale)
                       ↓
               React UI (header counters, narration, summary)
```

For the full engine architecture, scenario format, and authoring guide see [`src/battlefield/README.md`](src/battlefield/README.md).

---

## Available Battles

| # | Battle | Date | Location | Scenario ID |
|---|--------|------|----------|-------------|
| 1 | غزوة بدر الكبرى | 17 Ramadan 2 AH (624 CE) | Wells of Badr, Hejaz | `battle-of-badr` |
| 2 | غزوة أُحُد | 7 Shawwal 3 AH (625 CE) | Mount Uhud, near Medina | `battle-of-uhud` |
| 3 | غزوة الخندق (الأحزاب) | Shawwal 5 AH (627 CE) | Northern Medina | `battle-of-khandaq` |
| 4 | غزوة خيبر | Muharram 7 AH (628 CE) | Khaybar fortress complex | `battle-of-khaybar` |
| 5 | معركة مؤتة | Jumada al-Ula 8 AH (629 CE) | Mu'tah, Jordan | `battle-of-mutah` |
| 6 | فتح مكة المكرمة | 20 Ramadan 8 AH (630 CE) | Mecca | `conquest-of-mecca` |
| 7 | غزوة حُنين | 10 Shawwal 8 AH (630 CE) | Valley of Hunayn | `battle-of-hunayn` |
| 8 | غزوة تبوك | Rajab 9 AH (630 CE) | Tabuk, northern Arabia | `battle-of-tabuk` |
| 9 | معركة اليمامة (حديقة الموت) | 12 AH (633 CE) | Aqraba plain, al-Yamamah | `battle-of-yamama` |
| 10 | معركة اليرموك | 15-20 Rajab 15 AH (636 CE) | Yarmouk River, Syria | `battle-of-yarmouk` |
| 11 | معركة القادسية | 16-19 Sha'ban 15 AH (636 CE) | Al-Qadisiyyah, Iraq | `battle-of-qadisiyyah` |
| 12 | معركة نهاوند (فتح الفتوح) | 21 AH (642 CE) | Nahavand, northern Zagros | `battle-of-nahavand` |
---

## Configuration

### Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite dev server (port 3000) |
| `npm run build` | Production build, then the pre-rendered pages, `sitemap.xml`, `robots.txt` and `404.html` (`scripts/prerender.ts`) |
| `npm run preview` | Preview production build |
| `npm run lint` | TypeScript type checking (`tsc --noEmit`) |
| `npm run lint:eslint` | ESLint (TypeScript + React hooks rules) |
| `npm run validate:content` | Check everything in `content/` against the Zod schemas (`shared/contentSchema.ts`) and every link between records |
| `npm run fetch:quran` | Fetch the verse text of every passage in `content/quran/passages.json` from Quran.com |
| `npm run docs:content` | Rewrite the field reference in `docs/CONTENT_GUIDE.md` from the schemas |
| `npm run format -- <files>` | Prettier, on demand for the files you name (the repo is not bulk-formatted) |
| `npm run verify` | Full check against the refactor baseline — see [Verify](#verify) |
| `npm run narration -- check` | List events whose narration is stale (text edited) or missing; fails only on a broken `public/audio/manifest.json` |
| `npm run narration -- generate` | Record the stale or missing narration (dry run unless `--yes`; see `scripts/README.md`) |

### Narration

Every event's title and full description has a recording in `public/audio/` (AAC, 48 kbps mono), listed by event id in `public/audio/manifest.json` with the hash of the text it says. The app looks the recording up by event id and plays it as a static file; when the text changes, the recording is no longer played until it is recorded again. The tour cards (`content/tours/`) are recorded the same way, under `tours` in the manifest (`tour-<tour>-<step>.<hash>.m4a`); a card without a fresh recording shows its text only.

```bash
npm run narration -- check              # what is stale or missing
npm run narration -- generate           # dry run: what it would record
npm run narration -- generate --yes     # record it with Gemini TTS, voice Charon (spends quota: ask first)
```

Details, engines and settings: `scripts/README.md`. The 2026 Gemini WAV originals are in the GitHub Release `narration-archive-2026-10`.

---

## Verify

`npm run verify` is the one command that proves a change kept the site working. It runs, in order, and stops at the first failure:

1. type check (`tsc --noEmit`)
2. ESLint
3. unit tests (Vitest)
4. content validation with Zod (`scripts/build-content.ts`)
5. content snapshot — every event, person, city, Quran passage, battle and territory year, compared with `tests/baseline/content.json`
6. behavior map — timeline order, all filter combinations, era-pill anchors and fixed search queries, compared with `tests/baseline/behavior.json`
7. production build (with the chat API pointed at a mocked host)
8. bundle budget — per-chunk and total sizes against `tests/baseline/numbers.json`
9. Playwright feature tests (`tests/e2e/`) on desktop 1440×900 and phone 375×812 (Chromium)
10. the `@phone` smoke tests in WebKit (iPhone 13) and Firefox, functional only
11. Playwright visual snapshots (`tests/baseline/visual/`, per platform; on a platform with no committed set yet — Linux in CI until it is reviewed — the images are written instead of compared)
12. Lighthouse budget — phone home, phone Badr and desktop home against `tests/baseline/lighthouse-<platform>.json` (real throttling, map tiles blocked so the numbers do not depend on the view; on a platform with no numbers yet it only reports)

Before the first run: `npm ci` and `npx playwright install chromium webkit firefox`. The Playwright tests run offline against `vite preview`: map tiles, the chat API and narration audio are all stubbed (the fonts are served with the site, `src/fonts.ts`).

**Known failures.** Bugs that exist today are recorded as tests that expect the *correct* behavior and are marked as expected failures (`knownFailure(...)` in `tests/e2e/`). When a fix lands, that test reports "expected to fail, but passed" and must be updated as an approved change. `SHOW_KNOWN_FAILURES=1 npx playwright test` shows each one's actual error. Since Phase 3A none are left.

**Updating the baseline.** Only after the owner approves the list of differences (recorded in `docs/REFACTOR_PROGRESS.md`) — never to make a failing check pass:

```bash
npm run baseline:content -- --update
npm run baseline:behavior -- --update
npm run baseline:bundle -- --update                 # after a production build
npm run baseline:lighthouse -- --update             # after a production build, on an otherwise idle machine
UPDATE_BASELINE=1 npx playwright test -g "first load" --workers=1
npx playwright test --grep @visual --update-snapshots
```

See `docs/REFACTOR_PLAN.md` and `docs/REFACTOR_PROGRESS.md` for the refactor plan and its log.

### Styling

Colors go through the theme tokens in `src/index.css` (`--sys-*`, used as Tailwind colors such as `bg-chrome/55`, `text-paper-ink`, or in CSS and inline styles as `rgb(var(--sys-gold-rgb) / 0.3)`); light values sit in `:root`, dark ones in `.dark`, and Tailwind's `dark:` follows the app's dark-mode button. Framer-motion keyframes and Leaflet options take theirs from `src/themeColors.ts`. Neutral black and white (shadows, scrims) and the data colors (eras in `src/utils/eraColors.ts`, categories and territories in `content/`) are the only literals; `tests/themeColors.test.ts` fails on any other color written in `src/`.

A change that must not alter the look can be proven with the style snapshots (not part of `verify`; ~12 min): build as for verify, then

```bash
npx playwright test -c playwright.style.config.ts --update-snapshots   # on the code before the change
npx playwright test -c playwright.style.config.ts                      # after it: every state must match
```

They record every element's computed styles (colors compared as painted) and a screenshot, in light and dark × the system's light and dark, on desktop, phone, phone sideways and tablet (`tmp/style-snapshots/`, ignored by git).

---

## Deployment

Production is hosted at **https://mdshash.github.io/Nibras/** on GitHub Pages. `.github/workflows/deploy.yml` runs a `check` job (the full `npm run verify`, on Ubuntu) on every pull request and every push to `main`; only when it passes on `main` does it build with Vite (`base: '/Nibras/'`), pre-render one page per event, person, replay and Qur'an passage, and publish `dist/` via `actions/deploy-pages@v4`. The deploy build carries the Sentry settings (crash reports, source maps); see `docs/OWNER_DASHBOARD.md` for Sentry, the uptime checks and the weekly owner routine. The chat API also has `GET /api/health`.

«تحدي اليوم» (Phase 5), the daily game, is a second Vite build (`vite.challenge.config.ts`, `npm run dev:challenge`) published with the site at **https://mdshash.github.io/Nibras/challenge/** as an installable PWA; the Nibras header's trophy button opens it (on phones too). Optional sign-in (Google, or email and password; Phase 6) saves a player's streaks and puts them on per-level leaderboards; signed-in rounds are re-checked against the day's puzzle by `api/challenge.ts` (setup and variables: `docs/OWNER_DASHBOARD.md`, «Game accounts»). Its answer totals come from Supabase and its Umami events (`src/challenge/analytics.ts`, deploy build only) are listed in `docs/OWNER_DASHBOARD.md`.

Because all narration ships as static `.m4a` files in `dist/audio/`, no separate backend is required at runtime.

To publish new content:

```bash
# 1. Add or edit files in content/ (see docs/CONTENT_GUIDE.md), record narration locally
# 2. Check the content, the chat KB and the narration
npm run validate:content
npm run build:chat-kb
npm run narration -- check

# 3. Commit on a branch and open a pull request; merging to main deploys
git add content/ api/_data/chat-kb.json public/audio/
git commit -m "…"
```

After pushing, run GitHub → Actions → **Chat index** → Run workflow on that branch so the chat's
embedding index covers the new text (CI fails until it does; it spends one Gemini free-tier text per
changed unit). The chat assistant itself (`api/`, its KB and index in `api/_data/`, the per-IP rate
limit) is a separate Vercel project: `docs/OWNER_DASHBOARD.md`, "Chat".

### How the chat answers, and how to check it

Every answer is stored text: an overview of one record («إيه هو صلح الحديبية؟») is composed from the
record in order without a model call (`api/_lib/shapes.ts`); other questions go to the model, which
only picks passages and a shape (paragraph, numbered steps, fact rows, list), and the server shows
each passage whole. Headings come from a fixed list in code.

- `npm run eval:chat -- --visitors --offline` runs the visitor set (`tests/fixtures/chat-visitors.json`:
  questions and multi-turn flows, mostly Egyptian Arabic) through the real pipeline with a stand-in
  model and stored query vectors, and writes one trace per question (intent, entities, context,
  keyword and semantic hits, evidence kept and cut, shape) to `test-results/chat-visitors-*.md`. No
  quota. `--keyword-only` runs it as if the Gemini call failed. `tests/chatVisitors.test.ts` runs the
  same set in `npm test`.
- Without `--offline` it calls the real models (Groq quota: ask first; `--sample` runs the 41-turn
  sample, `--gap 40000` spaces the calls for the free tier's per-minute tokens).
- `CHAT_TRACE=1 npm run dev:chat-api` prints the same trace for each question asked in the dev app.
- A new visitor question goes into the fixture with the records and units it must find; one that
  fails today gets a `knownGap` with its cause (`npx tsx scripts/chat-eval/set-gap.ts`), and its
  query vector is added with `npx tsx scripts/chat-eval/embed-visitors.ts --yes` (one Gemini text per
  question; ask first).

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

For adding new battle scenarios, see [`src/battlefield/README.md`](src/battlefield/README.md) for the complete authoring guide.

---

## License

MIT

---

## Author

Nibras Team
