# Likhoo (লিখো) — Product Design & Requirements (PDR) & Technical Architecture Study

> **Live Showcase:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)  
> *Sanitized public product & engineering study. Production source code and environment credentials remain private.*

---

## 1. Problem Discovery & Stakeholder Analysis

### Core Writer Friction Observed
1. **Immediate Login Friction:** Creative writers opening a new drafting app leave when greeted by forced signup walls before typing a single word.
2. **Broken Bengali Unicode & IME Workflows:** Many web editors treat Latin ASCII assumptions as universal — breaking conjuncts (*juktakkhor*), triggering shortcuts mid-IME composition, or shipping fallback system fonts alongside serif English typography.
3. **Screenplay Paywalls & Visual Clutter:** Screenwriters need structured formatting (`Scene`, `Action`, `Character`, `Parenthetical`, `Dialogue`, `Transition`, `Shot`) and printable A4/Letter output without multi-row ribbons or SaaS bloat covering 40% of the screen.
4. **Silent Draft Loss & Print Contamination:** Reloads during network instability overwrite drafts silently, while Dark Mode UIs spill charcoal backgrounds or clip dialogue cues into exported PDFs.

### Stakeholder Goals
| Stakeholder | Core Objective | Architectural Guarantee |
|---|---|---|
| **Guest / Everyday Writer** | Start typing immediately with zero login friction | Open access to `Write Space`, `Think Space`, `Type Space`, `Keyboard Lab`, templates, audio packs, and local JSON/PDF/PNG backups |
| **Book & Long-Form Writer** | True paper geometry & reliable multi-chapter formatting | `Write Studio` with real A4 (`794×1123px`) / US Letter (`816×1056px`) measured pagination, margin ruler, H1–H3 outline, and `Ctrl+F` |
| **Bilingual Screenwriter** | Fast keyboard flow, reusable terms & clean script printing | `Script Studio` (`Ctrl+Alt+1..7`), inline ghost + caret suggestions, `297`-term SmartScript drawer, live `Dialogue Tuner`, isolated `@media print` |
| **Product Operator** | Free-first unit economics & strict privacy compliance | Client-side audio/scoring/indexing (`0` keystroke API calls), transactional Postgres RPCs, fail-closed Redis rate limiting |

---

## 2. Business Requirements Traceability (`BR-01` – `BR-07`)

| Requirement | User Need | Implemented Control & Verification Scope |
|---|---|---|
| **BR-01 Guest First** | Begin writing & practicing with zero account required | Open `#write`, `#think`, `#type`, `#keys`, `#templates`; studio routes show read-only sample previews with contextual OAuth entry |
| **BR-02 Draft Continuity** | Never silently lose edits on reload, crash, or tab conflict | Dexie IndexedDB local storage, coalesced mutation queue, revision conflict detection, separate conflict copy recovery, crash E2E tests |
| **BR-03 Paper Layout** | Predictable physical page fit rather than endless scrollboxes | Non-destructive ProseMirror decoration pagination solver, manual semantic `PageBreak`, real `Page X of N` derivation |
| **BR-04 Bilingual Parity** | Native English & বাংলা writing across typing, editing, and PDF | Unicode NFC normalization, `Intl.Segmenter` grapheme splitting, IME composition deduplication, bundled `Tiro Bangla`, `Hind Siliguri`, `Noto Serif Bengali` |
| **BR-05 Account Isolation** | Strict boundary between guest drafts and multiple accounts | `ownerId`-partitioned local IndexedDB keys, explicit pre-OAuth & pre-signout buffer flush, Postgres owner-only `SELECT` RLS + `SECURITY DEFINER` RPCs |
| **BR-06 Free-First Scale** | Prevent keystroke cost spikes & abuse on serverless APIs | Client-side Web Audio & vocabulary analysis, debounced snapshots, Zod AST validation, Upstash Redis sliding-window limiter (`429` / `503`) |
| **BR-07 Reversible Safety** | Undo accidental tag removals, replacements, or page breaks | One-click `Revert` strips, two-step `Confirm / Cancel` + `Restore` trays, atomic `Replace all`, isolated `PageBreak` undo groups |

---

## 3. Product Decisions & Trade-Offs

- **Local-First Before Cloud Dependency:** Users keep writing offline or during expired sessions; remote sync pauses cleanly without closing open studio workspaces.
- **Non-Destructive Pagination vs Node Splitting:** Physically slicing paragraphs across ProseMirror page nodes breaks cross-page selection, undo history, and Bengali ligatures. Keeping a single canonical document tree with `rAF`-measured decoration spacers preserves editing fidelity across 100+ page manuscripts.
- **Native Procedural Audio vs Audio Samples:** Synthesizing 7 mechanical & typewriter sound packs directly via Web Audio API oscillators/filters removes asset download latency and works offline from first paint.
- **Scope Discipline:** Film crew scheduling, stripboards, call sheets, budgeting, and hosted AI generation are explicitly deferred out of scope so core writing speed and reliability stay primary.

---

## 4. Product Analytics & Pilot Measurement Framework

No user writing content, keystrokes, or credentials are ever collected. Planned privacy-safe product telemetry focuses purely on aggregated lifecycle health:
- **Activation Rate:** Visitors saving a non-empty local draft / first-time visitors
- **Save Reliability:** Committed local writes / attempted saves (tracked alongside conflict/retry events)
- **Export Completion:** Completed JSON backups, Quote PNGs, and Print/PDF invocations without error
