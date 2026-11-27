# Likhoo (লিখো) — PDR, Architecture, Security & Analytics Reference

> **Live Showcase:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)  
> *Sanitized public product & architecture study. Exact internal operational thresholds, business pricing models, and private credentials are intentionally excluded.*

---

## 1. Stakeholder Goals & Business Requirements (`BR-01` – `BR-07`)

| Requirement | User Goal | Architectural Principle |
|---|---|---|
| **BR-01 Guest First** | Begin writing & practicing with zero signup wall | Open access to `#write`, `#think`, `#type`, `#keys`, `#templates`; studio routes render read-only previews behind contextual OAuth |
| **BR-02 Draft Continuity** | Protect edits across reloads, crashes, and multi-tab edits | IndexedDB persistence, coalesced mutation queue, optimistic revision comparison, recoverable conflict copies |
| **BR-03 Paper Geometry** | Reliable page fit instead of arbitrary scrollboxes | Non-destructive ProseMirror decoration layout solver for `A4` & `US Letter`, manual `PageBreak`, derived `Page X of N` |
| **BR-04 Bilingual Parity** | First-class English & বাংলা editing and printing | Unicode `NFC` normalization, `Intl.Segmenter` grapheme math, IME composition deduplication, self-hosted bilingual fonts |
| **BR-05 Account Isolation** | Strict isolation between guest drafts and accounts | `ownerId`-partitioned local IndexedDB keys, pre-OAuth/logout flushes, owner-scoped RLS `SELECT` + server-enforced RPC writes |
| **BR-06 Free-First Cost Control** | Prevent keystroke traffic & burst abuse | Client-side audio/scoring/indexing (`0` keystroke API calls), debounced snapshots, endpoint throttling + entitlement checks |
| **BR-07 Reversible Safety** | Safe recovery from accidental deletions or edits | Two-step removal confirmation + restore trays, one-click `Revert` strips, atomic `Replace all`, isolated `PageBreak` undo |

---

## 2. System Flow Architecture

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
    Flush --> Sec[Strict Origin CORS + Security Headers]
    Sec --> Bearer[Bearer Token Verification + Schema Validation]
    Bearer --> Redis[Upstash Redis Sliding-Window Limiter]
    Redis -->|Allowed| RPC[PostgreSQL Transactional RPC + Advisory Lock]
    Redis -->|Throttled 429 / Fail-Closed 503| Fallback[Local IndexedDB Editing Preserved]
    RPC -->|Revision Match| Committed[(Versioned Commit)]
    RPC -->|Revision Mismatch| ConflictCopy[Create Recoverable Conflict Project Copy]
```

---

## 3. End-to-End Data Flow (`0` Keystroke API Calls)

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
    Queue -.->|Batch Sync When Online| Hono[Serverless API Handler]
    Hono -->|Recursive AST Validation| Upstash[Upstash Redis Check]
    Upstash -->|Pass| Postgres[(Versioned Documents & Snapshots)]
```

---

## 4. Logical Entity-Relationship (ER) Model

```mermaid
erDiagram
    PLANS ||--o{ PROFILES : configures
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
        text preferred_language
    }
    PROJECTS {
        uuid id PK
        uuid owner_id PK
        text title
        text kind
        text language
    }
    DOCUMENTS {
        uuid id PK
        uuid owner_id PK
        uuid project_id FK
        jsonb content
        int revision
        int word_count
    }
    DOCUMENT_VERSIONS {
        uuid id PK
        uuid document_id FK
        int revision
    }
    SYNC_MUTATIONS {
        uuid owner_id PK
        uuid mutation_id PK
        text request_hash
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

## 5. Upstash Redis & Security Architecture (Pattern Summary)

- **Distributed Rate Limiting (Fail-Closed):** Serverless API endpoints apply sliding-window throttling partitioned by verified user ID (or client IP fallback), returning `429 Retry-After` on bursts and failing closed (`503`) if the rate-limit store is unreachable — while client IndexedDB persistence keeps drafting online or offline without data loss. Exact operational thresholds remain private.
- **Database Access Control:** Owner-only `SELECT` RLS policies combined with revoked direct client table writes ensure every mutation runs through advisory-locked `SECURITY DEFINER` stored procedures with atomic entitlement checks and optimistic revision compare-and-swap.
- **Payload & Bundle Safety:** Strict `ALLOWED_ORIGINS` CORS allowlist, security response headers (`X-Frame-Options: DENY`, `nosniff`, `Cache-Control: no-store`), recursive AST depth/schema validation, hostile HTML/SVG inline-image paste sanitization, and zero server secrets in Vite client bundles.

---

## 6. Product & Client-Side Analytics Architecture

1. **Privacy-By-Design Rule:** Never log or transmit manuscript prose, screenplay lines, pasted text, keystroke streams, passwords, or auth tokens.
2. **Active Client Telemetry (Zero Server Calls):** Vocabulary diversity score, unique word counter, 30-day calendar writing streak, daily goal tracking, `Intl.Segmenter` Type Space WPM/accuracy history, and screenplay scene/character dialogue metrics.
3. **Pilot Product Health Framework (Deferred Until Pilot Stage):** Aggregated privacy-safe metrics (`Activation`, `Time to First Saved Draft`, `Day-7 Return`, `Save Reliability`, `Export Completion`, `Studio Sign-In Conversion`) with third-party analytics SDKs intentionally deferred during foundation builds.
