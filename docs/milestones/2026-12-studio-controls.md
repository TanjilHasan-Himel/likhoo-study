# Studio project controls — December 2026

Likhoo's studio entry now gives writers a clearer starting point: choose a manuscript, create a project, or return to an original saved on the device.

## What changed

- A compact editorial heading and styled, keyboard-accessible project selector replace the oversized heading and default-looking controls.
- Create New Project is the main action. Rename and confirmed deletion sit in a project actions disclosure.
- A quiet status row separates synchronization state from the shared two-project allowance. A connection problem gives a useful next step without hiding local writing.
- Original manuscripts have a dedicated disclosure, clearly separated open-original and sync-copy actions, and explicit consent before a copy is uploaded.
- Light and dark layouts adapt to desktop, tablet and narrow phone widths. Project dialogs return keyboard focus to the initiating control or the project selector when that control is unavailable.
- A follow-up stability check caught repeated project-initialization renders in Write Studio. That loop is fixed, and the project-management browser regression now rejects unexpected console errors.

## Screenshots

These images show a local development build with a fictional manuscript and a deliberately simulated connection failure. They contain no account identity or private writing. They are not evidence of a production cloud release.

![Light studio entry with project controls, local-original actions and connection guidance](../../assets/screenshots/studio-project-controls-light.png)

![Dark studio entry with the same project and manuscript controls](../../assets/screenshots/studio-project-controls-dark.png)

## Verification and release status

This milestone is implemented and tested locally:

- Lint, strict TypeScript checking and the production build passed.
- All 160 unit tests across 44 files passed.
- All 7 scoped account/studio browser tests passed together in installed Chrome after the stability follow-up (2.2 minutes), including an assertion that project management emits no unexpected browser errors.
- Actual screenshots at 1440, 768 and 360 pixels were reviewed in light and dark themes. The layouts had no horizontal page overflow. Keyboard disclosure controls, dialog focus and returning to local originals were exercised.

This was a focused studio-controls regression run, not a fresh certification of every application feature or browser.

Browser integration uses explicit transport fixtures to exercise project creation, quota controls, rename/delete confirmation, conflicts, retry/reload, account isolation and local-manuscript copying. These checks do not certify live Supabase policies or cross-device production persistence.

Production cloud rollout still requires provider configuration, migration review and real-account acceptance. Physical Bengali OS IME and screen-reader testing are separate manual gates. No new paid service or application dependency was introduced.

The production implementation and its Git history remain private. This repository contains the product study and sanitized evidence only.

## Follow-up: printing the active local manuscript

A real browser regression reproduced a failure in the deployed frontend: a local original nested inside a project disclosure was hidden by print styles, leaving setup content in the PDF. Local originals now use the single primary writing canvas. Switching flushes pending edits, and native printing flushes the newest document snapshot. Account controls and setup states are excluded from manuscript output.

Local verification passed160 unit tests and11 related browser cases together. Prepared and native local-original PDFs each contain7 pages and all30 synthetic source markers exactly once. Four additional Courier/Noto/Tiro paper/font PDFs passed source-marker and raster-boundary checks; actual rendered pages were inspected.

The same portable regression failed on the old deployed frontend (one setup page, no manuscript) and passed after deployment (12.6 seconds). These tests exercise actual deployed frontend assets with fictional text and intercepted auth/API transports; they do not certify real Google sessions, backend writes or cross-device cloud persistence. Native OS printer-dialog and hardware-printer acceptance remain manual.
