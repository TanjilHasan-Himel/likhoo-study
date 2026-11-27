# Likhoo (লিখো) — Bilingual Local-First Writing & Screenplay Engineering Case Study

> **Public engineering study** documenting architecture, performance engineering, accessibility, security boundaries, and bilingual typography craft behind **Likhoo** — a privacy-first English and Bengali (`বাংলা`) creative writing and screenwriting workspace.  
> *Note: This showcase contains sanitized engineering documentation only. Application source code, environment configuration, and private workspace data remain in a separate private repository.*

---

## Core Engineering Principles

1. **Guest-First Open Writing, Opt-In Cloud Sync**
   - Distraction-free drafting (`Write Space`), quick capture (`Think Space`), bilingual typing practice (`Type Space`), hardware layout diagnostics (`Keyboard Lab`), local audio synthesis, themes, templates, and JSON/PDF/PNG backups work completely offline in guest mode with zero login barriers.
   - Cloud-synced studio spaces require explicit sign-in and keep guest drafts strictly isolated from account workspaces (`ownerId`-partitioned local IndexedDB storage + atomic session cleanup on account switch).

2. **Bilingual English + বাংলা Craft Without Compromise**
   - Equal typographic first-class support for Latin (`Newsreader`, `Courier Prime`) and Bengali (`Noto Serif Bengali`, `Tiro Bangla`, `Hind Siliguri`) scripts.
   - Grapheme-safe segmentation via Unicode `Intl.Segmenter` (`NFC` normalization) so Bengali conjuncts (*juktakkhor*) and vowel diacritics never split incorrectly during typing analysis, search, or multi-page pagination.
   - Native Bengali IME (`compositionstart` / `compositionend`) deduplication across audio triggers, autocomplete, and editor shortcuts (`Tab`, `Ctrl+F`, formatting commands).

3. **Zero-Server-Latency Audio & Client Analysis**
   - Procedural mechanical keystroke synthesis built directly on the **Web Audio API** (`Velvet ASMR`, `Soft Wood`, `Creamy Jade`, `Crisp Tactile`, `Silent Tactile`, `Marble Clack`, `Typewriter`, `Silent`), using multi-pass lowpass filtering, cosine attack/release envelopes, 8 non-repeating keystroke variations, and bounded concurrent voices.
   - Client-side bilingual vocabulary profiling, daily goals, streaks, and find/replace run locally with zero keystroke network calls.

---

## Key Technical Architecture Highlights

### 1. Non-Destructive Multi-Page Paper Pagination (A4 & US Letter)
Rather than splitting ProseMirror nodes physically across pages (which corrupts undo history, clipboard selection, and complex Bengali paragraphs), pagination uses a **non-destructive layout decoration solver**:
- Real browser `rAF` height measurement computes cumulative vertical fit inside A4 (`794×1123px`) or US Letter (`816×1056px`) printable heights.
- Semantic manual breaks (`Mod+Enter`) coexist cleanly with automatic page-break spacers, stacked paper sheets, continuous cross-page editing, and real `Page X of N` derivation.
- Binary search over Unicode grapheme clusters (`Intl.Segmenter`) splits long multi-line paragraphs deterministically across page boundaries without breaking Bengali ligatures.

### 2. Editor Performance Engineering Under Heavy Load (20k+ Words / 80+ Pages)
Profiling real production builds via Chrome DevTools Protocol against 20,000-word manuscripts and 80-page screenplays surfaced two structural bottlenecks that were systematically eliminated:
- **React Transaction Overhead:** Switched non-trivial TipTap editors from `shouldRerenderOnTransaction: true` to `false`, subscribing only shallow-compared UI state slices (`toolbarState`, `historyState`, `activeRole`) while debouncing full-AST snapshots (`>=250ms`) with a synchronous pre-save/pre-print flush.
- **Layout Thrashing During Pagination:** Eliminated interleaved DOM writes inside measurement loops by batching temporary spacer visibility resets before geometric reads and restoring once in `finally`, alongside `140ms` multi-page debouncing.
- **Asset Optimization:** Reduced brand wordmark assets (`~377 KB -> ~19 KB` WebP light/dark variants) and kept route bundles lazy-split cleanly under chunk budgets.

### 3. Semantic Screenwriting & Bidirectional Dialogue Tuning
- Keyboard-first screenplay authoring (`Scene Heading`, `Action`, `Character`, `Parenthetical`, `Dialogue`, `Transition`, `Shot`) supporting bilingual scripts.
- Context-aware **inline ghost completion** (`→` / `Tab`) and caret-anchored suggestion popups built with non-mutating ProseMirror decorations so IME composition is never interrupted.
- Dual-rail Inspector linking **Scenes**, **Locations**, **Cast** (including scene occurrence jump pills and bidirectional **Dialogue Tuner** editing), and **Structural Checks**, plus reversible two-step tag/suggestion removal (`Confirm` / `Cancel` / `Restore` / `Revert`).

### 4. Print & Save-as-PDF Fidelity (Light + Dark UI Isolation)
- Decoupled screen appearance (`Warm editorial` light & `Charcoal editorial` dark surfaces) from print media via dedicated `@media print` and `@page` sheet isolation.
- Enforced `#ffffff` paper background, `#000000` crisp ink (`#333333` muted parentheticals), `break-inside: avoid` / `break-after: avoid` orphan cue protection, vertical diacritic clearance for Bengali vowel marks, and minimal `@page` footer branding (`likhoo.` + page counter).

### 5. Local Durability, Recovery & Security Boundaries
- **Storage Architecture:** IndexedDB (Dexie) local draft store + coalesced mutation queue + revision conflict detection (preserving conflicting tab edits as separate projects rather than silently overwriting).
- **Backup Portability:** Client-side versioned JSON backup export/import validated strictly against allowed TipTap structures, prototype-pollution checks, and bounded document sizes; local Print CSS PDF and Canvas API Quote Card PNG / multi-page ZIP exports.
- **Serverless Security Model:** Strict server-side schema & TipTap AST depth/node validation, bearer session verification, PostgreSQL Row-Level Security (`SELECT`-only direct access + `SECURITY DEFINER` write RPCs), fail-closed distributed rate limiting, and explicit `ALLOWED_ORIGINS` + security headers.

---

## Verification Philosophy
Every engineering milestone is gated by:
- Static checks: zero-warning lint, strict TypeScript compilation, dependency vulnerability audit.
- Automated tests: deterministic unit/API suites (fake-indexeddb persistence, security boundaries, Unicode find/replace, pagination geometry, screenplay parsing) plus real-browser Chromium E2E regression tests covering offline editing, crash/conflict recovery, Bengali IME events, `360px` mobile zero-overflow, and Print/PDF visual verification.
