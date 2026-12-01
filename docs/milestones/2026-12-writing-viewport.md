# Restoring the writing viewport

1 December 2026. A focused workspace correction for Likhoo's bilingual writing and screenplay studios.

Compact controls had reduced the space available for the manuscript. At 1366×768, the screenplay canvas occupied only 338 pixels (44% of the application height); the long-form studio still scrolled as an entire page. The correction gives both studios a full-height flexible shell. Physical paper dimensions, manuscript fonts and document zoom are preserved.

Project selection, creation, recovery, references, quota and synchronization share a compact header. A version conflict is represented once, with access to a comparison dialog and protected recovery copies. Document properties and references stay contextual. Menus and formatting controls remain reachable while the manuscript scrolls; the Navigator scrolls independently and can collapse. Page settings, zoom, statistics and save details share compact bottom controls. Focus mode hides surrounding chrome and returns keyboard focus when it closes.

## Measured production-build result

| Browser viewport | Script Studio canvas | Write Studio canvas |
| --- | ---: | ---: |
| 1366×768 | 614px · 79.9% | 605px · 78.8% |
| 1920×1080 | 926px · 85.7% | 917px · 84.9% |

These are the actual scrollable manuscript viewports at normal browser zoom, rather than document height or a shrunken page. Tablet and phone layouts were also exercised in light and dark appearances. On phones, additional control rows remain available; desktop percentages are not claimed for phones.

![Write Studio in the light appearance, with a full-height manuscript and compact controls](../../assets/screenshots/studio-writing-viewport-light.png)

![Script Studio in the dark appearance, with its independently scrolling Navigator](../../assets/screenshots/studio-writing-viewport-dark.png)

The screenshots contain fictional fixture text and an invalid test email, with no private account or manuscript data. They show a local production build and do not certify the deployed website or live provider operations.

## Verification boundaries

Strict TypeScript checking, lint and a production build passed, as did all 202 unit tests. Thirty-five distinct scoped browser cases passed across runs, including viewport measurements, actual appearance switching, manuscript scrolling, sidebar collapse, focus return, version review, save/reload and related editor workflows. This is not a fresh whole-application browser certification. An initial duplicate-notice expectation and a real save-popover overflow were corrected and retested. The final production-build viewport pair passed together, including both footer popovers and a 45-scene independent Navigator.

Twenty actual PDF files (120 pages) passed the relevant content/boundary checks. Selected multi-page contacts, Bengali and English character/dialogue pages in three fonts, and a long-form inline-image page were visually inspected. Native and prepared screenplay PDF regressions retain character grouping, parentheticals, continuation markers and Bengali action alignment. These are Chromium print/PDF checks, not certification of a physical printer or the operating system's print dialog.

The change adds no application dependency and makes no backend, authentication, persistence or pagination-engine change. Real operating-system IME, assistive-technology and hardware-printer acceptance, broader browser certification and independent release review remain separate gates. General-document tables and the advanced screenwriting roadmap are not claimed complete. The public study contains no application source, private Git history, internal handoff or credentials.
