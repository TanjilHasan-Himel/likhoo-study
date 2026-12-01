<p align="center">
  <img src="assets/banners/likhoo-hero-1280x640.png" alt="Likhoo — Bilingual Local-First Creative Writing & Screenplay Engineering Case Study" width="100%" />
</p>

# Likhoo (লিখো) — Product, Customer & Engineering Case Study

**Live App:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)

**Latest development milestone — 1 December 2026:** [Restoring the writing viewport](docs/milestones/2026-12-writing-viewport.md). Both studios now reserve the remaining application height for the manuscript, with compact controls and reversible focus mode. Screenshots and measurements use a local production build with fictional content; publication is distinct from production acceptance.

> **A bilingual (`English` & `বাংলা`), local-first workspace for distraction-free writing, acoustic typing focus, paginated book drafting, and structured screenwriting — designed so anyone can write immediately with zero login barrier.**
>
> *Scope & Privacy Note: Production application code, business configurations, and private workspace data remain in a separate private repository. This public showcase presents the engineering architecture, UX workflows, brand identity, live screenshots, and verified test/benchmark results.*

---

## 1. The Need & Product Engineering Focus

Most digital writing tools split writers into an avoidable trade-off:
- **Heavy office suites** (`Word`, `Google Docs`) crowd the page with corporate toolbars and lag during long-document edits.
- **Traditional screenwriting tools** (`Final Draft`, `WriterDuet`, `Fade In`, `Trelby`) center English ASCII assumptions where Bengali conjuncts (*juktakkhor*) and vowel diacritics clip across page breaks or require upfront accounts/paywalls.
- **Minimalist note apps** look quiet initially but lack measured A4/Letter pagination, find/replace, scene navigation, crash recovery, and reliable print/PDF export.

### What Likhoo Solves (Customer Pain -> Engineering Solution)

| Writer Problem | Root Cause | Engineered Solution |
|---|---|---|
| **Login wall before typing a single word** | OAuth gates block first-time exploration | **Guest-First Open Mode** (`Write Space`, `Think Space`, `Type Space`, `Keyboard Lab`, `Templates`) persisted locally in IndexedDB; studio routes (`#studio`, `#script`) stay isolated behind contextual Google OAuth |
| **Accidental deletes or destructive clicks** | Immediate chip removal & silent overwrites | **Reversible Mistake UX**: `Applied "..." -> Revert` strip, two-step `× -> Confirm / Cancel` + `Restore` trays, atomic `Replace all`, and isolated `PageBreak` undo groups |
| **Lag on 20,000-word / 80-page scripts** | Full React transaction re-renders & interleaved DOM reads/writes | `shouldRerenderOnTransaction: false`, compact shallow toolbar subscriptions, `250ms` debounced AST snapshots, and batched spacer hiding during `rAF` measurement |
| **Broken Dark-Mode Print & Bengali PDFs** | Screen dark tokens leak into print; grid wrappers clip cues & tall vowels | Isolated `@media print` `#ffffff`/`#000000` sheet renderer, `display: block` wrapper reset, `break-inside: avoid` cues, and `5pt` top clearance for Bengali `ি` diacritics |
| **Fractured Bengali typing & shortcuts** | Naive UTF-16 `.length` splits & IME interference | Unicode `NFC` + `Intl.Segmenter` grapheme math across WPM scoring, Find/Replace & pagination, plus `event.isComposing` audio/shortcut guards |
| **Cross-tab overwrites or session leaks** | Unscoped browser storage | Strict `ownerId`-partitioned Dexie IndexedDB stores, pre-logout/OAuth flush hooks, revision compare-and-swap, and recoverable conflict copies |

---

## 2. Visual Product Tour & How to Use

**1. Instant Guest Writing (`Write Space`)** — Draft immediately in English or বাংলা with Focus Mode, typography choices (`Newsreader`, `Tiro Bangla`, `Hind Siliguri`), Web Audio switch acoustics, and offline JSON/PNG backups.
![Likhoo Write Space in Light Warm Editorial Theme](assets/screenshots/01-write-space-light.png)

**2. Paginated Books & Manuscripts (`Write Studio`)** — Real `A4` / `US Letter` paper geometry, aligned inch Margin Ruler, `H1`–`H3` Outline drawer, `Ctrl+F` Find & Replace, `Ctrl+Enter` Page Breaks, paper-only zoom (`50%..150%`), and device Web Speech `Read Aloud`.
![Likhoo Write Studio with A4 Measured Pagination and Margin Ruler](assets/screenshots/02-write-studio-a4-light.png)

**3. Screenwriting & Bidirectional Dialogue Tuning (`Script Studio` Dark Mode)** — Single-keystroke role cycling (`Tab` / `Ctrl+Alt+1..7`), `Prev / Next scene` stepper, live Cast **Dialogue Tuner** synced to canonical prose blocks, and clean white-paper PDF output.
![Likhoo Script Studio in Charcoal Dark Theme](assets/screenshots/03-script-studio-dark.png)

**4. Offline 297-Keyword Filmmaking Dictionary (`SmartScript`)** — Lazy-loaded `Keywords` inspector tab spanning `297` EN/বাংলা terms across `15` categories, custom owner-scoped terms, caret `Insert` with 1-click `Revert`, and reversible hide/restore.
![Likhoo SmartScript 297-Keyword Offline Dictionary Drawer](assets/screenshots/04-smartscript-297-drawer.png)

**5. Mechanical Keyboard & Sound Lab (`Keyboard Lab` + `Type Space`)** — Test **100% Full-Size**, **80% TKL**, and **65% Compact** ANSI/ISO layouts with 7 procedural Web Audio profiles (`Velvet ASMR`, `Soft Wood`, `Creamy Jade`, `Marble Clack`, `Typewriter`) and grapheme-accurate WPM scoring.
![Likhoo Keyboard Lab with 100% Full-Size Hardware Layout](assets/screenshots/05-keyboard-lab.png)

---

## 3. Architecture, Security, Data Flow & Analytics (Expandable Technical Reference)

Everything stays organized here in one place — compact on first read, expandable when you want the full engineering blueprint.

<details>
<summary><strong>System Architecture & Guest-to-Cloud Flow Diagram (Mermaid)</strong></summary>

```mermaid
flowchart TD
    Visitor([Writer Opens Likhoo]) --> Route{Workspace Route}
    Route -->|#write #think #type #keys #templates| Guest[Guest Workspace - Zero Login Barrier]
    Route -->|#studio #script| AuthCheck{Authenticated Session?}

    Guest --> LocalIDB[(Dexie / IndexedDB - guest partition)]
    AuthCheck -->|No| Preview[Read-Only Studio Preview + Contextual Sign-In]
    AuthCheck -->|Yes| Studio[Write / Script Studio - account partition]

    Studio --> Queue[Coalesced Local Mutation Queue]
    Queue -.->|Opt-in Sync When Online| API[Stateless Serverless API]
    API --> Sec[Strict Origin CORS + Security Headers + Schema AST Validation]
    Sec --> Redis[Upstash Redis Sliding-Window Limiter]
    Redis -->|Allowed| RPC[PostgreSQL Transactional RPC + Advisory Lock]
    Redis -->|Throttled 429 / Fail-Closed 503| LocalSafe[Local IndexedDB Editing Continues Safely]
```

</details>

<details>
<summary><strong>End-to-End Keystroke & Sync Data Flow (Zero Keystroke API Calls)</strong></summary>

```mermaid
flowchart LR
    Key([Keystroke]) --> IME{IME Composing?}
    IME -->|No| Audio[Web Audio Procedural Synth - Local]
    IME -->|Yes / No| PM[TipTap / ProseMirror AST]
    PM -->|140ms Debounced rAF| Paginate[Batch Spacer Hide -> Geometric Read]
    PM -->|250ms Debounce| Save[(Dexie IndexedDB Atomic Put)]
    Save --> Mut[(Sync Mutation Queue)]
    Mut -.->|Idempotent Retryable Batch| API[API + Redis Limiter]
    API --> PG[(Versioned Document Store + Revision Compare-and-Swap)]
```

</details>

<details>
<summary><strong>Logical Entity-Relationship (ER) Model (Sanitized Overview)</strong></summary>

```mermaid
erDiagram
    PLANS ||--o{ PROFILES : configures
    PROFILES ||--o{ PROJECTS : owns
    PROFILES ||--o{ DAILY_ACTIVITIES : tracks_streak
    PROFILES ||--|| PREFERENCES : stores
    PROJECTS ||--o{ DOCUMENTS : contains
    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : snapshots
    PROFILES ||--o{ SYNC_MUTATIONS : ensures_idempotency
```

</details>

<details>
<summary><strong>Upstash Redis Rate Limiting & Defense-in-Depth Security Boundaries</strong></summary>

- **Upstash Redis Rate Limiting (Fail-Closed Pattern):** Endpoint-specific sliding-window throttling protects serverless routes from burst abuse and retry storms (returning `429 Retry-After` on bursts and failing closed with `503` if the limiter is unreachable — without interrupting offline IndexedDB writing).
- **Database Isolation:** PostgreSQL Row-Level Security restricts reads strictly to the authenticated owner (`auth.uid()`), direct client table mutations are revoked, and writes execute via advisory-locked `SECURITY DEFINER` stored procedures with optimistic revision checks.
- **Client & Input Hardening:** Recursive Zod TipTap AST/depth checks, hostile HTML/SVG inline-image paste sanitization, strict `ALLOWED_ORIGINS` CORS + security headers (`X-Frame-Options: DENY`, `nosniff`, `Cache-Control: no-store`), `https://` avatar validation, and zero server secrets bundled client-side.

</details>

<details>
<summary><strong>Product Engineering & Privacy-First Analytics Side</strong></summary>

- **On-Device Writer Analytics (Live Today — Zero Tracking):**
  - Client-side **Vocabulary Diversity Score & Unique Words** (EN + বাংলা)
  - **30-Day Writing Streak & Daily Word Goal** (`250`/`500` words per local calendar date)
  - **Type Space Grapheme Telemetry** (`Intl.Segmenter` NFC WPM, accuracy %, local history)
  - **Screenplay Breakdowns** (scene count, character appearance pills, per-character dialogue counts, structural lint)
- **Privacy-First Product Measurement Principles:** No prose text, screenplay content, pasted data, credentials, or keystroke streams are logged. Remote telemetry tools (such as PostHog) remain intentionally deferred until pilot stage, focusing purely on aggregated lifecycle health (`Activation`, `Save Reliability`, `Export Completion`).

</details>

> Supporting reference docs: **[Full PDR & Architecture Spec](docs/PDR_AND_ARCHITECTURE.md)** · **[Brand Guidelines](docs/BRAND_GUIDELINES.md)** · **[Design Tokens JSON](assets/brand/design-tokens.json)**

---

## 4. Measured Performance Benchmarks (`vite preview` Production Build)

Profiled via **Chrome DevTools Protocol (CDP)** over 35 rapid keystrokes on `20,000`-word prose manuscripts (`39` A4 pages) and `80`-page screenplays (`1,540` blocks):

| Workload | Metric | Before | After | Improvement |
|---|---|---|---|---|
| **Write Studio (`20k` words / `39` A4 pages)** | Keystroke-to-rAF `p50` | `304.66 ms` | **`20.78 ms`** | **`14.7× faster`** |
| **Write Studio (`20k` words / `39` A4 pages)** | Layout Passes (`LayoutCount`) | `2,770` | **`42`** | **`66× fewer`** |
| **Write Studio (`20k` words / `39` A4 pages)** | Layout Duration | `5,306.08 ms` | **`203.64 ms`** | **`26× faster`** |
| **Script Studio (`80` pages / `1,540` blocks)** | Keystroke `avg` (`p95`) | `243.26 ms` (`435.92 ms`) | **`58.63 ms` (`97.51 ms`)** | **`4.1× faster avg`** |
| **Script Studio (`80` pages / `1,540` blocks)** | Long Tasks (`>50ms`) | `54` | **`3`** | **`18× fewer`** |
| **Brand Wordmark Asset** | Image Size | `377 KB` PNG | **`18.7 KB` WebP** | **`95% smaller`** |

---

## 5. Brand Identity & Design System

![Likhoo Brand Identity & Palette Plate](assets/banners/likhoo-brand-plate-1200x630.png)

Warm Editorial Light (`#fbfaf7` / `#526e5c`), Charcoal Editorial Dark (`#141311` / `#d8c29d`), and dedicated `#ffffff` Print isolation — full token & typography rules in **[docs/BRAND_GUIDELINES.md](docs/BRAND_GUIDELINES.md)**.

---

## 6. Verified Evidence & Honest Scope Boundaries

The counts below belong to earlier checkpoints. The [December studio milestone](docs/milestones/2026-12-studio-controls.md) records the current scoped verification and its limits; local test results do not establish production readiness.

- **Code Quality:** `oxlint` (`0` warnings, `0` errors across `94` files) & strict `tsc -b` clean; `0` moderate/high npm vulnerabilities
- **Automated Unit & API Tests:** `90/90` passing across `30` Vitest suites (Dexie schema/conflicts/recovery, server security/Zod/Redis rate-limiter policies with mocked/in-memory adapters, Unicode Find/Replace, pagination geometry, `297`-entry SmartScript lookup & owner isolation)
- **Browser E2E & PDF QA:** `37/37` Playwright Chromium tests passing across `1440px`, `768px`, and `360px` viewports (offline saves, quota/crash recovery, multi-tab conflicts, simulated IME events, SmartScript drawer, `Dialogue Tuner`, and visually inspected `page.pdf()` output)
- **Open Validation Gates:** Live remote Postgres/OAuth deployment, physical OS hardware Bengali IME candidate testing, physical speaker auditioning, independent screen-reader traversal, and physical hardware printer checks remain candidly outside local headless automation scope.

---

<p align="center">
  <strong>Try Likhoo Live:</strong> <a href="https://likhoo-five.vercel.app/">https://likhoo-five.vercel.app</a>
</p>
