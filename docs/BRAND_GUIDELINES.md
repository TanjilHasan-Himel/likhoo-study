# Likhoo (লিখো) — Brand Identity & Design System Guidelines

> **Live Application:** [https://likhoo-five.vercel.app](https://likhoo-five.vercel.app/)  
> **Palette System:** [design-tokens.json](../assets/brand/design-tokens.json)

![Likhoo Brand Palette Plate](../assets/banners/likhoo-brand-plate-1200x630.png)

---

## 1. Brand Essence & Voice

- **Purpose:** Give bilingual English and Bengali writers a calm, reliable workspace where drafting starts immediately without cognitive noise, while studio craft remains discoverable when needed.
- **Tone of Voice:** Unhurried, grounded, practical, and honest. Never exaggerate capabilities, hide failure states, or flood the canvas with promotional widgets.
- **Bilingual Parity:** Bengali (`লিখো`) and English share identical status — Bengali is never a second-class translation layer bolted onto Latin assumptions.

---

## 2. Logo & Wordmark Usage

| Variant | Usage Context | Asset |
|---|---|---|
| **Primary Dark Ink Wordmark** | Light surfaces (`Warm Editorial` `#fbfaf7` / `#f3f1ec`) | [logo-light.png](../assets/brand/logo-light.png) |
| **Sand / Ivory Wordmark** | Dark surfaces (`Charcoal Editorial` `#141311` / `#1a1815`) | [logo-dark.png](../assets/brand/logo-dark.png) |

### Clear Space & Integrity Rules
- Maintain at least `0.5x` wordmark cap-height clear space around the calligraphy emblem on all sides.
- Keep desktop sidebar wordmark max-height at `54px` (`38px` mobile header, `28px` collapsed icon mode).
- Never stretch, skew, outline with drop-shadows, or place dark-ink wordmarks onto charcoal backgrounds.

---

## 3. Three-Layer Token Palette (Light & Dark + Print Isolation)

### Light Theme — **Warm Editorial**
| Token | Hex | Role |
|---|---|---|
| `--ground` | `#fbfaf7` | Primary paper workspace ground |
| `--rail` | `#f3f1ec` | Sidebar & inspector rails |
| `--surface` | `#f0eee8` | Active tabs, hover surfaces |
| `--raised` | `#fffefa` | Dialogs, popovers, paper sheets |
| `--ink` | `#282b28` | Primary high-contrast body ink |
| `--muted` | `#676d66` | Secondary metadata & labels |
| `--accent` | `#526e5c` | Sage primary accent & save active dot |
| `--focus` | `#315d43` | Accessible keyboard focus outline |

### Dark Theme — **Charcoal Editorial**
| Token | Hex | Role |
|---|---|---|
| `--ground` | `#141311` | Low-glare warm charcoal backdrop |
| `--rail` | `#1a1815` | Sidebar & inspector drawers |
| `--raised` | `#201d19` | Elevated controls & dialogs |
| `--ink` | `#efeae0` | Warm ivory text (`>=12:1` contrast) |
| `--accent` | `#d8c29d` | Sand gold screenplay accents & active rails |

### Print Media Override (`@media print`)
- Regardless of whether the writer works in Light or Dark mode on screen, PDF/Print output **always enforces `#ffffff` crisp white paper and `#000000` ink (`#333333` parentheticals)** so physical and PDF manuscripts never bleed dark themes.

---

## 4. Bilingual Typography Scale

| Family | Script Coverage | Purpose |
|---|---|---|
| `Newsreader Variable` | Latin serif | Literary prose, headings, editorial context |
| `Tiro Bangla` | Bengali book serif | Long-form Bengali manuscripts (`Write Space` / `Write Studio`) |
| `Hind Siliguri` | Clean Bengali + Latin sans | Structured notes, clean sans reading option |
| `Courier Prime` | Latin monospace | US Letter screenplay layout metrics (`12pt`, `1.25` line height) |
| `Noto Serif Bengali` | Bengali serif | UI accents & Bengali screenplay profile (`12pt`, `1.75` print clearance) |
