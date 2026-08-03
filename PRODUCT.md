# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two parallel audiences on the same site (bilingual EN/AR toggle):
- Small-to-mid-size businesses in the Arab world (Arabic, RTL, Cairo font)
- International English-speaking businesses (English, Inter/Space Grotesk)

Their job: choose a reliable technology partner and start a project. They are evaluating credibility, capability, and price fairness, often from a mobile device.

## Product Purpose

Nextra (نيكسترا) is a technology services company website. It presents six services (AI, web development, accounting software, mobile apps, cloud, cybersecurity), a portfolio, a process, pricing, a cost calculator, testimonials, and a contact path. Success means the visitor trusts the capability and contacts the team (form or WhatsApp).

## Positioning

"Smart technology solutions at fair prices" — a full-stack partner covering AI, web, apps, accounting, cloud, and security under one roof, positioned for SMBs rather than enterprise-only firms. Current positioning is conceptual, not yet proven in market.

## Operating Context

- Concept/experimental project: all stats, testimonials, pricing, and project claims are **placeholders** awaiting real data before launch
- Site is a single HTML file (`index.html`) with inline CSS/JS — no build step
- Heavy use of GSAP + ScrollTrigger, canvas portal animation, tilt cards, carousel, bilingual translation system
- Contact via Formspree endpoint (`xpzvgqjb`) and WhatsApp FAB
- Bilingual persistence via localStorage, RTL support with Cairo font

## Capabilities and Constraints

- Confirmed features: hero + cinematic portal, services, about, portfolio (video cards), tech carousel, process, testimonials, pricing, cost calculator, FAQ (18 items), contact, CTA, footer
- Bilingual EN/AR with RTL layout, Arabic fonts (Cairo), English fonts (Inter, Space Grotesk)
- Videos are stock (Pixabay) placeholders; portfolio videos have play/pause interaction
- Assets folder contains only SVG images; `og-image.png` and `logo.svg` referenced in meta/JSON-LD do not exist
- Social media links currently use wrong handle ("nexaborech")
- No sitemap.xml, robots.txt, Privacy Policy, or Terms pages
- Undecided: real company name/domain may differ; real testimonials, pricing, and case studies are pending

## Brand Commitments

- Name: Nextra (نيكسترا), logo mark is an "N" on a purple rounded square
- Palette: purple `#6c3ce0`/`#8b5cf6`, teal accent `#00d4aa`, dark navy background `#0a0a1a`
- Voice: confident, futuristic, premium; bilingual (EN + AR)
- Design reference the user explicitly prizes: motionsites.ai-quality cinematic scroll effects
- User's quality bar is high; "cheap/silly" animations are rejected (a CSS gate/doorway animation was explicitly removed as "سخيف جداً")

## Evidence on Hand

- No real testimonials, case studies, client names, press, or project assets — must not be fabricated for launch
- Portfolio videos are stock placeholders from Pixabay CDN
- Contact email placeholder: hello@nextra.tech; phone placeholder: +1-555-0199; address placeholder: New York

## Product Principles

- **Cinematic quality over decoration**: every motion should feel like high-end production (motionsites.ai standard), never gimmicky
- **Bilingual by default**: EN and AR are equal citizens; RTL and Arabic typography are first-class, not afterthoughts
- **Trust through proof**: portfolio, process, and calculator exist to build credibility; claims must eventually match real evidence
- **Speed and smoothness**: single-file, lazy-loaded videos, GPU-friendly transforms, reduced-motion support
- **Lead capture is the goal**: contact form and WhatsApp are the conversion targets throughout

## Accessibility & Inclusion

- `prefers-reduced-motion` support exists (disables animations)
- Touch/coarse-pointer adjustments for cursor glow
- RTL + Arabic layout for Arab users
- No product-specific WCAG target established yet
