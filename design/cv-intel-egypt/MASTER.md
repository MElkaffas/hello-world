# CV Intel Egypt — Design System (Master, corrected)

> المصدر: تشغيل UI/UX Pro Max v2.15.0 (`generator-raw/`) ثم تصحيحه يدويًا لواجهة عربية RTL
> وأداة بيانات تنظيمية تعمل محليًا (Electron 33 / Chromium 130، CSP يمنع الموارد الخارجية).
> كل انحراف عن مخرجات الأداة موثّق في القسم 7.

**Category:** Internal data / regulatory-intelligence tool · **Pattern:** App Shell (Sidebar + Filterable Tree/Table + Detail Panel)
**Style:** Minimalism / Swiss — calm, functional, high-contrast · **Dials:** Variance 3 · Motion 2 · Density 7

---

## 1. Color

| Role | Light | Dark | Token | Contrast (on panel) |
|---|---|---|---|---|
| Sidebar (brand navy) | `#14324F` | `#0B1016` | `--side` | side-text 8.9:1 |
| Sidebar text | `#C9D6E3` | `#B9C5D2` | `--side-text` | — |
| Background | `#F5F7FA` | `#10141A` | `--bg` | — |
| Panel / card | `#FFFFFF` | `#171D25` | `--panel` | — |
| Panel alt | `#F3F5F8` | `#1D242E` | `--panel2` | — |
| Text | `#1B2530` | `#E4E9F0` | `--text` | 15.5:1 |
| Muted text | `#5B6774` | `#9AA6B4` | `--muted` | 5.8:1 (AA) |
| Border | `#E3E8EE` | `#29323E` | `--line` | — |
| Accent / primary action | `#1C5FB8` | `#6AA8FF` | `--accent` | 6.2:1 (AA) |
| Accent tint | `#EDF3FB` | `#1B2A3D` | `--accent2` | — |
| OK / licensed | `#1A7F4E` | — | `--ok` | 5.0:1 |
| Danger / violation | `#B42318` | — | `--danger` | 6.6:1 |
| Warning bg / line | `#FFF8E6` / `#E3B341` | `#3A3218` / `#8A7426` | `--warn-bg` / `--warn-line` | — |

**Semantic rule (regulatory):** colour carries status only.
Green = licensed/verified · Amber = under review/warning · Red = not licensed/violation · **Unspecified = no colour** (muted text).
Amber is never used for buttons or branding.

## 2. Typography

- Stack: `"Segoe UI", "Noto Sans Arabic", "Noto Naskh Arabic", Tahoma, system-ui, sans-serif` (system fonts; Segoe UI has Arabic glyphs on Windows).
- Optional upgrade: **IBM Plex Sans Arabic** (OFL, Arabic + Latin in one family) — must be **bundled locally** (`@font-face` from app files); the app CSP blocks Google Fonts.
- Base 14px / line-height 1.6 (Arabic needs more leading than Latin). Scale: 11.5 · 12 · 13.5 · 14 · 15 · 20 · 22 (KPI).
- Weights: 400 body · 600 labels/names · 700 headings & KPI values.
- Mixed AR/EN text: `unicode-bidi: plaintext` on text blocks; `dir="auto"` / `<bdi>` for names, VINs, IMEI/IMSI.

## 3. Spacing & shape

4-pt scale: `4 · 8 · 12 · 16 · 24 · 32`. Row padding 8×12. Card padding 12×14. Radius 8 (cards), 6 (inputs, nav), 4 (badges). No shadows on cards (borders only).

## 4. Layout rules

1. **Sidebar:** ≤ 6 labelled groups; no emoji; text-only items; active item = tint + inline-start bar.
   Groups: نظرة عامة · السوق · الاتصال والتقنية · التنظيم والأسطول · المعرفة · الأدوات.
2. **Tree/table rows:** one line; name (600) → secondary name (muted, truncates) → status badge → count.
   Row actions hidden until hover / keyboard focus / selection (always visible on touch).
3. **Detail panel:** 280px while empty, 320–430px when a record is selected.
4. **Dashboard:** max 4–6 primary KPIs in row 1; secondary counts go to a compact row or the relevant page.
5. All direction-sensitive styling uses logical properties (`inline-start`, `inset-inline-*`) or `[dir=rtl]` overrides.

## 5. Components

- **Button primary:** `--accent` bg, white text, radius 6, padding 6×14, weight 600. No hover lift.
- **Button ghost:** transparent, `--text`; hover `--panel2`.
- **Badge:** radius 4, 11.5px, tinted bg + darker text of the same hue (not solid fills).
- **Input:** `--panel` bg, 1px `--line`, radius 6, padding 6×10; focus 2px `--accent` outline.
- **Global search:** `--panel2` bg, borderless; on focus becomes `--panel` + accent border.

## 6. Motion & accessibility

- Transitions 150ms colour/opacity only; no transforms on data rows/cards; no scroll-reveal.
- Respect `prefers-reduced-motion`.
- Text contrast ≥ 4.5:1 (WCAG 2.2 SC 1.4.3); visible focus (SC 2.4.7); DOM order = visual order (SC 2.4.3 — the theme does **not** reorder nav items for this reason).
- Icons, when reintroduced: one SVG set (Lucide), 16px, `currentColor` — not emoji.

## 7. Corrections to the generator output (`generator-raw/`)

| Generator said | Problem | Decision |
|---|---|---|
| Fonts Fira Code + Fira Sans | No Arabic glyphs; external Google Fonts blocked by app CSP; offline app | System Arabic-capable stack; optional local IBM Plex Sans Arabic |
| Primary `#1E40AF`, CTA amber `#D97706` with black text | Conflicts with existing navy brand and with amber = warning semantics | Keep navy `#14324F`; accent `#1C5FB8`; amber reserved for warnings |
| Foreground `#1E3A8A` (blue text) | Blue body text weakens hierarchy vs. links | Neutral slate `#1B2530` |
| Density 7 → spacing unchanged (default 4…64 scale) | Dial had no effect in v2.15.0 | Tighter 4…32 scale defined manually |
| Card hover lift + `cursor:pointer` on all cards | Implies every card is clickable; motion on data | Only `.stat.click` is interactive |
| GSAP scroll-reveal | Inappropriate for an internal data tool; adds a dependency | Removed |
| Preview labels in English despite `--lang ar` | Tool limitation | Ignore preview as a visual reference for Arabic |
