# Design System Inspired by NPCI — Brand Reference

> **India's national payments rails — institutional calm, ledger-clear.**
> Category: Financial Infrastructure & Payments · Surface: web

This is the **hand-authored deep reference** for the system. It carries everything the
design-system registry schema cannot hold: the full 23-colour ramp, the type scale, component
specs, measured accessibility data, and provenance.

**File roles — read this first:**

| File | Authored or generated? | Holds |
| --- | --- | --- |
| `BRAND.md` (this file) | **Hand-authored — safe** | Full palette, type scale, components, accessibility, provenance |
| `brand.json` | Hand-authored, then **normalized by `od brand finalize`** | The 7 canonical colour roles + `seed` engine overrides |
| `DESIGN.md` | **Generated** from `brand.json` on every finalize | Canonical roles, typography, voice, imagery, 19 posture rules |
| `guide.md` | **Generated** | Short brand summary |
| `system/**` | **Generated** from `brand.json.seed` | Tokens, CSS variables, antd theme, kits, artifacts |
| `context/input-DESIGN.md` | Source capture (verbatim, 449 lines) | The original pasted specification |

Because `od brand finalize` regenerates `DESIGN.md`, `guide.md` and all of `system/`, **only edit
`brand.json` and this file.** Anything written directly into a generated file is lost on the next
finalize.

---

## 1. The system in one paragraph

The inverse of a consumer marketplace. No photography doing emotional work, no illustration, no
scrim, no mood. The interface is a settlement ledger that learned typography — pale canvases,
hairline dividers, and an indigo so deep it reads as institutional before it reads as a brand
colour. What a person is looking at, almost always, is **a number and a status**, and everything
exists to make those two unambiguous within two seconds, in sunlight, on a ₹6,000 Android phone.
The identity comes from a single geometric gesture: the **80° forward tilt** of the "Always
Forward" lockup, rendered as `skewX(-10deg)` and permitted **once per viewport**. Everything else
is strictly orthogonal — in a product where a mis-read screen costs someone money, a second angle
is noise.

---

## 2. Full colour system

The registry carries seven canonical roles. The system actually runs on **24 named colours**.

**Three of them are official brand values**, supplied by the brand owner with RGB and CMYK builds:

| Identity | Hex | RGB | CMYK |
| --- | --- | --- | --- |
| Persian Blue *(primary)* | `#242D7A` | 36, 45, 122 | 71, 63, 0, 52 |
| Clementine Orange *(accent)* | `#EF7102` | 239, 113, 2 | 0, 53, 99, 6 |
| Australia Green *(accent)* | `#018136` | 1, 129, 54 | 99, 0, 58, 49 |

All three verify internally — each hex decodes to its stated RGB, and each CMYK build reconverts to
within one unit. **These supersede the eye-matched values in the source specification** and close
its largest declared gap (see §9). Everything else in the palette is derived from them in OKLch by
holding hue and moving lightness/chroma, or is a neutral carried over unchanged.

### Indigo ramp — action and structure

| Name | Hex | Var | Role |
| --- | --- | --- | --- |
| Persian Blue | `#242D7A` | `--blue-700` | **The single action colour.** Primary buttons, links, active tab rule, focus rings, selected states — and nothing else |
| Deep Indigo | `#1A2067` | `--blue-800` | Primary button hover |
| Midnight Indigo | `#0F1448` | `--blue-900` | Pressed state, dark console surfaces, and the base hue of every shadow |
| Lift Indigo | `#333FA0` | `--blue-600` | Secondary emphasis, chart series two *(registry `accent-secondary`)* |
| Signal Indigo | `#7286DF` | `--blue-400` | **CORRECTED.** Action colour on Ink / Midnight canvases |
| Wash Indigo | `#DEE5FC` | `--blue-100` | Informational alert fill, selected table rows, review/reversed badges |
| Breath Indigo | `#F0F3FD` | `--blue-50` | Hover tint on light surfaces |

### Tricolour — state only, never decoration

Clementine Orange and Australia Green are the brand's two official accents, carried in from the
national flag's saffron and green through the logo's chevron mark. In the interface they are
**state, not decoration**: orange means pending, green means settled. Neither is ever used to make
a screen look livelier, and they are never placed adjacent outside the forward mark.

| Name | Hex | Var | Role |
| --- | --- | --- | --- |
| Clementine Orange | `#EF7102` | `--orange-500` | Pending indicators, warning borders, in-flight progress |
| Deep Clementine | `#A24200` | `--orange-700` | **CORRECTED.** Text on Clementine Tint |
| Clementine Tint | `#FDE7DA` | `--orange-100` | Warning and pending backgrounds |
| Australia Green | `#018136` | `--green-500` | Settlement complete, success, toggle-on |
| Deep Green | `#1A7034` | `--green-700` | Text on Green Tint, and credit amounts |
| Green Tint | `#DFF2E1` | `--green-100` | Success backgrounds |

### Surface, neutral and semantic

| Name | Hex | Var | Role |
| --- | --- | --- | --- |
| Canvas | `#F4F6FA` | `--ink-50` | Page background — a half-step below cards, so white cards read raised without a shadow |
| Surface White | `#FFFFFF` | `--white` | Every card, panel, table and modal fill |
| Hairline | `#E6EAF2` | `--ink-100` | The workhorse 1px border |
| Mist | `#C9CFDE` | `--ink-200` | Input borders — one step stronger than Hairline |
| Ink | `#0E1330` | `--ink-900` | Near-black tinted blue. ~85% of all text. **Never true `#000000`** |
| Graphite | `#2C3352` | `--ink-700` | Emphasised secondary copy, alert body, expired badge |
| Slate | `#5A6480` | `--ink-500` | Secondary labels, table headers, paise, timestamps. **The lightest text colour permitted** |
| Fog | `#9AA2B8` | `--ink-300` | Placeholders and disabled text **only** |
| Alert Red | `#D0342C` | `--error-500` | Failed transactions, destructive actions, danger fill |
| Deep Red | `#B82A23` | `--error-700` | **ADDED.** Text on Alert Tint |
| Alert Tint | `#FBE4E2` | `--error-100` | Error backgrounds |

### Gradient system

**There is none.** The brand's only two-colour moment is the orange→green chevron, and it is a
hard split, not a blend. Gradient fills, gradient text and gradient backgrounds are all out of the
system. If a surface needs to feel raised, use elevation; if it needs to feel branded, use the
forward rule.

---

## 3. Typography

**Brand-of-record face: Helvetica Neue** (licensed; documents Thin, Light, Regular, Medium, Bold).
It is absent from Android and most Linux, so the chain degrades to Roboto and Arial, which share
metrics closely enough that layouts hold without reflow.

**Shipping substitute: Inter** — near-identical metrics at UI sizes with a slightly larger
x-height. Set `letter-spacing: -0.005em` at Display sizes to compensate. All generated output in
this project uses Inter.

- Sans: `Inter, "Helvetica Neue", Helvetica, system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`
- Mono: `"SF Mono", ui-monospace, Menlo, Consolas, monospace`

### Scale

| Role | Size | Weight | Line height | Tracking | Use |
| --- | --- | --- | --- | --- | --- |
| Display 1 | 48px | 300 · 400 · 500 | 120% | −1% | Hero statements, single-figure dashboards |
| Display 2 | 40px | 300 · 400 · 500 | 120% | −1% | Large amounts — **the primary money size** |
| Display 3 | 32px | 300 · 400 · 500 | 120% | 0 | Page titles, amount inputs |
| Heading 1 | 20px | 400 · 500 | 130% | 0 | Section headers |
| Heading 2 | 18px | 400 · 500 | 130% | 0 | Page headers |
| Heading 3 | 16px | 400 · 500 | 130% | 0 | Card headers |
| Body 1 | 14px | 400 · 500 | 150% | 0 | Body default, button labels, table cells |
| Body 2 | 13px | 400 | 150% | 0 | Supporting text, hints, alert body |
| Title 1 | 12px | 300 · 400 · 500 | 130% | 6% | Uppercase labels, table headers, metadata keys |

### Principles

- **One family, three weights.** Light (300), Regular (400) and Medium (500) carry everything from
  a 12px table header to a 48px hero.
- **Bold (700) is not a UI weight.** It belongs to the logotype and legal emphasis.
- **Light is a display weight.** 300 is expressive at 32px and above, where it reads calm rather
  than urgent. Below 32px it goes to Regular. Thin is not used below 32px at all.
- **Negative tracking on Display only.** D1 and D2 compress to −1%; D3 down sits at 0.
- **Uppercase belongs to Title 1 and nowhere else** — 12px, 6% tracking, four words maximum.
- **Tabular figures are mandatory** in any column or stack of numbers: `font-variant-numeric:
  tabular-nums`. Decimal points must stack.
- **Italics are forbidden in UI.** The forward tilt belongs to the logotype; skewing interface
  glyphs breaks the guideline's logotype rules.

---

## 4. Components

### Buttons — 4px radius

| Size | Height | Padding | Font | Use |
| --- | --- | --- | --- | --- |
| Small | 32px | 0 14px | 13px / 500 | Table rows, toolbars |
| Default | 40px | 0 20px | 14px / 500 | Desktop default |
| Large | 48px | 0 28px | 16px / 500 | Mobile default — clears the 48px touch floor |

- **Primary** — Persian Blue fill, Surface White label, no border. Hover Deep Indigo, active
  Midnight Indigo, focus `0 0 0 3px rgba(36,45,122,.30)`. **One per view.** If two primary buttons
  appear in a viewport, one is wrong.
- **Secondary** — Surface White fill, Persian Blue label, 1px Persian Blue border. Hover fills Breath Indigo.
- **Tertiary** — transparent, Persian Blue label, 0 8px padding, hover fills Breath Indigo.
- **Danger** — Alert Red fill, Surface White label, hover `filter: brightness(.92)`.
- **Disabled** — Hairline fill, Fog label, no border, `cursor: not-allowed`.
- **Loading** — spinner replaces the label, **width is held** so the layout does not jump, button
  stays disabled. Never swap the label text.

**Copy rule:** buttons name the outcome, and the verb survives to the confirmation.
"Send money" → toast reads "Money sent." Never "Submit."

### Cards

- **Metric card** — Surface White, 8px radius, 1px Hairline, elevation 1, 20px padding. T1
  uppercase Slate label + status badge on one row → D3 amount in Light → 13px Slate supporting
  line. *No icons, no accent bars, no coloured left edges.*
- **Transaction card** — 8px radius, 1px Hairline, elevation 1, 16px padding. Row 1: counterparty
  (14px 500 Ink) + amount (14px 500, right-aligned, tabular). Row 2: VPA in 12px mono Slate +
  status badge. Row 3: rail + timestamp, 12px Slate. 4px between rows. Tapping opens the receipt,
  never an inline expand.
- **Receipt block** — 12px radius, 24px padding, elevation 2. Status badge → D2 amount in Light →
  counterparty → Hairline rule → key/value rows → copy affordance on the RRN → primary action.
  **The amount is the largest thing on the screen. Nothing competes with it.**
- **Panel** — 12px radius, 1px Hairline, 24px padding, no shadow.
- **Gutter between cards** — 16px at all breakpoints. Tighter than a marketplace, because density
  is informative here.

### Inputs

- **Text input** — Surface White, 1px Mist, 4px radius, 40px desktop / 48px mobile, 0 12px padding.
  Hover border → Fog. Focus border → Persian Blue + 3px ring. Error border → Alert Red with a
  12px message below. Disabled: Canvas fill, Fog text.
- **Labels sit above fields and stay visible while typing.** A placeholder is never a substitute
  for a label — a person mid-form who has forgotten what a field wants is a person who abandons a
  payment.
- **Amount input** — rupee glyph fixed as a Slate prefix (not typed by the person), right-aligned,
  tabular, D3 at 32px, live-formatting to Indian grouping as the person types. Limit hint below in
  12px Slate: "Per-transaction limit is ₹1,00,000".
- **Error copy** states what happened and what to do:
  - ✅ "IFSC codes are 11 characters. Add one more, or look yours up on the bank's site."
  - ❌ "Invalid IFSC."

| Control | Accent | Metrics |
| --- | --- | --- |
| Checkbox | Persian Blue | 18×18px, 10px gap to label |
| Radio | Persian Blue | Same as checkbox |
| Toggle | Australia Green when on | 40×22px track, 16px thumb, 150ms |

Toggles apply immediately and take no save button. If a change needs confirming, it is a checkbox
and a button, not a toggle.

### Navigation

- **Top nav (desktop)** — 64px, Surface White, 1px Hairline bottom. Left: the Always Forward
  lockup at 35mm-equivalent minimum. Centre: tabs at 14px 500, the active tab carrying the **skewed
  3px Persian Blue rule**. Right: environment badge, then account menu.
- **Side rail (console)** — 236px, Midnight Indigo flat fill, text White at 80% / 100% active,
  group labels T1 uppercase at White 42%. Uses the negative multicolour logo variant. Actions here
  use **Signal Indigo**, not Persian Blue.
- **Bottom tab bar (mobile)** — 56px + safe area, Surface White, 1px Hairline top, 3–5 items, 24px
  icon over 12px label, active in Persian Blue. **The skewed rule does not appear here** — mobile
  tabs use colour and weight alone.

### Tables

Header T1 500 uppercase Slate on Canvas fill (10px 16px). Cell 12px 16px, 13px Ink. 1px Hairline
divider; row hover fills Breath Indigo. Amounts right-aligned, monospaced, tabular. References
monospaced and **never truncated with an ellipsis**. Empty state: a 16px Ink line explaining the
filter, plus one action to clear it.

**Compact variant** — console bulk-operation surfaces may drop row padding 12px → 8px and font
13px → 12px. Never on a consumer surface, and never on a receipt.

### Status badges

24px height, 999px radius, 6px `currentColor` dot before a 12px 500 label, 0 10px padding.
**Every badge shows a word, never colour alone.**

| Status | Background | Text | Meaning |
| --- | --- | --- | --- |
| Success | Green Tint `#DFF2E1` | Deep Green `#1A7034` | Completed and settled |
| Pending | Clementine Tint `#FDE7DA` | Deep Clementine `#A24200` | In flight, no action needed |
| Failed | Alert Tint `#FBE4E2` | Deep Red `#B82A23` | Did not complete |
| Under review | Wash Indigo `#DEE5FC` | Persian Blue `#242D7A` | Held for checks |
| Reversed | Wash Indigo `#DEE5FC` | Persian Blue `#242D7A` | Amount returned |
| Expired | Hairline `#E6EAF2` | Graphite `#2C3352` | Timed out |

### Alerts

3px left border in the status colour, tinted fill, 8px radius, 14px 500 title over 13px Graphite
body. Errors do not apologise and are never vague — every alert states the fact, the consequence
and the next step:

> "Payment failed — insufficient balance. Your account has ₹1,840.00 available. Reduce the amount
> or choose another account."

### Signature components

**The Forward Rule** — a 3px Persian Blue bar with `transform: skewX(-10deg)`, producing the
guideline's 80° edge. Appears as the active tab indicator, a section eyebrow divider, or a progress
fill. **Once per viewport** — it is the brand's single expressive gesture and repetition kills it.
Never applied to type, logos, icons, photographs or containers.

**The Forward Mark**

```svg
<svg viewBox="0 0 30 30" role="img" aria-label="NPCI">
  <path d="M2 2 L17 15 L4 28 Z" fill="#EF7102"/>
  <path d="M13 2 L28 15 L15 28 L21 15 Z" fill="#018136"/>
</svg>
```

Permitted as app icon, favicon, loading indicator, or watermark at ≤8% opacity. **It is not a
logo** and never substitutes for the NPCI lockup in a header, footer, signature or partner
placement.

**Amount display**

- Indian digit grouping, 2,2,3: `₹1,42,300.00` — never `₹142,300`
- Always two decimal places, even when the paise are zero
- Paise render at **55% of the rupee figure size** in Slate, so the rupee amount lands first
- Direction is carried by the sign **and** a word: `+₹18,400.00 received` / `−₹2,500.00 sent`
- Credits may take Deep Green; debits stay Ink, **never red** — a normal payment is not an error
- Abbreviation (`₹1.4L`) is permitted in charts and dashboards, **never** in a confirmation,
  receipt or dispute flow

**Identifier row** — T1 uppercase Slate key on the left, 13px monospace Ink value on the right,
with a copy affordance on every value a person may need to quote.

| Identifier | Format | Masking |
| --- | --- | --- |
| UPI ID / VPA | `priya@okaxis` | None |
| RRN / reference | `428193067521` | **Never mask** — needed in full to raise a dispute |
| IFSC | `HDFC0001234` | None |
| Account number | `XXXX XXXX 4471` | All but last four |
| Card number | `•••• •••• •••• 4471` | All but last four |
| FASTag ID | `34161FA820` | None |

**Product lockup** — a product mark beside the corporate logo sits at **75%** of the NPCI lockup's
height, separated by a vertical rule, in the form *Product* **by** NPCI Always Forward. Products:
UPI · RuPay · IMPS · NACH · AePS · NETC FASTag · Bharat BillPay · UPI Lite. In running copy a
product may take a **text chip**: 32px height, 4px radius, 1px Mist border, 14px 500 Ink, with a
3px skewed Persian Blue tick at the left. **A chip is not a logo.**

---

## 5. Accessibility — measured, not asserted

Every ratio below was **recomputed from the official palette**, not taken from the source prose.
Adopting Persian Blue raised contrast across the board — it is roughly one OKLch lightness step
darker than the eye-matched value it replaces.

### Verified

| Pair | Ratio | Level |
| --- | --- | --- |
| Ink on Surface White | 18.19:1 | AAA |
| White on Midnight Indigo | 17.30:1 | AAA |
| Ink on Canvas | 16.81:1 | AAA |
| White on Deep Indigo | 14.52:1 | AAA |
| Graphite on Surface White | 12.34:1 | AAA |
| Persian Blue on Surface White | 12.13:1 | AAA |
| White on Persian Blue | 12.13:1 | AAA |
| Persian Blue on Canvas | 11.21:1 | AAA |
| Graphite on Hairline | 10.23:1 | AAA |
| Persian Blue on Wash Indigo | 9.66:1 | AAA |
| Lift Indigo on Surface White | 8.90:1 | AAA |
| Slate on Surface White | 5.88:1 | AA |
| Slate on Canvas | 5.44:1 | AA |
| Signal Indigo on Ink | 5.36:1 | AA |
| Deep Clementine on Clementine Tint | 5.31:1 | AA |
| Deep Green on Green Tint | 5.25:1 | AA |
| Signal Indigo on Midnight Indigo | 5.10:1 | AA |
| Deep Red on Alert Tint | 5.10:1 | AA |
| Australia Green on Surface White | 5.01:1 | AA |
| White on Alert Red | 4.99:1 | AA |
| Clementine Orange on Surface White | 2.99:1 | Indicator/border only — **never a text colour** |
| Fog on Surface White | 2.55:1 | Fails **by design** — placeholders and disabled text only |

> The source states Slate is "5.4:1 on white." That figure is in fact Slate **on Canvas** (5.44:1);
> on Surface White it measures 5.88:1. Both pass AA, so the rule stands — only the citation was off.

### What adopting the official palette fixed

**Australia Green is a legitimate text colour; the value it replaced was not.** The eye-matched
`#00A650` measured **3.20:1** on white — below AA, so any green label was non-compliant. Official
`#018136` measures **5.01:1** and passes. This was the largest error in the source: at ΔE 15.5 from
the official value, the old green was not a near-miss but a different colour.

**The three earlier AA corrections still hold, re-derived on the new hues.** Each keeps its role,
recomputed against the official primaries:

| Correction | Value | Measured | Why it exists |
| --- | --- | --- | --- |
| Signal Indigo | `#7286DF` | 5.10:1 on Midnight, 5.36:1 on Ink | The source's `#4C60B4` scored **2.84:1** on Midnight — failing on the console side rail, the exact surface it was mandated for |
| Deep Clementine | `#A24200` | 5.31:1 on Clementine Tint | Clementine Orange itself is 2.99:1 on white and cannot carry a 12px badge label |
| Deep Green | `#1A7034` | 5.25:1 on Green Tint | Australia Green passes on white but drops to **4.27:1** on its own tint — short of AA for badge text |
| Deep Red | `#B82A23` | 5.10:1 on Alert Tint | Alert Red on its own tint is **4.11:1**, below AA at 12px |

**Alert Red has no official value.** The brand owner supplied a primary and two accents; no error
colour. `#D0342C` is therefore still the source's eye-matched value, carried forward unchanged —
**the one colour in the system not yet confirmed against the brand kit.** It measures acceptably
(4.99:1 white-on-red, and `#B82A23` at 5.10:1 on tint), so it is safe to ship, but it should be
ratified when an official error colour exists.

### Standing rules

- Status is **never colour alone** — every state carries a word, so it survives greyscale printing
  and colour-vision deficiency.
- The focus ring `0 0 0 3px rgba(36,45,122,.30)` appears on every interactive element and is
  **never removed**.
- Touch targets clear 48×48px on mobile with 8px minimum separation.
- `prefers-reduced-motion: reduce` disables every transition; status changes are announced through
  an ARIA live region as well as animated.
- Tab strips wire full `role=tablist` / `aria-selected` / `aria-controls` with roving
  ArrowLeft/ArrowRight focus.
- **Saffron (2.94:1 on white) and Australia Green (3.20:1 on white) are indicator and border colours,
  not text colours.** Use their Deep variants for any label.

---

## 6. Layout, elevation and motion

### Spacing

Base unit **4px**; scale 4, 8, 12, 16, 20, 24, 32, 40, 48, 64px with no off-grid exceptions.
Sections 64px apart on desktop, 32px on mobile. Card padding: 24px on panels and receipts, 20px on
metric cards, 16px on transaction cards and table cells. Within a stacked group, 4–8px so the group
reads as one object.

**Whitespace philosophy.** NPCI screens are dense by necessity and calm by discipline. Whitespace
groups rather than decorates: a transaction row uses 4px between its VPA and its status so they
read as one record, then 16px to the next row so records stay countable. The heavy separation work
is done by the **card boundary and the Hairline rule**, not by padding — which is why the system
holds forty rows on a screen without feeling like a spreadsheet. The one place it spends whitespace
freely is the **receipt**: after a payment completes, the amount gets 24px of air on every side and
nothing else competes with it. Browsing is dense; confirming is spacious.

### Grid

| Breakpoint | Width | Columns | Gutter | Page margin |
| --- | --- | --- | --- | --- |
| Mobile | < 600px | 4 | 16px | 16px |
| Tablet | 600–1023px | 8 | 20px | 24px |
| Desktop | ≥ 1024px | 12 | 24px | 40px |

Max content width **1280px** — the system deliberately does not stretch to ultra-wide; a
transaction table 1900px across is unreadable, and the whitespace is worth more than the columns.
Console layout: 236px fixed side rail + fluid content. Detail layout: 2-column asymmetric —
record ~62%, action panel ~34%, ~4% gutter.

### Radius scale

| Radius | Use |
| --- | --- |
| 0 | Table cells, dividers, full-bleed bars, the forward rule |
| 4px | Buttons, inputs, chips, product chips, rectangular badges |
| 8px | Cards, dropdowns, popovers, alerts |
| 12px | Modals, sheets, panels, receipt blocks |
| 999px | Status badges and toggles — the only pills in the system |
| 50% | Avatars only |

The identity is built from hard angles, so radii stay small. **Nothing rounds past 12px** except
badges and avatars.

### Elevation

Shadows are tinted with **Midnight Indigo, never black** — pure black reads grey and dirty against
indigo surfaces.

| Level | Treatment | Use |
| --- | --- | --- |
| 0 | No shadow, 1px Hairline border | Tables, panels, inline content |
| 1 | `0 1px 2px rgba(15, 20, 72, .08)` | Resting cards, metric cards, transaction cards |
| 2 | `0 4px 12px rgba(15, 20, 72, .10)` | Dropdowns, popovers, hover lift, receipt blocks |
| 3 | `0 12px 32px rgba(15, 20, 72, .14)` | Modals and bottom sheets only |
| Focus ring | `0 0 0 3px rgba(36, 45, 122, .30)` | Every interactive element, always |

The system prefers **borders over shadows**. A card that is not draggable, dismissible or overlaid
sits at level 0 or 1. This keeps the page flat enough that a modal reads as unambiguously modal.

**Decorative depth: there is none.** No glass, no blur, no gradient mesh, no noise, no 3D. The only
non-flat element in the entire system is the forward rule's skew, and that is a 2D transform on a
solid bar. Dark surfaces use Midnight Indigo as a flat fill.

### Responsive

| Name | Width | Key changes |
| --- | --- | --- |
| Desktop | ≥ 1280px | 12-col, 1280px max, 236px rail, 2-col detail |
| Laptop | 1024–1279px | 12-col fluid, rail persists, detail panel narrows |
| Tablet | 768–1023px | 8-col, rail → icon rail or drawer, detail drops inline |
| Small tablet | 600–767px | 8-col, tables scroll horizontally with first column pinned |
| Mobile | 375–599px | 4-col stacked, bottom tab bar, tables become cards |
| Small mobile | < 375px | Page margin 12px, D2 amounts step down to D3 |

- **Tables → cards** below 600px. Tables **never** scroll horizontally on phones — a payment record
  that requires sideways scrolling is a record a person will misread.
- **Side rail → icon rail → bottom bar.**
- **Action panel → sticky bar** holding the amount and the primary button on mobile.
- **Tabs → horizontal scroll** with the active tab auto-scrolled into view.
- **Multi-column forms → single column.** Always.

**Density.** The system ships one density. Console surfaces handling bulk operations may opt into
the compact table variant; compact is never applied to a consumer-facing surface, and never to a
receipt.

**Motion.** All transitions ≤200ms with `ease`. `prefers-reduced-motion: reduce` disables every
transition and animation. Nothing critical is communicated by motion alone. *(The generated token
set caps `--brand-motion-duration-slow` at exactly 0.2s to enforce this.)*

---

## 7. Do's and Don'ts

### Do

- Reserve Persian Blue `#242D7A` for actions and active states — one primary button per view.
- Use the forward rule (`skewX(-10deg)`) exactly once per viewport.
- Pair every status colour with a word — "Pending", not just a saffron dot.
- Set amounts in Indian 2,2,3 grouping with two decimals always, paise at 55% size in Slate.
- Use monospace for every identifier a person might read aloud, with a copy affordance on each.
- Use Ink `#0E1330` for text, never true `#000000`.
- Tint every shadow with `rgba(15,20,72,…)`.
- Swap Persian Blue → Signal Indigo `#7286DF` on Ink-dark surfaces so actions stay legible.
- Let borders do the separation work; reserve elevation for things that actually float.
- Test layouts in Devanagari before shipping — Indic scripts run 15–30% longer than English.

### Don't

- Don't use saffron or green decoratively — they mean pending and settled, and nothing else.
- Don't place saffron and green adjacent outside the forward mark.
- Don't skew type, logos, icons or containers. The tilt lives in flat bars only.
- Don't colour a debit red. A normal payment is not an error.
- Don't mask a reference number — a masked RRN is a dispute a person can't raise.
- Don't abbreviate an amount (`₹1.4L`) in a confirmation, receipt or dispute flow.
- Don't use Bold (700) as a UI weight — it belongs to the logotype.
- Don't use Thin below 32px.
- Don't introduce a gradient. The system has none.
- Don't round past 12px except on badges and avatars.
- Don't redraw the logo in code — source it from the brand kit.

---

## 8. Logo

`logos/NPCI-01.png` — the full-colour "Always Forward" lockup, 1800×900 RGBA. Composition:
forward-tilted indigo **NPCI** wordmark, orange+green chevron mark closing the *I*, a Devanagari
line (भारतीय राष्ट्रीय भुगतान निगम), and a *NATIONAL PAYMENTS CORPORATION OF INDIA* descriptor.

The artwork was measured by pixel-frequency rank and can now be checked against the official
palette — a useful cross-validation, since the two were established independently:

| Element | Measured in artwork | % of inked pixels | Official brand value | ΔE |
| --- | --- | --- | --- | --- |
| Wordmark / Devanagari | `#26387E` | 70.4% | `#242D7A` Persian Blue | 7.5 |
| Chevron — orange | `#F47A21` | 7.2% | `#EF7102` Clementine Orange | 5.8 |
| Chevron — green | `#0E8C45` | 5.0% | `#018136` Australia Green | 5.0 |
| Descriptor line | `#414142` | 17.3% | *(no official equivalent)* | — |

The measured artwork sits within ordinary PNG/print divergence of the official values and confirms
them — notably the green, where the artwork (`#0E8C45`) is far closer to official `#018136` than
the source's eye-matched `#00A650` ever was.

**Drive the UI from the official values; reproduce the LOGO from brand-kit artwork.** Do not
recolour the lockup to the UI tokens, and do not resample the UI from a PNG — a compressed raster
is not a colour specification.

Minimum 35mm-equivalent width in a header. Use the negative variant on Midnight Indigo surfaces.
**Never redraw the lockup in code.**

---

## 8b. Implementation notes — building with the generated tokens

The `system/` bundle is generated by the branding engine from `brand.json.seed` (20 fields). Two
things to know before you build against it.

**1 · The seed accepts exactly 20 keys.** Anything else is silently dropped on finalize. Verified
by testing: adding `colorPrimaryBg`, `colorPrimaryHover`, `colorBorder` and five other override
keys to the seed had no effect and the keys were stripped from `brand.json`. The engine's
light-shade derivations are therefore **not overridable**.

**2 · The derived `--brand-color-primary-*` light shades do not match this spec.** The engine
blends them toward `colorBgBase`, which yields a desaturated grey rather than the specified indigo
wash:

| Derived token | Engine value | What the spec calls for |
| --- | --- | --- |
| `--brand-color-primary-bg` | `#afb2ba` (grey) | Wash Indigo `#DEE5FC` |
| `--brand-color-primary-bg-hover` | `#a3a5ad` (grey) | Breath Indigo `#F0F3FD` |
| `--brand-color-primary-border` | `#7d85a1` | Mist `#C9CFDE` |
| `--brand-color-primary-hover` | `#3e4887` | Deep Indigo `#1A2067` |

Note the derived light shades got *greyer* when the palette moved to Persian Blue: because the
engine blends toward `colorBgBase`, a darker primary yields a more washed-out tint. The gap between
the generated ramp and the specified one is therefore wider now, not narrower.

> **When building an artifact, take selected-row / info-fill / hover-tint / button-hover values
> from the named hexes in §2 of this file, not from the derived `--brand-color-primary-bg`,
> `-bg-hover`, `-border` or `-hover` variables.** The base tokens that *are* correct and safe to
> use directly: `--brand-color-primary` (#242d7a), `--brand-color-success` (#018136),
> `--brand-color-warning` (#ef7102), `--brand-color-error` (#d0342c), `--brand-control-height`
> (40px), `--brand-border-radius` (8px), and the motion durations (capped at 0.2s).

**3 · `--brand-presets-*` are antd's generic named ramps** (`gold-6: #faad14`, `green-6: #52c41a`,
etc.), not brand colours. They are emitted for every generated system. Never reach for them —
`#52c41a` in particular is *not* Australia Green.

---

## 9. Provenance

**Sources, in order of authority**

1. **Official brand palette** supplied by the brand owner — Persian Blue `#242D7A`, Clementine
   Orange `#EF7102`, Australia Green `#018136`, each with RGB and CMYK builds. **Authoritative for
   colour**, and supersedes the source specification wherever the two disagree.
2. **Pasted DESIGN.md** (`designmd://design-system-inspired-by-npci`), 449 lines, retained verbatim
   at `context/input-DESIGN.md`. Authoritative for everything else — typography, components,
   layout, posture, voice.
3. **Logo artwork** `logos/NPCI-01.png`, measured by pixel-frequency rank. Corroborating evidence
   only; a compressed raster is not a colour specification.

**Specified (given, not derived)**
- The three official brand colours above, with print builds — verified self-consistent: each hex
  decodes to its stated RGB, and each CMYK build reconverts to within one unit

**Derived (OKLch, hue held from the official primaries)**
- The indigo ramp: Deep `#1A2067`, Midnight `#0F1448`, Lift `#333FA0`, Signal `#7286DF`, Wash
  `#DEE5FC`, Breath `#F0F3FD` — all on Persian Blue's hue (272.4°)
- Clementine Tint `#FDE7DA` and Deep Clementine `#A24200` on the orange hue (50.1°); Green Tint
  `#DFF2E1` and Deep Green `#1A7034` on the green hue (149.1°)
- The shadow tint `rgba(15, 20, 72, …)` and the focus ring `rgba(36, 45, 122, .30)`, both re-based
  on the official primary

**Measured**
- Every contrast ratio in §5, recomputed from the official palette
- Logo colours, pixel-frequency-ranked from the artwork
- ΔE comparisons between official, measured and eye-matched values

**Inferred (labelled, not measured)**
- `accent-secondary` (Lift Indigo `#333FA0`) is promoted from the source's "secondary emphasis,
  chart series two" role — the source names no accent-secondary
- Motion rules (≤200ms, ease, reduced-motion) are flagged **in the source itself** as inferred, not
  brand-approved
- Body 1 (14px) and Body 2 (13px) are a documented extension — the supplied typography sheet is
  page 1 of 2 and defines D1–D3, H1–H3 and T1 only

**Carried over unchanged**
- The neutral ramp (Canvas, Surface White, Ink, Graphite, Slate, Fog, Hairline, Mist). These are
  blue-tinted near-neutrals whose hue (264–274°) already sits on the official primary's hue, so
  adopting Persian Blue required no change to them.

**Closed gaps**
- ~~Colour values are sampled, not specified.~~ **Resolved.** The official palette with CMYK builds
  supersedes the eye-matched values. This was the system's largest open gap.
- ~~Forward Green fails AA as a text colour.~~ **Resolved** by the official green (5.01:1 on white).

**Remaining gaps**
- **Alert Red `#D0342C` is not an official value.** The brand owner supplied a primary and two
  accents but no error colour; this one is still the source's eye-matched guess. Ratify it — and
  obtain a CMYK build — when an official error colour exists.
- **No Pantone builds.** RGB and CMYK were supplied; Pantone references are still needed for spot
  printing and statutory application.
- **Body type sizes need reconciling** against page 2 of the typography sheet.
- **Dark mode is partial by design.** The source specifies a single Midnight Indigo console
  surface, not a full dark theme. The generated `tokens.dark.json` / `variables.dark.css` /
  `kit.dark.html` are an **engine derivation, not brand-approved** — treat the dark rules as a
  surface treatment.
- **No icon library is specified.** Stroke weight, corner treatment and grid size need defining
  before a component library ships.
- **Product mark artwork is out of scope** — source UPI, RuPay, IMPS, NACH, AePS, NETC FASTag,
  Bharat BillPay and UPI Lite lockups from the brand kit.
- **Helvetica Neue is licensed and not shipped here.** Inter is the substitute in all generated
  output; no font files are vendored in this project.
- **No live site was fetched.** The source is a pasted specification, so no DOM, computed styles or
  rendered screenshots were available to cross-check against. All non-logo evidence is the prose
  document plus the one logo asset.
