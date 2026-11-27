<p align="center">
  <img src="assets/banners/likhoo-hero-1280x640.png" alt="Likhoo — Bilingual Local-First Creative Writing & Screenplay Engineering Case Study" width="100%" />
</p>

# Likhoo (লিখো) — Product, Customer & Engineering Case Study

**Live Interactive App:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)

> **A bilingual (`English` & `বাংলা`), local-first workspace built for distraction-free writing, acoustic typing focus, long-form document craft, and structured screenwriting — designed so anyone can write immediately with zero login barrier.**
>
> *Note on Repository Boundaries: Production source code and environment credentials remain in a separate private repository. This public showcase covers the full Product Design & Requirements (PDR) study, System Flow, ER Diagram, Data Flow, Upstash Redis & Security architecture, Product & Client Analytics, Brand Guidelines, Banner System, live screenshots, and verified test/benchmark evidence.*

---

## Quick Navigation

| Section | Focus | Deep Dive |
|---|---|---|
| **Live Product** | Open guest writing, Keyboard Lab, switch acoustics & UI live | [likhoo-five.vercel.app](https://likhoo-five.vercel.app/) |
| **Needs & Inspiration** | Why writers leave tools & product philosophy | [#1-the-need--idea-inspiration](#1-the-need--idea-inspiration) |
| **Product & Customer Eng** | 6 concrete customer pain points & engineered solutions | [#2-product--customer-engineering-what-we-solved](#2-product--customer-engineering-what-we-solved) |
| **Visual Tour & How to Use** | Real production screenshots across Light & Dark workflows | [#3-visual-product-tour--how-to-use](#3-visual-product-tour--how-to-use) |
| **System Architecture & Flows** | System Flow, Data Flow, ER Model, Upstash Redis & Security | [#4-system-flow-data-flow-er-redis--security-architecture](#4-system-flow-data-flow-er-redis--security-architecture) |
| **Engineering Benchmarks** | Measured Chrome DevTools latencies (20k words / 80 pages) | [#5-performance-engineering-measurements](#5-performance-engineering-measurements) |
| **Product & Client Analytics** | Built-in writer telemetry + privacy-first pilot KPIs | [#6-product-engineering--analytics-architecture](#6-product-engineering--analytics-architecture) |
| **Full PDR & Tech Spec** | Stakeholders, BR-01..BR-07, RPCs, full ER & Redis policy table | [docs/PDR_AND_ARCHITECTURE.md](docs/PDR_AND_ARCHITECTURE.md) |
| **Brand & Design System** | Warm Editorial & Charcoal tokens, typography & banner plates | [docs/BRAND_GUIDELINES.md](docs/BRAND_GUIDELINES.md) · [design-tokens.json](assets/brand/design-tokens.json) |

---

## 1. The Need & Idea Inspiration

### Why Writers & Screenwriters Struggle With Existing Tools
1. **Heavy Office Suites (`Google Docs`, `Microsoft Word`)**: Designed for corporate memos — bloated ribbons, forced logins, sluggish 40-page reflows, and zero tactile calm.
2. **Legacy Screenwriting Tools (`Final Draft`, `Movie Magic`, `Fade In`, `WriterDuet`, `Trelby`)**: Built around ASCII uppercase English (`INT.`, `CHARACTER`) with paywalls or fractured Bengali Unicode where conjuncts (*juktakkhor*) and vowel diacritics clip across page boundaries.
3. **Minimalist Note Apps**: Quiet to open, yet missing measured A4/Letter pagination, find/replace, scene navigators, crash recovery, or printable PDF isolation.

### Idea Inspiration & Design Principle
Likhoo synthesizes quiet distraction-free craft (`OmmWriter`, `iA Writer`), typing ergonomics (`Monkeytype`), and structured screenwriting (`WriterDuet`, `Fade In`, `Final Draft`, `Trelby`) into three core principles:
- **Zero-Barrier Guest Writing:** Open Write Space, Think Space, Type Space, Keyboard Lab, templates, typing sound packs, and local JSON/PNG/PDF exports immediately — no login required.
- **Discoverable Studio Depth:** Long-form A4/Letter books and bilingual screenplays stay one switch away behind calm, sticky dual-rail tools.
- **Native `English` + `বাংলা` Parity:** Self-hosted `Newsreader`, `Tiro Bangla`, `Hind Siliguri`, `Courier Prime`, and `Noto Serif Bengali`, `Intl.Segmenter` grapheme math, and IME composition protection.

---

## 2. Product & Customer Engineering (What We Solved)

| Customer Pain Point | Engineering Root Cause | Solution Built in Likhoo |
|---|---|---|
| **"Login walls stop me before I write a word."** | OAuth required up front before opening the editor. | Open Guest Access (`#write`, `#think`, `#type`, `#keys`, `#templates`) persisted locally in IndexedDB; studio routes (`#studio`, `#script`) render read-only previews + contextual sign-in without wiping guest drafts. |
| **"One accidental click deletes my tags or breaks my draft."** | Instant destructive chip removals & blind replace-all writes. | Reversible UI everywhere: **`Applied "..." -> Revert`** strip for SmartType insertions, two-step **`× -> Confirm / Cancel`** + **`Restore`** trays for Cast/Locations, `closeHistory` undo isolation on manual `PageBreak`, and atomic `Replace all`. |
| **"Writing 20,000 words or 80 screenplay pages feels laggy."** | Per-keystroke full React re-renders and interleaved DOM writes inside measurement loops. | `shouldRerenderOnTransaction: false` + shallow UI slices, `250ms` debounced snapshots, and batched spacer hiding during `rAF` measurement (`14.7×` faster p50 keystroke latency on 20k words). |
| **"Dark Mode prints black pages or slices Bengali vowels on PDF."** | Screen dark CSS leaks into print; grid ancestors break page fragmentation. | Dedicated `@media print` white-paper sheet override (`#ffffff` / `#000000`), hidden skip-links/toolbars, `display: block` wrapper reset, `break-inside: avoid` cues, and `5pt` diacritic clearance preventing Bengali `ি` bleed. |
| **"Bengali typing tests & shortcuts break my conjuncts."** | Naive `.length`/code-unit slicing & shortcuts firing during IME composition. | Unicode `NFC` + `Intl.Segmenter` grapheme segmentation across WPM scoring, Find/Replace & paragraph splits, plus strict `event.isComposing` audio/shortcut guards. |
| **"Tab conflicts or expired sessions risk losing my manuscript."** | Shared unscoped storage mixes accounts or drops unsaved buffers. | Strict `ownerId`-partitioned Dexie IndexedDB tables, pre-OAuth & logout flush hooks, revision compare-and-swap, and recoverable Conflict Project Copies. |

---

## 3. Visual Product Tour & How to Use

### Step 1 — Instant Drafting in `Write Space` (Guest-First, Zero Login)
Visit [likhoo-five.vercel.app](https://likhoo-five.vercel.app/) and start writing right away in English or বাংলা with Focus Mode, typography presets, Web Audio switch acoustics, and offline JSON/Quote PNG backups.

![Likhoo Write Space in Light Warm Editorial Theme](assets/screenshots/01-write-space-light.png)

### Step 2 — Structured Books in `Write Studio` (A4 / Letter Pagination & Ruler)
Write multi-page manuscripts with measured `A4` or `US Letter` paper geometry, inch Margin Ruler, `H1`–`H3` Document Outline, `Ctrl+F` Unicode Find & Replace, `Ctrl+Enter` manual Page Breaks, paper-only zoom (`50%..150%`), and browser-native `Read Aloud`.

![Likhoo Write Studio with A4 Measured Pagination and Margin Ruler](assets/screenshots/02-write-studio-a4-light.png)

### Step 3 — Bilingual Screenwriting in `Script Studio` (Charcoal Dark Mode)
Cycle screenplay elements effortlessly (`Tab` or `Ctrl+Alt+1..7`: Scene, Action, Character, Parenthetical, Dialogue, Transition, Shot), step scenes via **Prev / Next scene**, or open **Cast -> Tune** to edit any character's lines live inside the **Dialogue Tuner**.

![Likhoo Script Studio in Charcoal Dark Theme with Bilingual Script and Scene Rail](assets/screenshots/03-script-studio-dark.png)

### Step 4 — Search 297 Bilingual Keywords Offline (`SmartScript` Drawer)
Open the lazy-loaded **Keywords** rail tab to search `297` curated English & বাংলা filmmaking keywords across `15` categories, add owner-scoped custom terms, insert cleanly at the cursor, or hide suggestions with 1-click restore.

![Likhoo SmartScript 297-Keyword Offline Dictionary Drawer](assets/screenshots/04-smartscript-297-drawer.png)

### Step 5 — Hardware Diagnostics & Acoustic Typing (`Keyboard Lab` + `Type Space`)
Audition 7 synthesized keystroke profiles (`Velvet ASMR`, `Soft Wood`, `Creamy Jade`, `Marble Clack`, `Typewriter`) across interactive **100% Full-Size**, **80% TKL**, and **65% Compact** ANSI/ISO layouts.

![Likhoo Keyboard Lab with 100% Full-Size Hardware Layout and Velvet ASMR Sound Profile](assets/screenshots/05-keyboard-lab.png)

---

## 4. System Flow, Data Flow, ER, Redis & Security Architecture

### System Flow (Guest Open Mode -> Opt-In Cloud Sync)
```mermaid
flowchart TD
    Visitor([Writer Opens Likhoo]) --> Route{Workspace Route}
    Route -->|#write #think #type #keys #templates| Guest[Guest Workspace - Zero Login Barrier]
    Route -->|#studio #script| AuthCheck{Authenticated Session?}

    Guest --> LocalIDB[(Dexie / IndexedDB - guest partition)]
    AuthCheck -->|No| Preview[Read-Only Preview + Contextual Sign-In]
    AuthCheck -->|Yes| Studio[Write / Script Studio - account partition]

    Studio --> Queue[Coalesced Local Mutation Queue]
    Queue -.->|Opt-in Sync When Online| Hono[Hono Serverless API]
    Hono --> Sec[CORS Allowlist + Security Headers + Zod AST Validation]
    Sec --> Redis[Upstash Redis Sliding-Window Limiter]
    Redis -->|Allowed| RPC[PostgreSQL SECURITY DEFINER RPC + Advisory Lock]
    Redis -->|Throttled 429 / Outage 503| LocalSafe[Local IndexedDB Editing Continues Safely]
```

### Data Flow (`0` Network Calls Per Keystroke)
```mermaid
flowchart LR
    Key([Keystroke]) --> IME{IME Composing?}
    IME -->|No| Audio[Web Audio Procedural Synth - Local]
    IME -->|Yes / No| PM[TipTap / ProseMirror AST]
    PM -->|140ms Debounced rAF| Paginate[Batch Spacer Hide -> Geometric Read]
    PM -->|250ms Debounce| Save[(Dexie IndexedDB Atomic Put)]
    Save --> Mut[(Sync Mutation Queue)]
    Mut -.->|Idempotent Batch| API[Hono + Upstash Redis]
    API --> PG[(Postgres Documents + Version Snapshots)]
```

### Database Entity-Relationship (ER) Model
```mermaid
erDiagram
    PLANS ||--o{ PROFILES : quota
    PROFILES ||--o{ PROJECTS : owns
    PROFILES ||--o{ DAILY_ACTIVITIES : tracks
    PROFILES ||--|| PREFERENCES : stores
    PROJECTS ||--o{ DOCUMENTS : contains
    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : versions
    PROFILES ||--o{ SYNC_MUTATIONS : idempotency
```
> Full table attributes & column constraints documented in [docs/PDR_AND_ARCHITECTURE.md#5-entity-relationship-er-model](docs/PDR_AND_ARCHITECTURE.md#5-entity-relationship-er-model).

### Upstash Redis Rate Limiting & Defense-in-Depth Security
- **Upstash Redis Sliding-Window Throttling:** Protects serverless APIs against abuse (`projects:create` `5/60s`, `documents:put` `30/60s`, reads `60/60s`, `health` `120/60s`), returning `429 Retry-After` when exceeded.
- **Fail-Closed Without Stopping Writers:** When Redis is unavailable on protected endpoints, the backend fails closed (`503 RATE_LIMITER_UNAVAILABLE`) instead of exposing unprotected writes — while IndexedDB lets the writer keep drafting offline seamlessly.
- **Database & Client Isolation:** Owner-only `SELECT` RLS policies + revoked direct table writes (all cloud writes go through transactional `SECURITY DEFINER` RPCs with advisory locks & atomic free-tier project quota checks), recursive Zod TipTap AST validation, hostile HTML/SVG paste sanitization, and zero secrets bundled client-side.

---

## 5. Performance Engineering Measurements

Measured with **Chrome DevTools Protocol (CDP)** over 35 rapid keystrokes on the production `vite preview` bundle:

| Workload | Metric | Before | After | Improvement |
|---|---|---|---|---|
| **Write Studio (`20k` words / `39` A4 pages)** | Keystroke-to-rAF `p50` | `304.66 ms` | **`20.78 ms`** | **`14.7× faster`** |
| **Write Studio (`20k` words / `39` A4 pages)** | Layout Passes (`LayoutCount`) | `2,770` | **`42`** | **`66× fewer`** |
| **Write Studio (`20k` words / `39` A4 pages)** | Layout Duration | `5,306.08 ms` | **`203.64 ms`** | **`26× faster`** |
| **Script Studio (`80` pages / `1,540` blocks)** | Keystroke `avg` (`p95`) | `243.26 ms` (`435.92 ms`) | **`58.63 ms` (`97.51 ms`)** | **`4.1× faster avg`** |
| **Script Studio (`80` pages / `1,540` blocks)** | Long Tasks (`>50ms`) | `54` | **`3`** | **`18× fewer`** |
| **Brand Wordmark Payload** | Image Size | `377 KB` PNG | **`18.7 KB` WebP** | **`95% smaller`** |

---

## 6. Product Engineering & Analytics Architecture

### Client-Side Writer Analytics (Live On-Device — Privacy First)
All writing telemetry runs locally with **zero manuscript text sent to third-party trackers**:
- **Vocabulary Diversity Score & Unique Words** (live EN/বাংলা word scoring in status bar)
- **30-Day Writing Streak & Daily Goal** (`250`/`500` words, calendar-date local tracking)
- **Type Space Grapheme Telemetry** (`Intl.Segmenter` NFC WPM, accuracy %, session history)
- **Screenplay Script Breakdowns** (scene count, character appearance pills, per-character dialogue counts, structural checks)

### Privacy-Safe Product Analytics Plan (Defined For Consent-Aware Pilot)
Third-party telemetry SDKs (e.g., PostHog) are deferred until pilot stage. Every product KPI defines explicit denominators without logging user writing, pasted text, or keystrokes:
- **Activation** · **Time to First Saved Draft** · **Day-7 Return** · **Save Reliability** (saves vs retries/conflicts) · **Export Completion** · **Studio Sign-In Conversion**.

---

## 7. Brand Identity & Hero Banner System (`/brand` & `/banner-design`)

![Likhoo Brand Identity & Palette Plate](assets/banners/likhoo-brand-plate-1200x630.png)

Full visual identity rules, logo clear-space specs, Warm Editorial (`#fbfaf7` / `#526e5c`) & Charcoal Editorial (`#141311` / `#d8c29d`) tokens, and bilingual typography scales: **[docs/BRAND_GUIDELINES.md](docs/BRAND_GUIDELINES.md)** · **[assets/brand/design-tokens.json](assets/brand/design-tokens.json)**.

---

## 8. Verified Engineering Evidence & Honest Scope Boundaries

- **Lint & Types:** `oxlint` (`0` warnings, `0` errors across `94` files) & strict `tsc -b` clean
- **Unit & API Suite:** `90/90` passing across `30` Vitest files (IndexedDB recovery/conflicts, Hono API & Upstash Redis rate limiting, Unicode Find/Replace, pagination geometry, `297`-entry SmartScript search & cross-account isolation)
- **Production Bundle:** `2,305` Vite modules clean (`0` >500 kB chunk warnings, `0` moderate/high npm vulnerabilities)
- **Real-Browser Chromium E2E:** `37/37` Playwright Chromium tests passing (`1440px`, `768px`, `360px` viewports — offline save, simulated IndexedDB quota recovery, renderer & browser crash recovery, multi-tab conflicts, simulated Bengali IME composition, SmartScript drawer insertion, `Dialogue Tuner`, and Print/PDF generation)
- **Open Manual Gates:** Physical OS Bengali IME candidate hardware testing, physical speaker auditioning, independent screen-reader audit, physical printer verification, and live remote SQL/OAuth deployment remain explicitly outside headless browser scope.

---

<p align="center">
  <strong>Try Likhoo Live:</strong> <a href="https://likhoo-five.vercel.app/">https://likhoo-five.vercel.app</a>
</p>
