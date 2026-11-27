# Likhoo (লিখো) — PDR, Security, System Flow, ER, Dataflow & Analytics Study

> **Live Showcase:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)  
> *Sanitized public product & technical architecture study. Production source code and environment credentials remain private.*

---

## 1. Problem Discovery & Stakeholder Analysis (PDR)

### Core Writer Friction Observed
1. **Immediate Login Friction:** Creative writers leave when forced through OAuth gates before typing a single word.
2. **Broken Bengali Unicode & IME Workflows:** Many editors enforce Latin ASCII assumptions — breaking conjuncts (*juktakkhor*), firing shortcuts mid-IME composition, or pairing mismatched system fallbacks beside crisp English typography.
3. **Screenplay Paywalls & Visual Clutter:** Screenwriters need structured formatting (`Scene`, `Action`, `Character`, `Parenthetical`, `Dialogue`, `Transition`, `Shot`) and printable A4/Letter output without multi-row SaaS ribbons obscuring the canvas.
4. **Silent Draft Loss & Print Contamination:** Reloads during network failures silently overwrite drafts, while Dark Mode UI themes bleed black backgrounds or sliced dialogue cues into PDFs.

### Stakeholder Alignment
| Stakeholder | Objective | Architectural Guarantee |
|---|---|---|
| **Guest / Everyday Writer** | Start typing immediately with zero account barrier | Open access to `Write Space`, `Think Space`, `Type Space`, `Keyboard Lab`, templates, sound packs, and local JSON/PDF/PNG backups |
| **Book & Long-Form Writer** | True paper geometry & reliable multi-chapter formatting | `Write Studio` with real A4 (`794×1123px`) / US Letter (`816×1056px`) measured pagination, margin ruler, H1–H3 outline, and `Ctrl+F` |
| **Bilingual Screenwriter** | Fast keyboard transitions, reusable terms & clean PDFs | `Script Studio` (`Ctrl+Alt+1..7`), inline ghost + caret suggestions, `297`-term SmartScript drawer, live `Dialogue Tuner`, isolated `@media print` |
| **Product Operator** | Free-first sustainability & strict privacy boundaries | Client-side audio/scoring/indexing (`0` keystroke API calls), transactional Postgres RPCs, fail-closed Redis rate limiting |

---

## 2. Business Requirements Traceability (`BR-01` – `BR-07`)

| Requirement | User Need | Implemented Architecture & Verification Scope |
|---|---|---|
| **BR-01 Guest First** | Begin writing & practicing with zero account required | Open `#write`, `#think`, `#type`, `#keys`, `#templates`; studio routes render calm read-only previews behind contextual OAuth |
| **BR-02 Draft Continuity** | Never lose edits silently on reload, crash, or tab conflict | Dexie IndexedDB local storage, coalesced mutation queue, revision conflict detection, separate conflict copy recovery, crash E2E tests |
| **BR-03 Paper Layout** | Predictable physical page fit rather than endless scrollboxes | Non-destructive ProseMirror decoration pagination solver, manual semantic `PageBreak`, real `Page X of N` derivation |
| **BR-04 Bilingual Parity** | Native English & বাংলা writing across typing, editing, and PDF | Unicode NFC normalization, `Intl.Segmenter` grapheme splitting, IME composition deduplication, bundled `Tiro Bangla`, `Hind Siliguri`, `Noto Serif Bengali` |
| **BR-05 Account Isolation** | Strict boundary between guest drafts and signed-in accounts | `ownerId`-partitioned local IndexedDB keys, explicit pre-OAuth/logout flush, Postgres owner-only `SELECT` RLS + `SECURITY DEFINER` RPCs |
| **BR-06 Free-First Scale** | Prevent keystroke cost spikes & abuse on serverless APIs | Client-side Web Audio & vocabulary analysis, debounced snapshots, Zod AST checks, Upstash Redis sliding-window limiter (`429` / `503`) |
| **BR-07 Reversible Safety** | Undo accidental tag removals, replacements, or page breaks | One-click `Revert` strips, two-step `Confirm / Cancel` + `Restore` trays, atomic `Replace all`, isolated `PageBreak` undo groups |

---

## 3. System Flow Architecture

```mermaid
flowchart TD
    Visitor([Writer Opens Likhoo]) --> Route{Route Surface}
    Route -->|#write #think #type #keys #templates| Guest[Guest Workspace - Zero Login Gate]
    Route -->|#studio #script| AuthCheck{Authenticated Session?}

    Guest --> LocalIDB[(Dexie / IndexedDB - guest partition)]
    Guest --> LocalTools[Web Audio DSP + NLP Scoring + Print/JSON/PNG]

    AuthCheck -->|No| Preview[Read-Only Studio Preview + Contextual Sign-In]
    AuthCheck -->|Yes| Studio[Write Studio / Script Studio - account partition]

    Studio --> Debounce[250ms Snapshot + Coalesced Mutation Queue]
    Debounce --> Flush[Background Sync Request]
    Flush --> CORS[Hono Security & Strict CORS Allowlist]
    CORS --> Bearer[Supabase JWT Verification]
    Bearer --> Redis[Upstash Redis Sliding-Window Limiter]
    Redis -->|Allowed| RPC[PostgreSQL SECURITY DEFINER RPC + Advisory Lock]
    Redis -->|Exceeded / Down| Fallback[429 Retry-After / 503 Fail-Closed - Local Editing Preserved]
    RPC -->|Revision Match| Committed[(PostgreSQL Versioned Commit)]
    RPC -->|Revision Mismatch| ConflictCopy[Create Recoverable Conflict Project Copy]
```

---

## 4. End-to-End Data Flow (Zero Keystroke API Calls)

```mermaid
flowchart LR
    Key([User Keystroke]) --> IME{IME Composing?}
    IME -->|Yes| ProseMirror[TipTap Editor Buffer Only]
    IME -->|No| AudioDSP[Web Audio ASMR Synth - 0 Network]
    IME -->|No| ProseMirror

    ProseMirror -->|Immediate UI Slice| Toolbar[Shallow Toolbar State - No Full AST Re-render]
    ProseMirror -->|140ms Debounced rAF| PageEngine[Batch Spacer Hide -> Height Read -> Break Spacers]
    ProseMirror -->|250ms Debounce| Snapshot[Extract Document AST + Local Vocabulary Points]

    Snapshot --> LocalSave[(Dexie IndexedDB Atomic Put)]
    LocalSave --> Queue[(Pending Sync Mutations Store)]
    Queue -.->|Batch Sync When Online| Hono[Hono Serverless Handler]
    Hono -->|Zod AST + Depth Validation| Upstash[Upstash Redis Check]
    Upstash -->|Pass| Postgres[(PostgreSQL Documents + Document Versions)]
```

---

## 5. Entity-Relationship (ER) Model

```mermaid
erDiagram
    PLANS ||--o{ PROFILES : governs_quota
    PROFILES ||--o{ PROJECTS : owns
    PROFILES ||--o{ DAILY_ACTIVITIES : tracks_streak
    PROFILES ||--|| PREFERENCES : configures
    PROJECTS ||--o{ DOCUMENTS : contains
    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : snapshots
    PROFILES ||--o{ SYNC_MUTATIONS : deduplicates

    PLANS {
        text id PK
        int active_project_limit
    }
    PROFILES {
        uuid id PK
        text plan_id FK
        text display_name
        text pen_name
        text bio
        text avatar_url
        text preferred_language
        text timezone
    }
    PROJECTS {
        uuid id PK
        uuid owner_id PK
        text title
        text kind
        text language
        timestamptz archived_at
        timestamptz deleted_at
    }
    DOCUMENTS {
        uuid id PK
        uuid owner_id PK
        uuid project_id FK
        jsonb content
        text language
        int revision
        int word_count
    }
    DOCUMENT_VERSIONS {
        uuid id PK
        uuid owner_id
        uuid document_id FK
        int revision
        jsonb snapshot
    }
    SYNC_MUTATIONS {
        uuid owner_id PK
        uuid mutation_id PK
        uuid document_id
        text request_hash
        jsonb result
        timestamptz expires_at
    }
    DAILY_ACTIVITIES {
        uuid owner_id PK
        date local_date PK
        int goal
        int words
        boolean qualified
    }
    PREFERENCES {
        uuid owner_id PK
        jsonb settings
    }
```

---

## 6. Upstash Redis & Defense-in-Depth Security Architecture

### Why Upstash Redis + Fail-Closed Policy?
Serverless APIs scale quickly and are vulnerable to burst abuse or accidental retry loops. Likhoo separates **ephemeral rate throttling** (Upstash Redis) from **authoritative data/quota truth** (PostgreSQL transactional RPCs):
- **Sliding-Window Per-User & Per-IP Throttles (`60s` window):**
  - `projects:create`: `5 req / 60s`
  - `projects:patch` / `account:patch`: `15 req / 60s`
  - `projects:delete` / `activity:complete`: `10 req / 60s`
  - `documents:put`: `30 req / 60s`
  - `projects:list` / `documents:get` / `account:get`: `60 req / 60s`
  - `health`: `120 req / 60s`
- **429 + Retry-After:** Exceeded windows return `429 RATE_LIMITED` with explicit `Retry-After` and `X-RateLimit-*` headers.
- **503 Fail-Closed Protection:** If Redis is unreachable on protected mutation/read routes, handlers fail closed with `503 RATE_LIMITER_UNAVAILABLE` rather than leaving APIs unprotected — **while client-side IndexedDB editing continues uninterrupted**.

### Multi-Layer Security Boundaries
| Layer | Enforcement Mechanism |
|---|---|
| **Transport & CORS** | Strict `ALLOWED_ORIGINS` allowlist (rejects unknown preflight origins with `403 CORS_FORBIDDEN`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `Referrer-Policy` |
| **Auth & Isolation** | Supabase Bearer JWT verified server-side; client IndexedDB strictly partitioned by `ownerId` (`guest` vs `account:<id>`); guest drafts never auto-uploaded without consent |
| **Input & Content Safety** | Strict Zod recursive TipTap AST & depth checks (`413` payload bounds), hostile HTML/SVG inline-image rejection on paste, `https://` enforcement on avatar URLs, formula-safe export formatting |
| **Database Integrity** | Owner-only `SELECT` Row-Level Security policies; direct client writes revoked; mutations flow strictly through advisory-locked `SECURITY DEFINER` RPCs enforcing atomic project quotas (`2` active free projects baseline) and optimistic revision checks |
| **Zero Secret Exposure** | Service-role / Redis tokens never enter client bundles; runtime guard explicitly rejects server-secret keys if misconfigured under client env prefixes |

---

## 7. Engineering Side vs Product Side vs Analytics Side

### A. Engineering Side (Already Built & Verified)
- Grapheme-safe pagination solver, Bengali diacritic print isolation, Web Audio ASMR synthesizer, offline `297`-term SmartScript catalog, multi-tab revision conflict copies, strict TypeScript/Hono/Postgres RPC + Upstash Redis backend, `30` Vitest suites (`90/90` tests), and `37/37` real-browser Chromium E2E tests.

### B. Product Side (Discovery & Roadmap Discipline)
- Free-first model protecting open guest access (`Write Space`, `Type Space`, `Keyboard Lab`, `Think Space`), clear visual calm (`Warm Editorial` & `Charcoal Editorial`), two-step reversible UX (`Confirm`/`Cancel`/`Restore`/`Revert`), and strict scope boundaries (screenplay craft prioritized over film budgeting/ERP bloat).

### C. Product & Client-Side Analytics Side
1. **Privacy-by-Design Telemetry Rule:** Never log prose text, screenplay content, pasted text, keystroke streams, passwords, or tokens. Third-party tracking SDKs (e.g. PostHog) are intentionally deferred until pilot stage.
2. **Client-Side Writer Analytics (Active Today — Zero Server Cost):**
   - **Vocabulary Diversity Score & Unique Word Count** (EN + বাংলা live feedback)
   - **Daily Goal & 30-Day Writing Streak** (`250`/`500` words, calendar-date local qualification)
   - **Type Space Precision Telemetry** (`Intl.Segmenter` NFC grapheme WPM, accuracy %, session history)
   - **Screenplay Structural Metrics** (scene counts, character appearance pills, per-character dialogue counts, orphan cue checks)
3. **Product Funnel & Reliability Framework (Defined for Consent-Aware Pilot):**
   - **Activation:** Eligible first-time visitors saving >=1 non-empty local draft / total first-time visitors
   - **Time to First Saved Draft:** Median elapsed time from landing to first committed local draft save
   - **Day-7 Return:** Activated writers returning on day 7 / activated cohort
   - **Save Reliability:** Committed local writes / total attempted saves (tracking conflicts & retries separately)
   - **Export Completion:** Successful JSON backups, Quote PNGs, ZIP bundles & Print/PDF invocations / eligible attempts
   - **Studio Sign-In Conversion:** Successful authenticated studio entries / contextual sign-in dialog triggers
