---
name: Naufal Hanifian Portfolio
description: Industrial specification dossier for a full-stack Laravel & React systems engineer.
colors:
  blueprint-cobalt: "#1b3b8c"
  blueprint-cobalt-deep: "#132b68"
  cobalt-ink-muted: "#d7e1f7"
  cobalt-border: "#3556ab"
  signal-amber: "#d96b16"
  amber-ink: "#9c4304"
  amber-wash: "#fbf1e6"
  amber-border: "#e5b78c"
  drafting-stone: "#efece4"
  drafting-parchment: "#f7f5ef"
  drafting-stone-deep: "#e4dfd3"
  charcoal-ink: "#14161a"
  charcoal-muted: "#43464e"
  hairline-rule: "#cfc9bc"
  hairline-strong: "#9f988a"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "3.55rem"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "2.35rem"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "1.24rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Public Sans, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.58
    letterSpacing: "0em"
  label:
    fontFamily: "Azeret Mono, ui-monospace, SFMono-Regular, Consolas, monospace"
    fontSize: "0.76rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.04em"
rounded:
  sharp: "2px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "24px"
  lg: "40px"
  xl: "72px"
components:
  button-primary:
    backgroundColor: "{colors.blueprint-cobalt}"
    textColor: "{colors.drafting-parchment}"
    rounded: "{rounded.sharp}"
    padding: "11px 16px"
  button-primary-hover:
    backgroundColor: "{colors.blueprint-cobalt-deep}"
  button-secondary:
    backgroundColor: "{colors.drafting-parchment}"
    textColor: "{colors.charcoal-ink}"
    rounded: "{rounded.sharp}"
    padding: "11px 16px"
  button-secondary-hover:
    backgroundColor: "{colors.drafting-stone-deep}"
  spec-header:
    backgroundColor: "{colors.blueprint-cobalt}"
    textColor: "{colors.drafting-parchment}"
    height: "60px"
  live-site-row:
    backgroundColor: "{colors.drafting-stone}"
    textColor: "{colors.blueprint-cobalt}"
    rounded: "{rounded.sharp}"
    padding: "10px 12px"
  live-site-row-hover:
    backgroundColor: "{colors.blueprint-cobalt}"
    textColor: "{colors.drafting-parchment}"
---

# Design System: Naufal Hanifian Portfolio

## Overview

**Creative North Star: "The Production Work-Order Dossier"**

This portfolio and its companion printable CV (`cv.html`) treat software engineering proof like an architectural specification sheet and workshop work-order dossier rather than a soft SaaS marketing page. Both surfaces share warm unbleached drafting stock, full-bleed structural blueprint cobalt, sharp mechanical corners, and 1px hairline drafting structure.

It intentionally rejects both generic white-and-teal SaaS card grids and dark neon cyberpunk developer portfolios. Hierarchy comes from tonal paper stepping, crisp hairline dividers, tabular engineering metadata, and direct clickable live-system evidence.

**Key Characteristics:**
- Warm unbleached drafting-paper ground paired with full-bleed blueprint-cobalt specification bands
- Flat tonal layering and crisp 1px hairline rules instead of soft blur drop shadows
- Direct live-site proof index in the hero with concise English operational descriptors
- Asymmetric production ledger rows replacing generic equal-size project cards
- Unified visual system across both `index.html` and screen-viewed `cv.html` (crisp white A4 in `@media print`)

## Colors

The palette is anchored in physical architectural drafting stock, saturated blueprint cobalt for structural authority, high-contrast charcoal ink, and disciplined signal amber strictly for active status indicators.

### Primary
- **Blueprint Cobalt** (`blueprint-cobalt`): Owns the sticky specification header bar, primary CTA buttons, live-site hover fill, CV document toolbar/section headings, and full-bleed closing contact band.
- **Blueprint Cobalt Deep** (`blueprint-cobalt-deep`): Hover state on primary cobalt controls, mobile secondary nav bar, and high-contrast ink on parchment buttons placed inside cobalt bands.

### Secondary
- **Signal Amber** (`signal-amber`): Used strictly for 8px–9px mechanical availability indicators.
- **Amber Ink** (`amber-ink`) on **Amber Wash** (`amber-wash`): Accessible warm-amber availability strip clearing WCAG AA contrast (`5.85:1`) on light paper.

### Neutral
- **Drafting Stone** (`drafting-stone`): Primary page canvas (with 40px architectural grid lines in the hero) and screen canvas behind `cv.html`.
- **Drafting Parchment** (`drafting-parchment`): Recessed contrast surface for the right hero Production Index block, engagement band, secondary buttons, archive strip, and screen-viewed `cv.html` sheet.
- **Drafting Stone Deep** (`drafting-stone-deep`): Subtle fill for sector tags and secondary button hover states.
- **Charcoal Ink** (`charcoal-ink`) and **Charcoal Muted** (`charcoal-muted`): Primary and secondary editorial ink with AAA contrast on drafting stone.
- **Hairline Rule** (`hairline-rule`) and **Hairline Strong** (`hairline-strong`): 1px structural boundaries separating ledger rows, specification tables, and dual-track panels.

### Named Rules
**The Tinted-On-Cobalt Rule.** Secondary text on Blueprint Cobalt surfaces always uses Cobalt Ink Muted (`cobalt-ink-muted`), never neutral gray, and `:focus-visible` outlines inside cobalt containers always flip to Drafting Parchment (`drafting-parchment`).

**The Signal-Only Amber Rule.** Signal Amber appears exclusively on live availability indicators—never as decorative section fills or large headlines.

## Typography

**Display Font:** Bricolage Grotesque (with Segoe UI, system-ui fallback)
**Body Font:** Public Sans (with system sans-serif fallback)
**Label/Mono Font:** Azeret Mono (with ui-monospace, Consolas fallback)

**Character:** Expressive neo-grotesk engineering authority paired with clean editorial body copy and tabular monospace reserved strictly for dates, domains, section metadata, and stack tags.

### Hierarchy
- **Display** (800, clamp 2.3rem–3.55rem, line-height 1.05, tracking -0.03em): Opening hero thesis headline only (`text-wrap: balance`).
- **Headline** (800, clamp 1.75rem–2.35rem, line-height 1.1, tracking -0.025em): Primary section headings anchored over a 2px ink ledger bar.
- **Title** (700, 1.15rem–1.35rem, line-height 1.2): Organization names, production system titles, and dual-track engagement headings.
- **Body** (400, 1rem, line-height 1.58, max measure 58–68ch): Case-study narratives, bullet evidence, and workflow explanations.
- **Label / Mono** (500–600, 0.7rem–0.78rem, tabular numerals): Dates, domains, availability metadata, and stack pills.

### Named Rules
**The Heading-Leads Rule.** Never place an eyebrow or kicker above any `h1` or `h2`. Headings carry their own authority; availability strips sit beneath the lead copy.

**The Real-Data Mono Rule.** Azeret Mono is reserved for genuine data (dates, domains, availability tags, sequence numbers, stack pills)—never decorative header subtitles or body copy.

## Layout

Centered container (`max-width: 1200px`, `28px` desktop padding, `18px` mobile padding). The opening dossier splits asymmetrically (`1.24fr / 0.76fr`) inside a 1px vertical rail framing the thesis on the left and the tightly stacked Production Index on the right (`justify-content: flex-start`, zero dead gap). Below the fold, production systems use an asymmetric 2-column ledger (`0.34fr / 0.66fr`), followed by a 2-column split engagement matrix and a 2-column specification/process band. All multi-column regions collapse cleanly to single-column below `1024px`. Below `720px`, a dedicated `mobile-nav` strip exposes all primary anchors and `Printable CV` at `44px` minimum height, and `cv.html` adapts fluidly via `width: min(100%, 210mm)` (reverting to A4 in `@media print`).

## Elevation & Depth

No drop shadows or glass blur anywhere on `index.html` or `cv.html`. Depth and containment come strictly from tonal paper stepping (`drafting-stone` vs `drafting-parchment` vs `drafting-stone-deep`), saturated field contrast (`blueprint-cobalt`), and crisp 1px–2px structural borders.

### Named Rules
**The Zero-Blur Dossier Rule.** Depth comes from paper tone and 1px hairline structure, never from floating SaaS cards or soft drop shadows.

## Shapes

Sharp mechanical corners (`2px` radius) across every button, live-site row, badge, toolbar, and container. Icons are crisp 15×15–16×16 inline stroke SVGs (`stroke-width: 1.75`, square caps), never Unicode arrow glyphs or emoji.

## Components

### Buttons
- **Shape:** Sharp mechanical rectangle (`2px` radius, `min-height: 44px`).
- **Primary:** Solid `blueprint-cobalt` with `drafting-parchment` ink (`11px 16px` padding), darkening to `blueprint-cobalt-deep` on hover.
- **Secondary:** `drafting-parchment` with `hairline-strong` 1px border, shifting to `drafting-stone-deep` and ink border on hover. Used for `Copy Email` (backed by a shared `aria-live="polite"` status region and inline fallback) and `View Printable CV`.
- **Focus:** 2px solid outline (`blueprint-cobalt` on light grounds, `drafting-parchment` on cobalt grounds) with 2px offset.

### Navigation
- Full-bleed sticky `blueprint-cobalt` specification bar (`60px` min-height) with amber signal square, brand name + clean sans subtitle, inline desktop section links, and a role-neutral `Contact` jump (`#contact`). Below `720px`, a dark-cobalt secondary nav strip keeps `Work`, `Roles & Sprints`, `Stack`, and `Printable CV` accessible at `44px` tap height.

### Production Index Block
- Right-column hero panel on `drafting-parchment` stacking two clean groups (`gap: 20px`): clickable **Live Shipped Sites** rows (domain + 1-line English operational descriptor + `(ID)` label, full-row hover inversion to Blueprint Cobalt) above **Verified Internal Systems**, **Timezone & Response**, and **Direct Contact & Billing**.

### Production Ledger
- Hairline-separated asymmetric rows pairing organization, period, sector tag, and live domain link on the left with architectural heading (`h3`), bullet deliverables, and crisp mono stack pills on the right.

## Do's and Don'ts

### Do:
- **Do** keep every browser surface themed (cobalt `::selection`, custom stone/cobalt scrollbar, `tabular-nums` on dates/indices, visible 2px focus rings with high contrast on both light and cobalt grounds).
- **Do** keep `cv.html` visually unified with `index.html` on screen and fluid down to `390px` mobile while printing cleanly to A4.
- **Do** keep at least `44px` touch targets on mobile interactive controls and `scroll-margin-top` on anchored sections.

### Don't:
- **Don't** add eyebrows/kickers above headings, decorative monospace in brand headers, or equal-size floating SaaS cards.
- **Don't** use `justify-content: space-between` on sparse multi-block columns in a way that opens blank vertical voids.
- **Don't** hide `naufalhanifian@gmail.com` or `Copy Email` exclusively behind `mailto:` links or bottom-of-page scroll depth.
