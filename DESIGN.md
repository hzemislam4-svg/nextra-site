---
name: Nextra — Ebru
description: "One idea, one lift to launch. A marbling studio that plans, builds, and ships software under one roof."
colors:
  ink-bath: "#0e1317"
  ink-bath-2: "#12191e"
  ink-bath-3: "#172027"
  ultramarine: "#3457c4"
  ultramarine-light: "#5b7fe0"
  gold: "#c9a33c"
  gold-light: "#ddb63f"
  rose: "#c94f7c"
  cream-ink: "#ece7db"
  ink: "#1d1710"
  muted: "#a9b0ab"
  paper: "#f4eddc"
  paper-light: "#fcf7ea"
  error: "#b3261e"
typography:
  display:
    fontFamily: "Sora, system-ui, sans-serif"
    fontSize: "clamp(2.6rem, 5.5vw, 4.4rem)"
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Sora, system-ui, sans-serif"
    fontSize: "clamp(1.9rem, 4vw, 2.9rem)"
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Sora, system-ui, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 800
  body:
    fontFamily: "Manrope, system-ui, sans-serif"
    fontSize: "1rem"
    lineHeight: 1.75
  label:
    fontFamily: "Cairo, system-ui, sans-serif"
    fontSize: "0.86rem"
    fontWeight: 700
    letterSpacing: "0.05em"
rounded:
  sm: "12px"
  md: "16px"
  lg: "18px"
  full: "99px"
spacing:
  section: "clamp(5rem, 10vw, 8rem)"
  inset: "clamp(1.25rem, 4vw, 3rem)"
  stack: "2rem"
components:
  button-primary:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "0.9rem 2.1rem"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.cream-ink}"
    rounded: "{rounded.full}"
    padding: "0.9rem 2.1rem"
  card:
    backgroundColor: "rgba(236,231,219,0.035)"
    rounded: "{rounded.lg}"
    padding: "2.25rem"
  input:
    backgroundColor: "{colors.paper-light}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.85rem 1rem"
  nav-link:
    textColor: "{colors.muted}"
  chip:
    backgroundColor: "rgba(201,163,60,0.16)"
    textColor: "{colors.gold}"
    rounded: "{rounded.full}"
    padding: "0.25rem 0.7rem"
---

# Design System: Nextra — Ebru

<!-- SCAN: extracted from D:\site\index.html after the Ebru rebuild. Tokens in the frontmatter are normative; prose explains where and why. -->

## Overview

**Creative North Star: "The Marbling Bath"**

Nextra is a marbling studio. The whole visual system is one bath of ink-green water (`#0e1317`) holding a handful of separated luminous pigments — ultramarine, gold, rose, cream. Every idea enters as a single drop, is shaped by a single comb pass, and is lifted to the paper in a single motion: "One idea, one lift to launch." Pigment displaces; it never mixes. That is the entire grammar.

The page refuses the near-black + neon + gradient-blend agency template. There are no flat fades from one hue into another, no glassmorphic cards stacked on a stock photo, no testimonial carousels with invented names. Depth comes from pigment fields floating in the bath and cream paper sheets rising above it. The interface is a sequence of *pulls*: you scroll and the comb sweeps the bath; you reach a cream paper form and that is the sheet being lifted out.

Gold is the live pigment. It is the only color used for conversion — every call to action, the primary button, the drop-mark in the logo, and the "most chosen" marker. It appears at roughly one accent per viewport; its rarity is what makes it feel like the pigment that will set.

**Key Characteristics:**
- Dark ink-green bath with separated luminous pigment fields (never blended gradients).
- Cream paper sheets (`#f4eddc`) carry only the readable and interactive — forms, the scope calculator, selected states.
- Comb hairlines and the gold drop mark repeat the marbling signature.
- One authored motion moment: the canvas comb sweep in the marbling portal, gated on `prefers-reduced-motion`.
- Sora for Latin display, Manrope for Latin body, Cairo for all Arabic — full RTL mirror.
- No fake data anywhere: no invented stats, clients, testimonials, or prices. Pricing cards state payment models ("Fixed price", "Milestone payments", "Custom scope"); the calculator scores scope 1–10 with the price deferred to a free consultation.

## Colors

Five pigments on a deep bath, plus two cream papers for lifted sheets. Every color is a field in the water or an ink on a sheet — none is used as a decorative gradient filler.

### Primary
- **Ultramarine** (`#3457c4`): the plan-and-build pigment. Service icon wells, the scroll progress bar start, parallax pigment field in the hero. A lighter sibling **Ultramarine Light** (`#5b7fe0`) carries icon strokes and contact glyphs where it must pass text-like contrast on dark.

### Secondary
- **Gold** (`#c9a33c`): the live pigment. All CTAs, primary button fill, headline accent spans, checkmarks, selected states, the "Most chosen" badge, and the drop-mark in the logo. Text on gold is ink (`#1d1710`) at ~7.8:1 contrast. **Gold Light** (`#ddb63f`) is the hover lift on primary buttons.

### Tertiary
- **Rose** (`#c94f7c`): the accent pigment for support/secondary crafts. Pigment field, third service icon, and small decorative strokes. Used at low saturation so it reads as pigment, not "pink UI".

### Neutral
- **Ink Bath** (`#0e1317`): the water. Page background and the portal bath. Variants **Ink Bath 2** (`#12191e`) and **Ink Bath 3** (`#172027`) alternate section floors and the about visual's base.
- **Cream Ink** (`#ece7db`): primary text on the bath. **Muted** (`#a9b0ab`) is secondary text on dark (~8.4:1).
- **Ink** (`#1d1710`): text on paper surfaces and on gold. **Paper** (`#f4eddc`) / **Paper Light** (`#fcf7ea`) are the lifted cream sheets (contact form, calculator summary, input fills).
- **Error** (`#b3261e`): validation text and invalid field borders on paper surfaces.

### Named Rules
**The One Drop Rule.** Gold is used for exactly one conversion accent per viewport. If a screen already has a gold CTA, nothing else on that screen competes in gold. Its scarcity is the craft.
**The Displacement Rule.** Pigment fields never merge into new hues. Overlays and radial reveals use the bath's own color (`rgba(14,19,23,…)`) or single-alpha pigment — never two pigments blended into a third color.
**The Paper Rule.** Cream paper carries only the readable and the interactive. If a surface is informational decoration, it stays in the bath; if the visitor must read or act on it, it lifts to paper.

## Typography

**Display Font:** Sora (with `system-ui, sans-serif` fallback) — Latin headings.
**Body Font:** Manrope (with fallback) — Latin body and UI.
**Label/UI Font:** Cairo (with fallback) — all Arabic text, plus uppercase micro-labels in Latin.

**Character:** Sora's slightly geometric letterforms hold the "crafted, technical" note of a studio; Manrope keeps long paragraphs comfortable; Cairo's tall, open Arabic gives RTL copy the same confident weight. The pair is austere enough to let pigment be the only decoration.

### Hierarchy
- **Display** (800, `clamp(2.6rem,5.5vw,4.4rem)`, 1.22, `-0.02em`): the hero headline only. It is the sheet — set against the bath with the drop mark.
- **Headline** (800, `clamp(1.9rem,4vw,2.9rem)`, 1.22, `-0.02em`): every section heading, centered, with a gold accent span and a pigment bar rule beneath.
- **Title** (800, `1.15rem`): card and section-sub title scale.
- **Body** (400, `1rem`, 1.75): paragraphs, muted on dark. Hero description max width ~600px.
- **Label** (700, `0.86rem`, `0.05em`, uppercase): step markers, section eyebrows, form labels (form labels are ink at ~0.78 opacity on paper).

### Named Rules
**The Cairo Rule.** When the document flips to Arabic (`dir="rtl"`), every heading and body token swaps to Cairo at the same weight ladder. Latin numerals and code remain in Manrope/Sora. Arabic is not a secondary styling pass; it is the same type system mirrored.

## Layout

Single centered column with a shared container `max-width:1200px` and inset `clamp(1.25rem, 4vw, 3rem)`. Sections breathe with `clamp(5rem, 10vw, 8rem)` vertical rhythm. The page is one downward pull through the bath:

1. Hero (100vh, centered on the bath).
2. Marbling portal (300vh wrap, `position:sticky` 100vh canvas) — the comb sweep as scroll.
3. Services (stacked ledger rows, bordered bottom hairlines).
4. About (two-column: pigment visual with floating Plan/Build/Launch chips + narrative).
5. Portfolio previews (video cards, 16/10).
6. Tech carousel (cover images, dots + arrows + swipe).
7. Process (three numbered cards).
8. Pricing (three cards, center "Most chosen").
9. Scope calculator (cream paper sheet over the bath).
10. FAQ (accordion, max-width 720px).
11. Contact (two-column: info + cream paper form).
12. CTA + footer.

Responsive: at ≤900px the nav collapses to a full-screen overlay, the about grid and contact grid go single-column, and the footer grid halves. At ≤600px the portal wrap drops to 220vh, process cards stack, and the footer stacks. RTL mirrors flex rows and repositions absolutely-placed chips via `html[dir="rtl"]` rules.

## Elevation & Depth

Depth is tonal layering of the bath plus shadows that read as "lift", not "glow". The bath is always the floor; anything that needs attention physically separates from it. Paper sheets carry the strongest shadow because they are the objects being pulled out of the water.

### Shadow Vocabulary
- **Pigment shadow** (`0 10px 34px rgba(0,0,0,.22)`): resting cards in the bath.
- **Lifted hover** (`0 16px 44px rgba(0,0,0,.28)` + `translateY(-6px)`): card hover.
- **Gold glow** (`0 10px 28px rgba(201,163,60,.26)`, hover `0 16px 40px rgba(201,163,60,.38)`): primary buttons — the only colored glow in the system.
- **Paper lift** (`0 24px 60px rgba(0,0,0,.35)`): cream paper sheets (contact form, calculator summary) floating above the bath.
- **Floating chips** (`0 12px 34px rgba(0,0,0,.3)`): Plan/Build/Launch chips drifting over the about visual.

### Named Rules
**The Flat-In-Bath Rule.** Surfaces resting in the bath are near-flat (`rgba(236,231,219,.035)` fill, hairline border). Depth appears only as response — hover, focus, or paper lift. No drop-shadow on text anywhere.

## Shapes

The form language is water and paper. Everything in the bath is rounded like pigment settling (`18px` cards, `16px` chips, `12px` inputs, `99px` full pills for buttons/badges/tags); everything a visitor presses is a pill or a circle. Icon wells are circles (`56px` service icons, `46px` contact icons) with a hairline ring. The marbling signature is the **drop mark**: a gold droplet with an N cut through it (the logo), and **comb hairlines** — 1px gradients at a slight rotate crossing the hero and sweeping the portal canvas. There are no sharp corners on interactive elements; the only right angles are the paper sheets' own corners.

## Components

### Buttons
- **Shape:** full pill (`99px` radius).
- **Primary (`.bf`):** gold fill, ink text, `0.9rem 2.1rem` padding, gold glow shadow. Hover lifts `-2px` with a stronger glow (`#ddb63f` on `.wk-play` hover); active scales to `.97`.
- **Ghost (`.bg`):** transparent, cream ink text, `1.5px` hairline border. Hover turns border and text gold.
- **Focus:** the page relies on native focus rings plus explicit focus-within shadows on interactive containers; inputs get a `3px` gold ring.

### Chips / Tags
- **Style:** gold-tinted fill (`rgba(201,163,60,.16)`) with a gold hairline border, gold text, `99px` pill, `0.25rem 0.7rem`. Used for the "Most chosen" badge, portfolio tags, and tech tags. The live dot in the hero badge pulses (the only infinite animation).

### Cards / Containers
- **Corner Style:** `18px` (`--r`).
- **Background:** translucent bath surface (`rgba(236,231,219,.035)`) with hairline border; about visual uses a pigment-field gradient over `#172027`.
- **Shadow Strategy:** pigment shadow at rest, lifted hover shadow (see Elevation).
- **Border:** `1px rgba(236,231,219,.12)`.
- **Internal Padding:** `2.25rem` (`1.6rem 1.75rem` for service rows).

### Inputs / Fields
- **Style:** paper-light fill (`#fcf7ea`) on the cream paper form, `1px` ink-hairline border (`rgba(29,23,16,.22)`), `12px` radius, `0.85rem 1rem` padding, ink text.
- **Focus:** border turns gold with a `3px` gold ring (`rgba(201,163,60,.18)`).
- **Error / Disabled:** field border and helper text turn `#b3261e`; success status uses a gold-tinted banner.

### Navigation
- Fixed top bar, transparent over the bath, gaining a translucent blur (`rgba(14,19,23,.78)` + `16px` backdrop blur) and a hairline bottom border once scrolled. Muted links turn gold on hover. The language toggle (EN/AR) is a small pill group; the active language fills gold. Below `900px` the menu becomes a full-screen overlay with large links.

### The Marbling Portal (Signature)
A `300vh` scroll wrap with a `100vh` sticky canvas. On scroll, three seeded comb passes sweep pigment across a displacement grid (ultramarine, gold, rose, cream drops on the ink bath); pointer movement draws a local comb under the cursor. The headline, badge, and CTA reveal as the last pass completes. Under `prefers-reduced-motion` the sheet renders fully combed and static, and the content is visible immediately — the interaction must never gate content.

### The Scope Calculator (Signature)
A cream paper sheet floating over the bath. Three steps — Project Type, Features & Add-ons, Support Plan — each selection is a weight bar (not a currency figure). The sheet prints a scope score on a 1–10 scale with a 10-segment scale bar and a paper note: *"Scope X/10 — exact price after a free consultation."* The gold quote button prefills the contact form with the selection and scrolls to it. No invented prices.

## Do's and Don'ts

### Do:
- **Do** treat every section as a pull through the bath: dark floor, one or two pigment accents, gold reserved for the conversion action.
- **Do** lift readable/interactive surfaces to cream paper (`#f4eddc`) when the visitor must read or act on them.
- **Do** keep pigment fields separated — overlapping fields may displace (alpha reveal) but never mix into a new hue.
- **Do** use Sora for Latin headings and Cairo for all Arabic, mirroring layout in RTL.
- **Do** respect `prefers-reduced-motion`: static combed portal, content visible immediately, no GSAP entrance or parallax, no JS smooth scroll.
- **Do** keep every conversion word in the gold pigment: CTA labels, primary buttons, accent spans.

### Don't:
- **Don't** invent data — no stats, client names, testimonials, or currency prices that were never agreed.
- **Don't** fade one pigment into another as a flat gradient; depth comes from tonal bath layers and paper lift.
- **Don't** add a second animated accent to compete with the hero badge pulse — it is the only infinite animation.
- **Don't** ship a surface with sharp corners on anything clickable; interactive geometry is pill or circle.
- **Don't** let gold appear more than once per viewport as a conversion accent — the One Drop Rule is the brand's restraint.
