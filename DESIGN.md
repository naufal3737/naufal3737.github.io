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
  terminal-slate: "#171a21"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "3.65rem"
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
    padding: "12px 20px"
  button-primary-hover:
    backgroundColor: "{colors.blueprint-cobalt-deep}"
  button-secondary:
    backgroundColor: "{colors.drafting-parchment}"
    textColor: "{colors.charcoal-ink}"
    rounded: "{rounded.sharp}"
    padding: "12px 20px"
  button-secondary-hover:
    backgroundColor: "{colors.drafting-stone-deep}"
  spec-header:
    backgroundColor: "{colors.blueprint-cobalt}"
    textColor: "{colors.drafting-parchment}"
    height: "60px"
  pipeline-stage:
    backgroundColor: "{colors.drafting-stone}"
    textColor: "{colors.charcoal-ink}"
    rounded: "{rounded.sharp}"
    padding: "10px"
  pipeline-stage-active:
    backgroundColor: "{colors.blueprint-cobalt}"
    textColor: "{colors.drafting-parchment}"
---

# Design System: Naufal Hanifian Portfolio

## Overview

**Creative North Star: "The Production Work-Order Dossier"**

This portfolio treats software engineering proof like a real industrial specification sheet and workshop work-order (SPK) dossier rather than a soft SaaS marketing page. It pairs warm unbleached drafting stock with full-bleed structural blueprint cobalt, sharp mechanical corners, and an interactive architecture walkthrough directly inside the first viewport.

It intentionally rejects both generic white-and-teal SaaS card grids and dark neon cyberpunk developer portfolios. Structure comes from 1px drafting hairlines, tonal paper layering, tabular engineering metadata, and direct live-system evidence.

**Key Characteristics:**
- Warm unbleached drafting-paper ground paired with full-bleed blueprint-cobalt specification bands
- Flat tonal layering and crisp 1px hairline rules instead of soft blur drop shadows
- Interactive architecture pipeline workbench in the hero clearly marked as simulated data
- Asymmetric production ledger rows replacing generic equal-size project cards

## Colors

The palette is anchored in physical architectural drafting stock, saturated blueprint cobalt for structural authority, high-contrast charcoal ink, and disciplined signal amber strictly for active status indicators.

### Primary
- **Blueprint Cobalt** (`blueprint-cobalt`): Owns the sticky specification header bar, primary CTA buttons, active interactive pipeline stages, active tab pills, and the full-bleed closing contact band.
- **Blueprint Cobalt Deep** (`blueprint-cobalt-deep`): Hover and pressed state on primary cobalt controls, and dark ink on parchment buttons placed inside cobalt bands.

### Secondary
- **Signal Amber** (`signal-amber`): Used strictly for 8px–9px mechanical availability indicators and active pipeline highlights.
- **Amber Ink** (`amber-ink`) on **Amber Wash** (`amber-wash`): Accessible warm-amber status strip and `INTERACTIVE DEMO` disclosure tag clearing WCAG AA contrast on light paper.

### Neutral
- **Drafting Stone** (`drafting-stone`): Primary page canvas with subtle 40px architectural grid lines in the opening hero.
- **Drafting Parchment** (`drafting-parchment`): Recessed contrast surface for the interactive architecture workbench, engagement band, secondary buttons, and technical archive strip.
- **Drafting Stone Deep** (`drafting-stone-deep`): Subtle structural fill for inspector title bars, sector tags, and secondary button hover states.
- **Charcoal Ink** (`charcoal-ink`) and **Charcoal Muted** (`charcoal-muted`): Primary and secondary editorial ink with AAA contrast on drafting stone.
- **Hairline Rule** (`hairline-rule`) and **Hairline Strong** (`hairline-strong`): 1px structural boundaries separating ledger rows, specification tables, and dual-track panels.
- **Terminal Slate** (`terminal-slate`): Dedicated dark background strictly for the live simulated JSON payload `<pre>` block inside the architecture workbench.

### Named Rules
**The Tinted-On-Cobalt Rule.** Secondary text on Blueprint Cobalt surfaces always uses Cobalt Ink Muted (`cobalt-ink-muted`), never neutral gray.

**The Signal-Only Amber Rule.** Signal Amber appears exclusively on live availability indicators, simulated-demo disclosure tags, and stage layer labels—never as decorative section fills or large headlines.

## Typography

**Display Font:** Bricolage Grotesque (with Segoe UI, system-ui fallback)
**Body Font:** Public Sans (with system sans-serif fallback)
**Label/Mono Font:** Azeret Mono (with ui-monospace, Consolas fallback)

**Character:** Expressive neo-grotesk engineering authority paired with clean civic-grade editorial body copy and tabular monospace reserved strictly for routes, dates, payload JSON, and stage indices.

### Hierarchy
- **Display** (800, clamp 2.35rem–3.65rem, line-height 1.05, tracking -0.03em): Opening hero thesis headline only (`text-wrap: balance`).
- **Headline** (800, clamp 1.75rem–2.35rem, line-height 1.1, tracking -0.025em): Primary section headings anchored over a 2px ink ledger bar.
- **Title** (700, 1.15rem–1.35rem, line-height 1.2): Organization names, production system titles, and dual-track engagement headings.
- **Body** (400, 1rem, line-height 1.58, max measure 58–68ch): Case-study narratives, bullet evidence, and workflow explanations.
- **Label / Code** (500–600, 0.7rem–0.78rem, tabular numerals): Dates, API routes, HTTP statuses, stage numbers, and JSON payloads.

### Named Rules
**The Heading-Leads Rule.** Never place an eyebrow or kicker above any `h1` or `h2`. Headings carry their own authority; availability badges sit beneath the thesis or inside metadata strips.

**The Real-Data Mono Rule.** Azeret Mono is reserved for genuine data (dates, routes, status codes, JSON, stage numbers, stack pills)—never as decorative body copy.

## Layout

Centered container (`max-width: 1200px`, `28px` desktop horizontal padding, `18px` mobile padding). The opening dossier splits asymmetrically (`1.08fr / 0.92fr`) inside a 1px vertical rail framing the thesis on the left and the interactive architecture workbench on the right. Below the fold, production systems use an asymmetric 2-column ledger (`0.34fr / 0.66fr`), followed by a 2-column split engagement matrix and a 2-column specification/process band. All multi-column regions collapse cleanly to single-column below `1024px`, while pipeline stages remain a crisp 2×2 grid across desktop and mobile.

## Elevation & Depth

No drop shadows or glass blur anywhere in the system. Depth and containment are communicated strictly through tonal paper stepping (`drafting-stone` vs `drafting-parchment` vs `drafting-stone-deep`), saturated field contrast (`blueprint-cobalt`), and crisp 1px–2px structural borders.

### Named Rules
**The Zero-Blur Dossier Rule.** Depth comes from paper tone and 1px hairline structure, never from floating SaaS cards or offset block shadows.

## Shapes

Sharp mechanical corners (`2px` radius) across every button, tab, badge, input container, and panel—echoing printed technical specification forms. Icons are crisp 16×16 inline stroke SVGs (`stroke-width: 1.75`, square caps), never Unicode arrow glyphs or emoji.

## Components

### Buttons
- **Shape:** Sharp mechanical rectangle (`2px` radius).
- **Primary:** Solid `blueprint-cobalt` background with `drafting-parchment` ink (`12px 20px` padding), darkening to `blueprint-cobalt-deep` on hover.
- **Secondary:** `drafting-parchment` surface with `hairline-strong` 1px border, shifting to `drafting-stone-deep` and ink border on hover.
- **Focus:** 2px solid outline (`blueprint-cobalt` on light grounds, `drafting-parchment` on cobalt grounds) with 2px offset.

### Navigation
- Full-bleed sticky `blueprint-cobalt` specification bar (`60px` min-height) with amber signal square, brand title, inline section links (hidden cleanly below `720px` while keeping the primary `Email Scope` button visible), and crisp bottom border.

### Interactive Architecture Workbench
- Signature hero component living on `drafting-parchment` with an explicit `INTERACTIVE DEMO · SIMULATED DATA` disclosure badge, keyboard-accessible ARIA `tablist` (Boskaos SPK & Pusher, Hospital Lab REST API, WHO Growth Mobile API), animated exponential-ease progress beam (`cubic-bezier(0.16, 1, 0.3, 1)`), 2×2 clickable stage controls, live route/status inspector bar, simulated JSON payload `<pre>`, and a `Step Full Pipeline` simulation runner.

### Production Ledger
- Hairline-separated asymmetric rows pairing organization, period, sector tag, and underlined live domain links on the left with architectural descriptions, bullet deliverables, and crisp mono stack pills on the right.

## Do's and Don'ts

### Do:
- **Do** keep every browser surface themed (cobalt `::selection`, custom stone/cobalt scrollbar, `tabular-nums` on dates/indices, visible 2px focus rings).
- **Do** label every demonstration widget explicitly as simulated data and preserve 100% factual accuracy on shipped systems.
- **Do** preserve flat tonal layering and 1px hairline dividers when adding future case studies or pages.

### Don't:
- **Don't** add eyebrows/kickers above headings or convert the production ledger back into equal-size floating SaaS cards.
- **Don't** introduce gradients, neon glow, glassmorphism, soft drop shadows, or Unicode symbols in place of drawn SVG icons.
- **Don't** invent client testimonials, star ratings, or unverified metrics.
