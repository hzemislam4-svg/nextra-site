# Nextra — Ebru

Nextra's marketing site, built as a single self-contained file. A marbling-studio visual identity: one idea, one drop, one lift — pigment displaces, never mixes.

## Quick start

No build step. Serve the folder over HTTP and open `index.html`:

```sh
python -m http.server 8123
# then open http://127.0.0.1:8123/index.html
```

The page also opens from `file://` for a quick look, but fonts, the Formspree contact endpoint, and the GSAP CDN assume a network connection.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | The entire site: HTML, CSS, and JS inline (Ebru world, bilingual EN/AR engine, GSAP motion, canvas marbling portal, scope calculator, Formspree contact form) |
| `PRODUCT.md` | Product truth — platform, audience, positioning, honest-data rules |
| `DESIGN.md` | The committed visual system (tokens, rules, motion grammar) |
| `.impeccable/` | Design-process artifacts: direction decision, critique, live-panel sidecar (`design.json`) |
| `assets/` | Logo, OG image, portfolio preview graphics |

## Design intent

- **Ebru (marbling) world**: deep ink-green bath with separated luminous pigments — ultramarine, gold, rose, cream. Gold is the only conversion color ("The One Drop Rule").
- **No fake data**: no invented stats, clients, testimonials, or prices. Pricing cards state payment models; the calculator scores scope 1–10 and defers price to a free consultation.
- **Bilingual**: Arabic-first copy with a full English mirror, `dir="rtl"` + Cairo type for Arabic, preference persisted in `localStorage`.
- **Motion**: one authored moment (the portal comb sweep), GSAP entrance/parallax, all gated on `prefers-reduced-motion`; contact form posts to Formspree.

## History

Current state: Ebru rebuild complete and validated (syntax, structure, contrast, live motion measurements — no rebound, constant-velocity comb sweep). See `.impeccable/critique/` for the pre-rebuild analysis.
