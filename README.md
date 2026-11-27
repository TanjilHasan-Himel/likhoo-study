<p align="center">
  <img src="assets/banners/likhoo-hero-1280x640.png" alt="Likhoo — Bilingual Local-First Creative Writing & Screenplay Engineering Case Study" width="100%" />
</p>

# Likhoo (লিখো) — Product, Customer & Engineering Case Study

**Live Interactive App:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)

> **A bilingual (`English` & `বাংলা`), local-first workspace built for distraction-free writing, acoustic typing focus, long-form document craft, and structured screenwriting — designed so anyone can write immediately with zero login barrier.**
>
> *Note on Repository Boundaries: Production source code and credentials live in a separate private repository. This public showcase documents architecture, PDR discovery, product & customer engineering, UX workflows, brand guidelines, live screenshots, and verified test/benchmark evidence.*

---

## Quick Navigation

| Section | Focus | Deep Dive Link |
|---|---|---|
| **Live Product** | Try guest writing, typing lab, sound packs & UI immediately | [likhoo-five.vercel.app](https://likhoo-five.vercel.app/) |
| **The Need & Inspiration** | Writer pain points, needs, idea inspiration & lessons learned | [#1-the-need--idea-inspiration](#1-the-need--idea-inspiration) |
| **Product & Customer Eng** | What we engineered end-to-end across 6 core pain points | [#2-product--customer-engineering-what-we-solved](#2-product--customer-engineering-what-we-solved) |
| **Visual Tour & How to Use** | Real screenshots & step-by-step usage guide (Light & Dark) | [#3-visual-product-tour--how-to-use](#3-visual-product-tour--how-to-use) |
| **PDR Study** | Stakeholder matrix, BR-01..BR-07 requirements & trade-offs | [docs/PDR_AND_ARCHITECTURE.md](docs/PDR_AND_ARCHITECTURE.md) |
| **Technical Engineering** | Performance benchmarks (20k words / 80 pages), Pagination, Print CSS, Security | [#4-technical-engineering-study](#4-technical-engineering-study) |
| **Brand & Design System** | Warm Editorial & Charcoal tokens, typography scale, banner rules | [docs/BRAND_GUIDELINES.md](docs/BRAND_GUIDELINES.md) · [design-tokens.json](assets/brand/design-tokens.json) |
| **Verification Evidence** | Measured Chromium CDP latencies & automated E2E coverage | [#5-verified-engineering-evidence--honest-boundaries](#5-verified-engineering-evidence--honest-boundaries) |

---

## 1. The Need & Idea Inspiration

### Why Another Writing Tool?
Most writing apps force writers into frustrating compromises:
1. **Heavy Office Processors (`Google Docs`, `Word`)**: Built for memos — overwhelming toolbars, mandatory cloud accounts, sluggish long-document reflows, and zero creative atmosphere.
2. **Legacy Screenwriting Tools (`Final Draft`, `Movie Magic`, `Fade In`, `WriterDuet`, `Trelby`)**: Built predominantly around ASCII uppercase English rules (`INT.`, `CHARACTER`), subscription gates, or weak Bengali Unicode support where conjuncts break and tall vowel diacritics clip across page breaks.
3. **Fragile Minimalist Apps**: Calm visually, yet missing measured A4/Letter pagination, find/replace, scene navigators, crash recovery, and clean print/PDF isolation.

### Idea Inspiration & Product Philosophy
Likhoo synthesizes ideas from distraction-free editors (`OmmWriter`, `iA Writer`), tactile typing tools (`Monkeytype`), and structured screenwriting suites (`WriterDuet`, `Fade In`, `Final Draft`, `Trelby`) around three rules:

- **Zero Friction at Entry (`Guest-First`):** Everyday writing, quick capture, typing practice, sound packs, templates, and JSON/PNG/PDF exports open with zero signup.
- **Serious Craft Behind Calm Glass (`Studio Mode`):** Multi-page A4/Letter books and formatted screenplays stay one toggle away, with sticky dual-rail tools that never bury the manuscript canvas.
- **Native English + `বাংলা` Equality:** Self-hosted `Newsreader`, `Tiro Bangla`, `Hind Siliguri`, `Courier Prime`, and `Noto Serif Bengali`, grapheme-safe `Intl.Segmenter`, and physical IME composition guards on every keystroke.

---

## 2. Product & Customer Engineering (What We Solved)

| Customer Pain Point | Engineering Root Cause | How Likhoo Solves It |
|---|---|---|
| **1. "Login walls stop me before I start writing."** | Apps gate the canvas behind OAuth before delivering value. | Guest mode opens straight into `Write Space`, `Think Space`, `Type Space`, `Keyboard Lab`, and `Template Library` backed locally by IndexedDB. Studio spaces (`#studio`, `#script`) stay isolated behind contextual Google OAuth with calm read-only previews. |
| **2. "One bad accidental click deletes tags or breaks my draft."** | Instant destructive chip removals and silent text replacements. | Reversible UX everywhere: one-click **`Applied "..." -> Revert`** strip for SmartType replacements, two-step **`× -> Confirm / Cancel`** + **`Restore`** trays for Cast/Locations, `closeHistory` isolation on `PageBreak`, and single-transaction `Replace all`. |
| **3. "Typing 20,000 words or 80 pages turns web editors sluggish."** | Running React full-state re-renders (`shouldRerenderOnTransaction: true`) and interleaved DOM writes/reads per keystroke. | Disabled per-transaction React re-renders (`false`), shallow-compared compact toolbar slices, debounced snapshot extraction (`>=250ms`), and batched spacer hiding during `rAF` layout reads (`14.7×` faster p50 typing latency on 20k-word manuscripts). |
| **4. "Printing or Saving PDF in Dark Mode produces broken or unreadable black pages."** | Dark UI variables bleed onto print sheets; grid wrappers slice screenplay cues; skip-links stamp onto PDF pages. | Dedicated `@media print` sheet renderer forcing `#ffffff` paper & `#000000` ink regardless of active Dark Mode, suppressed skip-links/toolbars, reset grid containers to `display: block`, protected cues with `break-inside: avoid`, and added `5pt` top clearance so tall Bengali `ি` vowel marks never bleed across page seams. |
| **5. "Bengali characters break during typing tests, shortcuts & screenwriting."** | Splitting JS strings by UTF-16 code units breaks conjuncts (*juktakkhor*), and IME composition fires unintended shortcuts. | Adopted Unicode `NFC` normalization + `Intl.Segmenter` grapheme clustering everywhere (Type Space WPM, Find/Replace, Page Split binary search) and gated key/audio handlers against `event.isComposing`. |
| **6. "Switching tabs, closing browsers, or account changes risk draft leaks."** | Unscoped local storage mixes guest and signed-in drafts or drops dirty buffers before OAuth redirects. | Strict `ownerId`-partitioned Dexie IndexedDB tables (`guest` vs `account:<userId>`), explicit pre-redirect & pre-logout flushes, revision conflict copies, and zero silent cloud upload of guest drafts. |

---

## 3. Visual Product Tour & How to Use

### Step 1 — Start Writing Instantly in `Write Space` (Guest-Friendly)
Open [likhoo-five.vercel.app](https://likhoo-five.vercel.app/) and start drafting immediately in English or বাংলা. Switch fonts (`Newsreader`, `Tiro Bangla`, `Hind Siliguri`), toggle **Focus Mode**, enable procedural keystroke acoustics, or download a local JSON backup/Quote PNG anytime.

![Likhoo Write Space in Light Warm Editorial Theme](assets/screenshots/01-write-space-light.png)

---

### Step 2 — Draft Books & Long-Form Chapters in `Write Studio` (A4 / US Letter)
Switch to **Write Studio** for measured paper geometry (`A4` or `US Letter`), aligned inch Margin Ruler, `Heading 1–3` outline drawer, `Ctrl+F` Unicode Find & Replace, `Ctrl+Enter` manual page breaks, paper-only zoom (`50%..150%`), and device Web Speech `Read Aloud`.

![Likhoo Write Studio with A4 Measured Pagination and Margin Ruler](assets/screenshots/02-write-studio-a4-light.png)

---

### Step 3 — Format Screenplays & Tune Dialogue in `Script Studio` (Charcoal Dark Mode)
Use single-keypress role transitions (`Tab` or `Ctrl+Alt+1..7`) across **Scene**, **Action**, **Character**, **Parenthetical**, **Dialogue**, **Transition**, and **Shot**. Click **Prev / Next scene** or open **Cast -> Tune** to edit every line of a character's dialogue live in the **Dialogue Tuner**, synced directly with canonical script blocks.

![Likhoo Script Studio in Charcoal Dark Theme with Bilingual Script and Scene Rail](assets/screenshots/03-script-studio-dark.png)

---

### Step 4 — Browse & Customize 297 Bilingual Filmmaking Keywords Offline (`SmartScript`)
Open the **Keywords** rail tab (lazy-loaded cleanly on demand) to search `297` curated English & Bengali filmmaking keywords across `15` categories (`scene_prefix`, `shot_size`, `camera_movement`, `sound`, `transition`, etc.), add owner-scoped custom terms, insert directly at the cursor, or hide suggestions with 1-click restore.

![Likhoo SmartScript 297-Keyword Offline Dictionary Drawer](assets/screenshots/04-smartscript-297-drawer.png)

---

### Step 5 — Test Keyboards & Mechanical Switch Profiles (`Keyboard Lab` + `Type Space`)
Practice bilingual typing accuracy with `Intl.Segmenter` grapheme precision or audition switches (`Velvet ASMR`, `Soft Wood`, `Creamy Jade`, `Marble Clack`, `Typewriter`) on **100% Full-Size**, **80% TKL**, and **65% Compact** ANSI/ISO hardware decks.

![Likhoo Keyboard Lab with 100% Full-Size Hardware Layout and Velvet ASMR Sound Profile](assets/screenshots/05-keyboard-lab.png)

---

## 4. Technical Engineering Study

### System Architecture
```mermaid
flowchart LR
    Writer[Writer Browser] --> UI[React + Strict TypeScript + Tailwind]
    UI --> Editor[TipTap / ProseMirror Canonical AST]
    Editor --> PageSolver[Non-Destructive A4/Letter Pagination]
    Editor --> Smart[SmartSuggest + Lazy 297-Term Catalog]
    UI --> Dexie[Dexie / IndexedDB Owner-Scoped Store]
    UI --> Audio[Web Audio Procedural ASMR Engine]
    UI --> Print[Isolated Print/PDF & Canvas PNG Exporter]
    Dexie -. Opt-in OAuth .-> API[Hono Serverless API + Zod AST Checks]
    API --> RLS[PostgreSQL RLS + Transactional RPCs]
    API --> Redis[Upstash Redis Fail-Closed Rate Limiter]
```

### Measured Performance Engineering (`vite preview` Production Bundle)
Rather than guessing optimization impact, we profiled real Chromium sessions via **Chrome DevTools Protocol (CDP)** over 35 rapid keystrokes on `20,000`-word prose manuscripts (`39` A4 pages) and `80`-page heavy screenplays (`1,540` blocks):

| Workload | Metric | Before Optimization | After Optimization | Gain |
|---|---|---|---|---|
| **Write Studio (20k words / 39 A4 pages)** | Keystroke-to-rAF `p50` | `304.66 ms` | **`20.78 ms`** | **`14.7× faster`** |
| **Write Studio (20k words / 39 A4 pages)** | Layout Passes (`LayoutCount`) | `2,770` | **`42`** | **`66× fewer layouts`** |
| **Write Studio (20k words / 39 A4 pages)** | Layout Duration | `5,306.08 ms` | **`203.64 ms`** | **`26× less layout work`** |
| **Script Studio (80 Letter pages / 1,540 blocks)** | Keystroke `avg` (`p95`) | `243.26 ms` (`435.92 ms`) | **`58.63 ms` (`97.51 ms`)** | **`4.1× faster avg`** |
| **Script Studio (80 Letter pages / 1,540 blocks)** | Long Tasks (`>50ms`) | `54` | **`3`** | **`18× fewer stalls`** |
| **Initial Brand Assets** | Calligraphy Wordmark Payload | `377 KB` | **`18.7 KB` WebP** | **`95% smaller`** |

How we achieved it:
1. Eliminated `shouldRerenderOnTransaction: true` on heavy TipTap instances — subscribing only compact, shallow-compared UI slices while debouncing heavy AST snapshot/vocabulary passes (`>=250ms`) with a synchronous pre-save/pre-print flush.
2. Eliminated interleaved DOM writes inside geometric measurement loops by batching `[data-page-spacer="true"]` hiding before measuring and restoring once in `finally`, plus `140ms` multi-page debouncing.
3. Code-split routes, export dialogs, and the `297`-keyword SmartScript drawer cleanly into `React.lazy` chunks so zero chunks cross the `500 kB` threshold.

### Data Reliability & Security Architecture
- **Atomic Owner Isolation:** Every local IndexedDB table (`drafts`, `projects`, `mutations`, `notes`, `profiles`) keys strictly by `ownerId` (`guest` vs `account:<userId>`); active account workspaces unmount cleanly on explicit sign-out while preserving open buffers during transient session expiry.
- **No Silent Overwrites:** Two-tab concurrent edits surface explicit revision conflict alerts and recover divergent drafts into separate projects (`restoreAsProject`).
- **Defense-in-Depth Server Boundaries:** Authenticated API routes enforce bearer validation, `ALLOWED_ORIGINS` CORS, Upstash Redis fail-closed throttling (`429` / `503`), recursive Zod TipTap schema/depth validation, owner-only `SELECT` RLS policies, and `SECURITY DEFINER` Postgres RPCs.

---

## 5. Brand Identity & Design System (`/brand` & `/banner-design`)

![Likhoo Brand Identity & Palette Plate](assets/banners/likhoo-brand-plate-1200x630.png)

Likhoo's visual language pairs calm editorial warmth with high-contrast accessibility:
- **Warm Editorial (Light):** `#fbfaf7` Warm Paper ground · `#282b28` Ink · `#526e5c` Sage accent
- **Charcoal Editorial (Dark):** `#141311` Charcoal ground · `#efeae0` Ivory ink · `#d8c29d` Sand Gold accent
- **Studio Print Paper:** Dedicated `@media print` `#ffffff` sheet override ensuring clean, ink-safe A4/Letter output regardless of theme.

Full typography specs, clear-space logo rules, and machine-readable tokens: **[docs/BRAND_GUIDELINES.md](docs/BRAND_GUIDELINES.md)** · **[assets/brand/design-tokens.json](assets/brand/design-tokens.json)**.

---

## 6. Verified Engineering Evidence & Honest Boundaries

Every claim in this study reflects actual verified local/browser checks (never inferred from unfinished plans):

- **Static Quality:** `oxlint` (`0` warnings, `0` errors across `94` files) & strict `tsc -b` clean
- **Automated Unit & API Suite:** `90/90` tests passing across `30` Vitest suites (IndexedDB schema/recovery/conflicts, server API & Redis rate limiting, Unicode Find/Replace, pagination geometry, `297`-entry SmartScript lookup & cross-account isolation)
- **Production Bundle:** `2,305` Vite modules built cleanly with `0` chunk warnings and `0` moderate/high npm vulnerabilities
- **Real-Browser Chromium E2E:** `37/37` Playwright Chromium tests passing across `1440px`, `768px`, and `360px` viewports (offline saves, simulated IndexedDB quota recovery, renderer & browser-process crash recovery, multi-tab conflicts, simulated Bengali IME composition, SmartScript drawer insertion, `Dialogue Tuner`, and Print/PDF generation)
- **Playwright `page.pdf()` Visual Audit:** Inspected rendered 5-page Letter Screenplay PDFs and A4 Write Studio PDFs directly from Dark Mode UI — confirming crisp `#ffffff` paper, selectable EN/বাংলা Unicode text, zero UI chrome leakage, and clean diacritic/cue pagination boundaries.

### Candid Remaining Validation Gates
- Physical OS hardware Bengali IME (Windows/macOS IME candidates), physical speaker acoustic tuning, independent screen-reader manual traversal, physical hardware printer output, and live remote production OAuth/SQL migration verification require manual environment execution outside local headless automation.

---

<p align="center">
  <strong>Explore Likhoo Live:</strong> <a href="https://likhoo-five.vercel.app/">https://likhoo-five.vercel.app</a>
</p>
