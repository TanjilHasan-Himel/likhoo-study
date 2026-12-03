<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/logo-light.png" />
    <img src="assets/brand/logo-light.png" alt="Likhoo — room for words, in বাংলা and English" width="220" />
  </picture>
</p>

# Likhoo / লিখো

**A quiet place for a thought. A complete workspace for a manuscript.**

Bengali and English writing, structured screenplays and an adjustable typing soundscape, built around local recovery and deliberate account synchronization.

**[Open Likhoo](https://likhoo-five.vercel.app/)** · Product & engineering case study · Updated **3 December 2026**

> **Current stage: pre-launch verification.** The application is available to try; this is not a claim that every feature or release gate is complete. This public repository contains the showcase and sanitized evidence. Application source, private history, internal documents and user writing stay private.

## The product, at a glance

| Space | What you can do | Access and saving |
| --- | --- | --- |
| **Write Space** | Start writing immediately; word-limit feedback, local backups and share cards | Guest: 250 words; signed in: 400 words. This quick-writing space stays local. |
| **Think Space** | Save a titled thought and bring it into Write Studio as a reference | 200-word thoughts; local saving, no login required |
| **Write Studio** | Long-form formatting, basic grid tables, inline images, contextual references and PDF/PNG export | Google sign-in for entry; managed projects use local recovery + account cloud sync |
| **Script Studio** | Screenplay blocks, inline images, scene navigation, character tools, production reports and print/PDF | Google sign-in for entry; the same local recovery and account sync model |
| **Type Space & Keyboard Lab** | Practice Bengali/English typing; explore key feedback and configurable sounds | Open to guests; on-device processing |
| **Personal Library** | Find local manuscripts and recovery copies; explicitly choose a copy to sync | Originals are not silently uploaded on login |

An account has **two cloud projects across the studios**. Local recovery is separate from that allowance. Project selection, creation, rename, confirmed deletion and quota feedback are available in the writing workspace.

## The tools, within reach

| What you want to do | Where to find it |
| --- | --- |
| Insert a picture into the manuscript | **Insert image** in either Studio toolbar, or paste a copied image at the cursor. Images are compressed before storage. |
| Keep a visual reference beside the writing | **Reference & location images** in the compact project header. Add a reference point or choose a saved screenplay location, then open its preview. |
| Add and edit a table | **Table** in Write Studio. Choose a grid size; add/remove rows or columns, toggle the header, and use Tab to move between cells. |
| Find screenplay actions | Icon-labelled **File, Edit, View, Format and Tools** menus. **Toolbar buttons** lets you pin more actions; page zoom commands work. |
| Add title-page contact details | **Document properties → Title page contact details**. Address, phone and email print at the lower-left. |
| See who appears in which scenes | **Tools → Production reports**. The character index groups ordered scene numbers together for each character, with printable reports. |
| Save a manuscript backup | Write Studio's **Document actions → Download draft backup**, or Script Studio's **File → Download manuscript backup**. Restore through Personal Library. Fountain is text-only. |

Basic tables support formatted paragraph cells, autosave, account synchronization, backups, PDF and grid PNG export. Merged/nested cells, cell images and column resizing are outside this version. A row taller than a physical page remains an editor-layout limitation; PNG rejects an oversized row rather than silently cutting it off. This is not a claim of Word/Docs parity. Reference labels are descriptive and do not automatically follow scene renames.

### Pictures inside a screenplay

![Script Studio with the visible image action and a fictional station reference inserted between manuscript paragraphs](assets/screenshots/script-inline-image.png)

### A picture and an editable table in Write Studio

![Write Studio showing its image and table controls with a small Bengali and English grid](assets/screenshots/write-image-table.png)

These two screenshots show a **local offline fixture** with fictional text and a test identity. The offline indicator is intentional. Real account image/table/contact persistence was tested separately against the existing backend; these pictures are not production-deployment evidence.

**Also available:** Himel Mode, paragraph focus, typewriter scrolling and fullscreen writing. Production reports derive from screenplay content; filtering and a grouped character scene index help review the script without maintaining a separate spreadsheet.

## More room for the writing

The surrounding controls are compact; paper dimensions, manuscript fonts and document zoom are preserved. Contextual properties and collapsible references keep setup out of the way. A single conflict indicator opens an accessible version comparison with recovery protection. The manuscript and Navigator scroll independently; focus mode hides surrounding controls.

| Browser viewport | Script Studio writing area | Write Studio writing area |
| --- | ---: | ---: |
| 1366 × 768 | **614px · 79.9%** | **605px · 78.8%** |
| 1920 × 1080 | **926px · 85.7%** | **917px · 84.9%** |

Measured on a local production build at normal browser zoom, 1 December 2026. Tablet/mobile layouts were exercised separately; these desktop ratios are not claimed for phones.

### Write Studio · light

![Write Studio with a full-height manuscript, compact controls and contextual document tools](assets/screenshots/studio-writing-viewport-light.png)

### Script Studio · dark

![Script Studio with an independently scrolling Navigator and compact writing controls](assets/screenshots/studio-writing-viewport-dark.png)

These screenshots use fictional fixture text and test identities. They show a local production build, not a personal manuscript or proof of every production workflow.

## Where a word is saved

```mermaid
flowchart LR
    A[Accepted editor change] --> B[Local autosave]
    B --> C[IndexedDB: draft + pending mutation]
    C --> D{Managed account project?}
    D -->|No| E[Local only]
    D -->|Yes, active session and online| F[Authenticated gateway]
    F --> G[PostgreSQL revision check + commit]
    G --> H[Confirmed cloud timestamp]
    D -->|Offline or unavailable| I[Keep local work pending]
    I --> F
```

- **Fast local recovery:** autosave is scheduled after 800ms of idle time, with a 5-second deadline during continuous accepted typing. Ctrl+S / ⌘S saves locally and requests synchronization for managed projects; it is not the browser's Save Page operation.
- **Deliberate cloud traffic:** a 10-second queue debounce and 20-second foreground polling separate cloud work from keystrokes. Login, focus, reconnection and Sync now also request a run. These are scheduling intervals, not network delivery guarantees.
- **Truthful save state:** current/previous device dates and confirmed server dates are distinct. “Saved to cloud” requires confirmed remote persistence; a local save or an old cloud timestamp does not imply pending edits or images are uploaded.
- **Offline safety:** an already-open editor keeps saving locally. Reconnection retries pending work. A crash can lose changes that have not reached a completed local transaction. Browser storage deletion, disk failure and a fully offline cold start have separate limits; manual backups still matter.
- **Same account, separate origins:** localhost and the live site have separate browser databases. Managed projects meet through the same account backend. Guests and standalone local originals are not automatically imported.
- **Session policy:** one active application session per account, shared by its tabs. Another independent login is denied while that session is active; an expired lease permits takeover. This is not simultaneous collaborative editing. A newly arriving revision for an already-open cached document may require explicit review.

### Integrity, without a zero-loss promise

Local draft and queue writes share one transaction. Cloud writes use database transactions, mutation IDs and revision checks; conflicts are preserved for review rather than silently overwritten. Local storage and the cloud are **two separate transaction boundaries**, joined by a durable queue—not one distributed ACID transaction.

The gateway validates identity, ownership and the active server session. Protected database/storage operations are not exposed as unrestricted browser writes. Redis provides request throttling; PostgreSQL stores manuscripts; private object storage holds owned image assets.

## Bengali typography & screenplay output

Bengali/English support includes Unicode and grapheme-aware operations, IME composition guards and font choices including Tiro Bangla, Noto Bengali and Courier Prime. Pagination measures rendered visual lines and rich fragments rather than recreating formatted text as plain strings. Character cues, optional parentheticals and initial dialogue stay grouped; longer dialogue uses continuation markers. Print/PDF uses the measured fragment boundaries and dedicated print styling.

Chromium PDF regressions have exercised Bengali/English scripts, native and prepared printing, cue grouping and boundary content. Physical printer, real OS IME and screen-reader acceptance remain separate manual gates.

## What has actually been verified

| Evidence | Result and boundary |
| --- | --- |
| **1 Dec · workspace baseline** | 202 unit tests; 35 distinct scoped browser cases across runs; typecheck/lint/build passed. Not a whole-browser-suite certification. |
| **1 Dec · PDF regression** | 20 generated PDFs / 120 pages checked; selected actual page renders visually inspected. Not a physical printer certification. |
| **2 Dec · account/session backend** | Actual local + hosted session acquisition, busy-session denial, expiry/takeover, stale-access denial, owner separation and protected-access checks passed with disposable fixtures. No mocked cloud transport in that scenario. |
| **2 Dec · Google acceptance** | Owner reports login/logout, correct return origin and refresh persistence work on both local and live sites. This is owner-reported manual evidence. |
| **2 Dec · save verification** | Actual local-to-hosted save timestamps, shared-session hydration, offline edits, reconnect and explicit version adoption passed with a disposable account. Local rollback/limits/queue tests passed separately. |
| **2 Dec · durability regression** | 30 targeted unit tests and 6 Chrome cases passed: guest/account Ctrl+S, continuous typing, renderer crash and browser-process crash recovery. Physical power loss was not tested. |

Results describe specific builds and scenarios. They do not establish unlimited capacity, independent security certification or universal browser compatibility.

### Earlier performance measurements

An earlier production-build CDP comparison on the same fixtures measured Write Studio at **20,000 words / 39 A4 pages**: keystroke-to-rAF median **304.66 → 20.78ms**, layout passes **2,770 → 42**. An **80-page / 1,540-block** screenplay measured mean **243.26 → 58.63ms**, p95 **435.92 → 97.51ms**. These are historical fixture measurements, not a new 120-page benchmark or a multi-user load test.

**3 December studio verification:** 228 unit tests passed; 26 distinct scoped browser scenarios verified across runs, including focused reruns after two initial failures. Typecheck, lint and the final production build passed. Actual backend verification covered independent-session handoff, image storage, table save/reload and screenplay contact metadata using a disposable account. Actual PDFs and a grid PNG were inspected; the four-page table PDF retained all 133 non-header fixture markers exactly once, with deliberate repeated headers. This is scoped evidence, not a full browser-suite, physical-printer or independent security certification.

## What remains before launch

| Track | Remaining acceptance |
| --- | --- |
| **Release & reliability** | Exact deployed revision/configuration evidence, broader integrated save/project journeys and complete final regression |
| **Security** | Independent security/data-integrity review; real-session regression is one evidence layer, not an independent audit |
| **Editor** | Advanced table layouts, oversized-row pagination and the remaining approved advanced-screenplay scope |
| **Audio & language** | Additional sound profiles, human listening, physical Bengali IME and assistive-technology acceptance |
| **Performance & operations** | Fresh representative large-document benchmarks, bounded multi-user load testing, quota/capacity observations and release/recovery procedures |

**Progress, honestly:** 11 of 13 documented capability groups had a tested working baseline on 1 December (**84.6%**). The other two groups are **15.4% of that baseline count**. This is not an overall product-completion or launch-readiness percentage; partial extensions and manual release gates remain open.

100–200 or 1,000–3,000 concurrent users have **not** been load-certified. Per-account isolation, debounced writes and server rate limits help bound work, but provider capacity, payload size, request counts and latency must be measured before claiming a supported concurrency target. No paid infrastructure has been enabled automatically.

## Engineering foundations

React · Vite · TypeScript · TipTap / ProseMirror · Dexie / IndexedDB · Hono · Supabase Auth / PostgreSQL / private Storage · Upstash Redis · Vitest · Playwright · Web Audio · browser print/PDF

Local-first editing, explicit guest-copy consent, account-scoped recovery, free-tier-first operations and Bengali/English parity guide the implementation. The aim is a small, dependable writing product; Word/Docs parity, real-time collaboration and complete pre-launch certification are not claimed.

Everything needed for the current overview is above. Optional deeper reading: [workspace measurements](docs/milestones/2026-12-writing-viewport.md), [product & architecture study](docs/PDR_AND_ARCHITECTURE.md), [brand foundations](docs/BRAND_GUIDELINES.md).

<p align="center"><strong>নিজের শব্দের জন্য একটু জায়গা।</strong><br /><a href="https://likhoo-five.vercel.app/">Write with Likhoo →</a></p>
