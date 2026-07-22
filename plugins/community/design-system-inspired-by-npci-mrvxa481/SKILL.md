# Design System Inspired by NPCI

> Category: Financial Infrastructure & Payments
> India's national payments rails. Indigo blue, tricolour accents, 80° forward tilt, money-first typography.

## 1. Visual Theme & Atmosphere

NPCI's system is the inverse of a consumer marketplace. There is no photography doing the emotional work, no illustration, no scrim, no mood. The interface is a settlement ledger that learned typography — pale canvases, hairline dividers, and an indigo so deep it reads as institutional before it reads as a brand colour. What a person is looking at, almost always, is a number and a status. Everything in the system exists to make those two things unambiguous inside two seconds, in sunlight, on a ₹6,000 Android phone.

The identity comes from a single geometric gesture. The brand guideline sets the "Always Forward" lockup at a **forward tilt of 80°**, and that angle is the only expressive move the interface is permitted. It appears as a skewed 3px rule under an active tab, a skewed section divider, a skewed progress fill — once per view, never twice. Everything around it is strictly orthogonal. The restraint is the point: in a product where a mis-read screen costs someone money, a second angle is noise.

Colour behaves the same way. The tricolour saffron and green are carried in from the national flag through the logo's chevron mark, and in the interface they are **state, not decoration** — saffron means pending, green means settled, and neither is ever used to make a screen look livelier. Indigo carries every action. Ink carries every word. The result is a system that looks quiet next to a fintech app and looks correct next to a bank statement, which is the right trade for a body that clears billions of transactions a month.

The most distinctive surface is the **transaction record** — the row, the card, and the receipt that show the same payment at three densities. Amounts are set in Indian digit grouping (2,2,3) with paise dropped to 55% size and greyed, so the rupee figure lands first and the decimals resolve after. Reference numbers are monospaced because people read them aloud to support agents. Account numbers are masked to the last four; RRNs never are, because a masked reference is a dispute a person cannot raise.

**Key Characteristics:**
- Ascend Indigo (`#2B3990`) as the single action colour — primary buttons, links, active states, and nothing else
- An 80° forward tilt (`skewX(-10deg)`) as the system's only expressive geometry, allowed once per viewport
- Saffron (`#F37021`) and Forward Green (`#00A650`) locked to payment state — pending and settled — never decorative
- Money-first typography: Indian 2,2,3 digit grouping, paise at 55% size in Slate, always two decimal places
- Monospaced identifiers (VPA, RRN, IFSC, FASTag ID) with copy affordances on every one
- Status is always a **colour plus a word**, so it survives greyscale printing and colour-vision deficiency
- Helvetica Neue as a single-family system, with 500 (Medium) as the top UI weight and Bold reserved for the logotype
- Small radii — 4px and 8px do almost all the work, because the identity is built from hard angles
- Blue-tinted shadows (`rgba(19,26,77,…)`), never black, so elevation stays in the indigo family
- Layouts that reflow for Devanagari and other Indic scripts, which run 15–30% longer than English

## 2. Color Palette & Roles

### Primary
- **Ascend Indigo** (`#2B3990`): The core brand blue, sampled from the NPCI logotype. CSS variable `--blue-700`. Used for: primary buttons, text links, active tab indicator and rule, focus rings, selected states. The single highest-visibility colour on any screen, and the only colour a person should read as "this is the action."

### Secondary & Accent
- **Deep Indigo** (`#1D2769`): CSS variable `--blue-800`. Primary button hover.
- **Midnight Indigo** (`#131A4D`): CSS variable `--blue-900`. Pressed state, dark navigation surfaces, and the base hue for every shadow in the system.
- **Lift Indigo** (`#3B4BA8`): CSS variable `--blue-600`. Secondary emphasis, chart series two.
- **Signal Indigo** (`#4C60B4`): CSS variable `--blue-500`. **Dark-surface only.** Swapped in for Ascend Indigo on Ink canvases so actions stay legible. Never used for text under 18px on white — it fails AA.
- **Wash Indigo** (`#E4E8F7`): CSS variable `--blue-100`. Informational alert fill, selected table rows.
- **Breath Indigo** (`#F1F4FC`): CSS variable `--blue-50`. Hover tint on light surfaces.

### Tricolour — State Only
- **Saffron** (`#F37021`): CSS variable `--saffron-500`. Pending indicators, warning borders, in-flight progress. Carried from the flag through the logo's chevron mark.
- **Deep Saffron** (`#C2551A`): CSS variable `--saffron-700`. Text on Saffron Tint — the accessible pairing.
- **Saffron Tint** (`#FDE9DC`): CSS variable `--saffron-100`. Warning and pending backgrounds.
- **Forward Green** (`#00A650`): CSS variable `--green-500`. Success indicators, toggle-on, settlement complete.
- **Deep Green** (`#007838`): CSS variable `--green-700`. Text on Green Tint, and credit amounts.
- **Green Tint** (`#DCF3E6`): CSS variable `--green-100`. Success backgrounds.

### Surface & Background
- **Canvas** (`#F4F6FA`): CSS variable `--ink-50`. The default page background — a cool near-white that sits a half-step below card surfaces so white cards read as raised without a shadow.
- **Surface White** (`#FFFFFF`): CSS variable `--white`. Every card, panel, table and modal fill.
- **Hairline** (`#E6EAF2`): CSS variable `--ink-100`. The workhorse 1px border — card edges, table row dividers, section rules.
- **Mist** (`#C9CFDE`): CSS variable `--ink-200`. Input borders, the one step stronger than Hairline.

### Neutrals & Text
- **Ink** (`#0E1330`): CSS variable `--ink-900`. The system's near-black, tinted blue. Every heading, every body line, every debit amount. Roughly 85% of all text. Never true `#000000`.
- **Graphite** (`#2C3352`): CSS variable `--ink-700`. Emphasised secondary copy, alert body text.
- **Slate** (`#5A6480`): CSS variable `--ink-500`. Secondary labels, table headers, paise, timestamps. **The lightest colour permitted for text** — 5.4:1 on white.
- **Fog** (`#9AA2B8`): CSS variable `--ink-300`. Placeholders and disabled text only. 2.6:1 — never used for content a person must read.

### Semantic
- **Alert Red** (`#D0342C`): CSS variable `--error-500`. Failed transactions, destructive actions, validation errors. Matched to the red used on the guideline's "Don'ts" marks.
- **Alert Tint** (`#FBE4E2`): CSS variable `--error-100`. Error backgrounds.

### Gradient System
**There is no gradient system.** The brand's only two-colour moment is the saffron→green chevron mark, and it is a hard split, not a blend. Gradient fills, gradient text and gradient backgrounds are all out of the system. If a surface needs to feel raised, use elevation; if it needs to feel branded, use the forward rule.

## 3. Typography Rules

### Font Family
- **Helvetica Neue** (primary and only), per the brand guideline, which documents Thin, Light, Regular, Medium and Bold. Fallbacks (in order): `Helvetica, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`.
- **Monospace** for identifiers and amounts: `"SF Mono", ui-monospace, Menlo, Consolas, monospace`.

UI weights are **Light (300), Regular (400) and Medium (500)**. Bold (700) is reserved for the logotype and legal emphasis and does not appear as a UI weight. Thin is not used below 32px — it disappears on low-density screens, which is most of the installed base.

Helvetica Neue is absent from Android and most Linux systems. The chain degrades to Roboto and Arial, which share metrics closely enough that layouts hold without reflow.

### Hierarchy

| Role | Size | Weight | Line Height | Tracking | Notes |
|------|------|--------|-------------|----------|-------|
| Display 1 | 48px / 3.00rem | 300 · 400 · 500 | 120% | -1% | Hero statements, single-figure dashboards |
| Display 2 | 40px / 2.50rem | 300 · 400 · 500 | 120% | -1% | Large amounts, key metrics — the primary money size |
| Display 3 | 32px / 2.00rem | 300 · 400 · 500 | 120% | 0 | Page titles |
| Heading 1 | 20px / 1.25rem | 400 · 500 | 130% | 0 | Section headers |
| Heading 2 | 18px / 1.13rem | 400 · 500 | 130% | 0 | Page headers |
| Heading 3 | 16px / 1.00rem | 400 · 500 | 130% | 0 | Card headers |
| Body 1 | 14px / 0.88rem | 400 · 500 | 150% | 0 | Body default, button labels, table cells |
| Body 2 | 13px / 0.81rem | 400 | 150% | 0 | Supporting text, hints, alert body |
| Title 1 | 12px / 0.75rem | 300 · 400 · 500 | 130% | 6% | Uppercase labels, table headers, metadata keys |

> D1–D3, H1–H3 and T1 are taken verbatim from the NPCI typography sheet (page 1 of 2). **Body 1 and Body 2 are an extension** — page 1 defines no body sizes. Reconcile against page 2 before ratifying.

### Principles
- **One family, three weights.** Light, Regular and Medium carry everything from a 12px table header to a 48px hero. The identity comes from the family and the geometry, not from typeface mixing.
- **Light is a display weight.** 300 is expressive at 32px and above — particularly on large amounts, where it reads calm rather than urgent. Below 32px it goes to Regular.
- **Negative tracking on Display only.** D1 and D2 compress to -1% to feel set rather than typed. Everything from D3 down sits at 0.
- **Uppercase belongs to Title 1 and nowhere else.** T1 at 12px with 6% tracking, four words maximum. Body copy is never uppercased.
- **Tabular figures are mandatory** in any column or stack of numbers: `font-variant-numeric: tabular-nums`. Decimal points must stack.
- **Italics are forbidden in UI.** The forward tilt belongs to the logotype. Skewing interface glyphs breaks the guideline's logotype rules.

### Note on Font Substitutes
Helvetica Neue is licensed, not free. The closest free substitutes, in order of fidelity: **Inter** (Google Fonts — near-identical metrics at UI sizes, slightly larger x-height, set `letter-spacing: -0.005em` at Display sizes to compensate), **Roboto** (already resident on Android, so it is what most Indian users will see regardless), and **Arimo** (metric-compatible with Arial). For strict brand fidelity in print and owned marketing, licence Helvetica Neue; for product surfaces, the documented fallback chain is what actually renders for the majority of the user base and should be tested first, not last.

## 4. Component Stylings

### Buttons

**Primary** ("Send money", "Confirm payment", "Add bank account")
- Background: Ascend Indigo `#2B3990`
- Text: Surface White, Helvetica Neue 500, 14px (16px on Large)
- Padding: 0 20px, height 40px
- Radius: 4px
- Border: none
- Hover: Deep Indigo `#1D2769` · Active: Midnight Indigo `#131A4D`
- Focus: `box-shadow: 0 0 0 3px rgba(43,57,144,.30)`
- **One per view.** If two primary buttons appear in a viewport, one is wrong.

**Secondary** (alternative actions)
- Background: Surface White
- Text: Ascend Indigo, 500, 14px
- Border: 1px solid Ascend Indigo
- Radius: 4px · Hover: Breath Indigo `#F1F4FC` fill

**Tertiary** (inline, low-emphasis)
- Background: transparent · Text: Ascend Indigo, 500 · Padding: 0 8px · Hover: Breath Indigo fill

**Danger** ("Deregister UPI ID", "Cancel mandate")
- Background: Alert Red `#D0342C` · Text: Surface White · Hover: `filter: brightness(.92)`

**Disabled**
- Background: Hairline `#E6EAF2` · Text: Fog `#9AA2B8` · No border · `cursor: not-allowed`

**Loading**
- Spinner replaces the label, **width is held** so the layout does not jump, button stays disabled. Never swap the label text.

| Size | Height | Padding | Font | Use |
|------|--------|---------|------|-----|
| Small | 32px | 0 14px | 13px 500 | Table rows, toolbars |
| Default | 40px | 0 20px | 14px 500 | Desktop default |
| Large | 48px | 0 28px | 16px 500 | Mobile default — clears the 48px touch floor |

**Copy rule:** buttons name the outcome, and the verb survives to the confirmation. "Send money" → toast reads "Money sent." Never "Submit."

### Cards & Containers

**Metric Card** (dashboard figures)
- Background: Surface White · Radius: 8px · Border: 1px Hairline · Shadow: elevation 1 · Padding: 20px
- Structure: T1 uppercase Slate label + status badge on one row → D3 amount in Light → 13px Slate supporting line
- No icons, no accent bars, no coloured left edges

**Transaction Card** (mobile record)
- Background: Surface White · Radius: 8px · Border: 1px Hairline · Padding: 16px
- Row 1: counterparty name (14px 500 Ink) + amount (14px 500, right-aligned, tabular)
- Row 2: VPA in mono 12px Slate + status badge
- Row 3: rail + timestamp, 12px Slate
- Tapping opens the receipt, never an inline expand

**Receipt Block** (post-payment confirmation)
- Background: Surface White · Radius: 12px · Padding: 24px · Shadow: elevation 2
- Structure: status badge → D2 amount in Light → counterparty → a Hairline rule → key/value rows in T1 Slate / 13px mono Ink → copy affordance on the RRN → primary action
- The amount is the largest thing on the screen. Nothing competes with it.

**Panel** (page-level content container)
- Background: Surface White · Radius: 12px · Border: 1px Hairline · Padding: 24px · No shadow

### Inputs & Forms

**Text Input**
- Background: Surface White · Border: 1px Mist `#C9CFDE` · Radius: 4px
- Height: 40px desktop, 48px mobile · Padding: 0 12px
- Hover: border → Fog · Focus: border → Ascend Indigo + 3px focus ring
- Error: border → Alert Red, message below in Alert Red at 12px
- Disabled: Canvas fill, Fog text

**Labels sit above fields and stay visible while typing.** Placeholder text is never a substitute for a label — a person mid-form who has forgotten what a field wants is a person who abandons a payment.

**Error copy** states what happened and what to do:
> ✅ "IFSC codes are 11 characters. Add one more, or look yours up on the bank's site."
> ❌ "Invalid IFSC."

**Amount Input**
- Rupee glyph fixed as a prefix in Slate, not typed by the person
- Right-aligned, tabular figures, D3 at 32px
- Live-formats to Indian grouping as the person types
- Limit hint sits below in 12px Slate: "Per-transaction limit is ₹1,00,000"

**Selection Controls**

| Control | Accent | Metrics |
|---------|--------|---------|
| Checkbox | Ascend Indigo | 18×18px, 10px gap to label |
| Radio | Ascend Indigo | Same as checkbox |
| Toggle | Forward Green when on | 40×22px track, 16px thumb, 150ms |

Toggles apply immediately and take no save button. If a change needs confirming, it is a checkbox and a button, not a toggle.

### Navigation

**Top Nav (Desktop)**
- Height: 64px · Background: Surface White · Border-bottom: 1px Hairline
- Left: NPCI Always Forward lockup at 35mm-equivalent minimum, from the brand kit
- Centre: horizontal tabs, 14px 500, active tab carries the **skewed 3px Ascend Indigo rule**
- Right: environment badge (where applicable), then account menu

**Side Rail (Console surfaces)**
- Width: 236px · Background: Midnight Indigo `#131A4D` · Text: White at 80%, 100% on active
- Group labels: T1 uppercase at White 42%
- The negative multicolour logo variant is used here, not the full-colour one

**Bottom Tab Bar (Mobile)**
- Height: 56px + safe area · Background: Surface White · Border-top: 1px Hairline
- 3–5 items, 24px icon over 12px label, active in Ascend Indigo
- The skewed rule does **not** appear here — mobile tabs use colour and weight alone

### Tables

- Header: T1 500 uppercase Slate on Canvas fill, 10px 16px padding
- Cell: 12px 16px padding, 13px Ink
- Divider: 1px `--ink-50` between rows · Hover: Breath Indigo
- Amounts: right-aligned, monospaced, tabular
- References: monospaced, never truncated with an ellipsis
- Empty state: Ink 16px line explaining the filter, plus one action to clear it

### Status & Feedback

**Badge** — 24px height, pill radius, 6px `currentColor` dot, 12px 500 label.

| Status | Background | Text | Meaning |
|--------|------------|------|---------|
| Success | Green Tint | Deep Green | Completed and settled |
| Pending | Saffron Tint | Deep Saffron | In flight, no action needed |
| Failed | Alert Tint | Alert Red | Did not complete |
| Under review | Wash Indigo | Ascend Indigo | Held for checks |
| Reversed | Wash Indigo | Ascend Indigo | Amount returned |
| Expired | Hairline | Graphite | Timed out |

**Alert** — 3px left border in the status colour, tinted fill, 8px radius, 14px 500 title over 13px Graphite body.

Errors do not apologise and are never vague. Every alert states the fact, the consequence and the next step. "Payment failed — insufficient balance. Your account has ₹1,840.00 available. Reduce the amount or choose another account."

### Signature Components

**The Forward Rule**
- A 3px bar in Ascend Indigo with `transform: skewX(-10deg)`, producing the guideline's 80° edge
- Appears as: active tab indicator, section eyebrow divider, progress fill
- **Once per viewport.** It is the brand's single expressive gesture and repetition kills it
- Never applied to type, logos, icons, photographs or containers

**The Forward Mark**
```svg
<svg viewBox="0 0 30 30" role="img" aria-label="NPCI">
  <path d="M2 2 L17 15 L4 28 Z" fill="#F37021"/>
  <path d="M13 2 L28 15 L15 28 L21 15 Z" fill="#00A650"/>
</svg>
```
Saffron and green chevrons derived from the tricolour device in the logo. Permitted as: app icon, favicon, loading indicator, watermark at ≤8% opacity. **It is not a logo** and never substitutes for the NPCI lockup in a header, footer, signature or partner placement.

**Amount Display**
- Indian digit grouping, 2,2,3: `₹1,42,300.00` — never `₹142,300`
- Always two decimal places, even when the paise are zero
- Paise render at **55% of the rupee figure size** in Slate, so the rupee amount lands first
- Direction is carried by the sign **and** a word: `+₹18,400.00 received` / `−₹2,500.00 sent`
- Credits may take Deep Green; debits stay Ink, **never red** — a normal payment is not an error
- Abbreviation (`₹1.4L`) is permitted in charts and dashboards, **never** in a confirmation, receipt or dispute flow

**Identifier Row**
- Key in T1 uppercase Slate on the left, value in 13px monospace Ink on the right
- Copy affordance on every value a person may need to quote
- Masking policy:

| Identifier | Format | Masking |
|------------|--------|---------|
| UPI ID / VPA | `priya@okaxis` | None |
| RRN / reference | `428193067521` | **Never mask** — needed in full to raise a dispute |
| IFSC | `HDFC0001234` | None |
| Account number | `XXXX XXXX 4471` | All but last four |
| Card number | `•••• •••• •••• 4471` | All but last four |
| FASTag ID | `34161FA820` | None |

**Product Lockup**
- Per the guideline, a product mark beside the corporate logo sits at **75%** of the NPCI lockup's height, separated by a vertical rule, in the form *Product* **by** NPCI Always Forward
- Products: UPI · RuPay · IMPS · NACH · AePS · NETC FASTag · Bharat BillPay · UPI Lite
- In running interface copy, a product may be referenced with a **text chip**: 32px height, 4px radius, 1px Mist border, 14px 500 Ink, with a 3px skewed Ascend Indigo tick at the left
- A chip is not a logo. Where a partner agreement calls for the official mark, use the artwork from the brand kit

## 5. Layout Principles

### Spacing System
- **Base unit**: 4px. Every margin, padding and gap is a multiple, with no off-grid exceptions
- **Scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64px
- **Section spacing**: 64px between major sections on desktop, 32px on mobile
- **Card internal padding**: 24px on panels and receipts, 20px on metric cards, 16px on transaction cards and table cells
- **Gutter between cards**: 16px at all breakpoints — tighter than a marketplace, because density is informative here
- **Within a stacked group** (label over value, amount over caption): 4–8px, so the group reads as one object

### Grid & Container

| Breakpoint | Width | Columns | Gutter | Page margin |
|------------|-------|---------|--------|-------------|
| Mobile | < 600px | 4 | 16px | 16px |
| Tablet | 600–1023px | 8 | 20px | 24px |
| Desktop | ≥ 1024px | 12 | 24px | 40px |

- **Max content width**: 1280px. The system deliberately does not stretch to ultra-wide — a transaction table 1900px across is unreadable, and the whitespace is worth more than the columns
- **Console layout**: 236px fixed side rail + fluid content column
- **Detail layout**: 2-column asymmetric — record ~62%, action panel ~34%, ~4% gutter

### Whitespace Philosophy
NPCI screens are dense by necessity and calm by discipline. Whitespace groups rather than decorates: a transaction row uses 4px between its VPA and its status so they read as one record, then 16px to the next row so records stay countable. The heavy separation work is done by the **card boundary and the Hairline rule**, not by padding — which is why the system can hold forty rows on a screen without feeling like a spreadsheet.

The one place the system spends whitespace freely is the **receipt**. After a payment completes, the amount gets 24px of air on every side and nothing else competes with it. That asymmetry is intentional: browsing is dense, confirming is spacious.

### Border Radius Scale

| Radius | Use |
|--------|-----|
| 0 | Table cells, dividers, full-bleed bars, the forward rule |
| 4px | Buttons, inputs, chips, product chips, badges (rectangular) |
| 8px | Cards, dropdowns, popovers, alerts |
| 12px | Modals, sheets, panels, receipt blocks |
| 999px | Status badges, toggles — the only pills in the system |
| 50% | Avatars only |

The identity is built from hard angles, so radii stay small. Nothing in the system rounds past 12px except badges and avatars.

## 6. Depth & Elevation

Shadows are tinted with **Midnight Indigo**, never black. Pure black shadows read grey and dirty against indigo surfaces and are out of the system.

| Level | Treatment | Use |
|-------|-----------|-----|
| 0 | No shadow, 1px Hairline border | Tables, panels, inline content — separation comes from the border |
| 1 | `0 1px 2px rgba(19, 26, 77, .08)` | Resting cards, metric cards, transaction cards |
| 2 | `0 4px 12px rgba(19, 26, 77, .10)` | Dropdowns, popovers, hover lift, receipt blocks |
| 3 | `0 12px 32px rgba(19, 26, 77, .14)` | Modals and bottom sheets only |
| Focus Ring | `0 0 0 3px rgba(43, 57, 144, .30)` | Every interactive element, always visible, never removed |

Shadow philosophy: the system prefers **borders over shadows**. Most separation is a 1px Hairline rule, and elevation is reserved for things that genuinely float above the page. A card that is not draggable, dismissible or overlaid should sit at level 0 or 1. This keeps the page flat enough that a modal reads as unambiguously modal.

### Decorative Depth
- **There is none.** No glass, no blur, no gradient mesh, no noise texture, no 3D illustration
- The only non-flat element in the entire system is the **forward rule's skew**, and it is a 2D transform on a solid bar
- Dark surfaces (the console side rail) use Midnight Indigo as a flat fill, not a gradient

## 7. Do's and Don'ts

### Do
- Reserve Ascend Indigo `#2B3990` for actions and active states — one primary button per view.
- Use the forward rule (`skewX(-10deg)`) exactly once per viewport, on the active tab or a section divider.
- Pair every status colour with a word — "Pending", not just a saffron dot.
- Set amounts in Indian 2,2,3 grouping with two decimals always, paise at 55% size in Slate.
- Use monospace for every identifier a person might read aloud, and give each one a copy affordance.
- Use Ink `#0E1330` for text, never true `#000000` — the near-black is tinted toward the brand blue.
- Tint every shadow with `rgba(19,26,77,…)`.
- Swap Ascend Indigo → Signal Indigo `#4C60B4` on Ink-dark surfaces so actions stay legible.
- Let borders do the separation work and reserve elevation for things that actually float.
- Test layouts in Devanagari before shipping — Indic scripts run 15–30% longer than English.

### Don't
- Don't use saffron or green decoratively — they mean pending and settled, and nothing else.
- Don't place saffron and green adjacent outside the forward mark.
- Don't skew type, logos, icons or containers. The tilt lives in flat bars only.
- Don't colour a debit red. A normal payment is not an error.
- Don't mask a reference number — a masked RRN is a dispute a person can't raise.
- Don't abbreviate an amount (`₹1.4L`) in a confirmation, receipt or dispute flow.
- Don't use Bold (700) as a UI weight — it belongs to the logotype.
- Don't use Thin below 32px, or Signal Indigo for text below 18px on white.
- Don't introduce a gradient. The system has none.
- Don't round past 12px except on badges and avatars.
- Don't redraw the logo in code — source it from the brand kit.

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Desktop | ≥ 1280px | 12-column, 1280px max content, 236px side rail, 2-column detail layout |
| Laptop | 1024–1279px | 12-column fluid, side rail persists, detail panel narrows |
| Tablet | 768–1023px | 8-column, side rail collapses to an icon rail or drawer, detail panel drops inline below the record |
| Small tablet | 600–767px | 8-column, tables begin horizontal scroll with the first column pinned |
| Mobile | 375–599px | 4-column stacked, bottom tab bar appears, tables become cards |
| Small mobile | < 375px | Page margin tightens to 12px, D2 amounts step down to D3 |

### Touch Targets
Every interactive element clears **48×48px on mobile**, with 8px minimum between adjacent targets. Buttons step from 40px to 48px height at the mobile breakpoint. Inputs step from 40px to 48px. Table row actions are exempt on desktop only — on mobile they move into the card's overflow menu.

### Collapsing Strategy
- **Tables → cards.** Below 600px, every table becomes a stack of transaction cards. The table does not horizontally scroll on phones; a payment record that requires sideways scrolling to read is a record a person will misread.
- **Side rail → bottom bar.** The 236px Midnight Indigo rail collapses to an icon rail at tablet, then to a 3–5 item bottom tab bar on mobile.
- **Action panel → sticky bar.** The right-rail action panel on detail pages moves inline below the record at tablet, then becomes a bottom-anchored bar on mobile holding the amount and the primary button.
- **Tabs → horizontal scroll.** Tab strips scroll horizontally with the active tab auto-scrolled into view. The forward rule persists on desktop and tablet; on mobile bottom tabs it is dropped in favour of colour and weight.
- **Multi-column forms → single column.** Always. Two-column forms are not used below tablet.

### Density
The system ships one density. Console surfaces handling bulk operations may opt into a **compact** table variant — row padding drops from 12px to 8px, font from 13px to 12px — but compact is never applied to a consumer-facing surface, and never to a receipt.

### Motion
All transitions are **≤200ms** with `ease` timing. `prefers-reduced-motion: reduce` disables every transition and animation. Nothing critical is communicated by motion alone: a status change is announced through an ARIA live region as well as animated.

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary action: "Ascend Indigo (#2B3990)"
- Action hover / pressed: "Deep Indigo (#1D2769)" / "Midnight Indigo (#131A4D)"
- Action on dark: "Signal Indigo (#4C60B4)"
- Page background: "Canvas (#F4F6FA)"
- Card surface: "Surface White (#FFFFFF)"
- Heading / body text: "Ink (#0E1330)"
- Secondary text: "Slate (#5A6480)"
- Border / divider: "Hairline (#E6EAF2)"
- Input border: "Mist (#C9CFDE)"
- Pending state: "Saffron (#F37021)" on "Saffron Tint (#FDE9DC)"
- Success state: "Forward Green (#00A650)" on "Green Tint (#DCF3E6)"
- Error: "Alert Red (#D0342C)"

### Example Component Prompts

- "Create a primary button: Ascend Indigo (#2B3990) background, Surface White label in Helvetica Neue 500 at 14px, 40px height, 0 20px padding, 4px radius, no border. Hover to Deep Indigo (#1D2769), active to Midnight Indigo (#131A4D). Focus shows `box-shadow: 0 0 0 3px rgba(43,57,144,.30)`. Label names the outcome — 'Send money', not 'Submit'."

- "Build a transaction card: Surface White, 8px radius, 1px Hairline (#E6EAF2) border, `0 1px 2px rgba(19,26,77,.08)` shadow, 16px padding. Row 1: counterparty name at 14px 500 Ink (#0E1330) on the left, amount at 14px 500 monospace tabular right-aligned. Row 2: VPA in 12px monospace Slate (#5A6480) plus a status badge. Row 3: rail and timestamp at 12px Slate. 4px between rows."

- "Render an amount in the NPCI money pattern: `₹1,42,300.00` at 40px Helvetica Neue Light with -1% tracking in Ink. Indian 2,2,3 digit grouping. The paise (`.00`) render at 55% of the figure size in Slate (#5A6480). Always show two decimals. For a credit, prefix `+` and use Deep Green (#007838), followed by the word 'received' at 13px Slate."

- "Create a status badge set: 24px height, 999px radius, 12px 500 label, 6px `currentColor` dot before the text, 0 10px padding. Success — Green Tint (#DCF3E6) fill, Deep Green (#007838) text. Pending — Saffron Tint (#FDE9DC) fill, Deep Saffron (#C2551A) text. Failed — Alert Tint (#FBE4E2) fill, Alert Red (#D0342C) text. Every badge shows a word, never colour alone."

- "Build a tab strip with the NPCI forward rule: tabs at 14px 500, Slate when inactive and Ascend Indigo (#2B3990) when active. The active indicator is a 3px Ascend Indigo bar with `transform: skewX(-10deg)`, producing the brand's 80° edge, inset -4px on each side and sitting on the 1px Hairline bottom border. Roving focus on ArrowLeft/ArrowRight, full `role=tablist` / `aria-selected` / `aria-controls` wiring."

- "Design a receipt block: Surface White, 12px radius, 24px padding, `0 4px 12px rgba(19,26,77,.10)` shadow. Stack: success badge → amount at 40px Light with 55%-size Slate paise → counterparty name at 16px 500 → 1px Hairline rule → identifier rows with the key in 12px uppercase Slate at 6% tracking on the left and the value in 13px monospace Ink on the right, each with a copy affordance. The RRN is never masked. Close with a full-width primary button."

### Iteration Guide
When refining screens built with this system:
1. Work on ONE component at a time.
2. Reference named colours and hex codes ("Slate #5A6480", not "grey").
3. Count the accents. If more than one forward rule or more than one primary button appears in a viewport, neutralise one.
4. Read the numbers first. If an amount isn't in 2,2,3 grouping with two decimals and reduced-size paise, fix that before anything else.
5. Check every status carries a word, not just a colour.
6. Describe the intended feel as "institutional calm, ledger-clear" — not "modern fintech." The system is deliberately quieter than its category.
7. Default to Regular (400) for body and Medium (500) for emphasis. Never Bold.

### Known Gaps
- **Colour values are sampled, not specified.** The hex values here are matched by eye from the supplied logo artwork. The brand guideline documents no colour system. Confirm against the official brand kit — and against Pantone/CMYK builds — before print production or any statutory application.
- **Body type sizes are an extension.** The supplied typography sheet is page 1 of 2 and defines D1–D3, H1–H3 and T1 only. Body 1 (14px) and Body 2 (13px) were added because a system cannot function without them. Reconcile against page 2.
- **Dark mode is partial.** The guideline documents negative logo variants for dark backgrounds, and this system specifies a single Midnight Indigo console surface, but there is no full dark-theme token set. Treat the dark rules here as a surface treatment, not a theme.
- **No icon library is specified.** The guideline contains no iconography section. Stroke weight, corner treatment and grid size need defining before a component library ships.
- **Motion is inferred.** The guideline is a static document. The ≤200ms/reduced-motion rules here are a reasonable baseline, not brand-approved specification.
- **Product mark artwork is out of scope.** UPI, RuPay, AePS and NETC FASTag lockups are shown in the guideline at the 75% ratio but their individual construction rules are not documented here. Source all product artwork from the brand kit.
- **Logo construction is documented, not reproduced.** Clear space, minimum sizes and the four approved variations are captured in this system; the artwork itself is never redrawn in code.

## Provenance

Formalized by Open Design from candidate 926d0742-9dd3-449d-8575-8dd91b53bca3.
