# Culinary Collective — holding site

A single-page, responsive holding site implemented as **static HTML + CSS** with
**no JavaScript** and **no build step**. Open `index.html` directly, or serve the
folder with any static host.

```
site/
├── index.html      # the page (semantic HTML)
├── styles.css      # all styling (class-based, brand colours/fonts as CSS vars)
├── fonts/          # self-hosted Outfit Variable (woff2 + woff fallback)
└── logos/          # seven concept logos (transparent PNG)
```

## Brand fidelity

- **Typeface:** self-hosted Outfit Variable (`font-weight: 100 900`, `font-display: swap`),
  the sole typeface. System sans-serif fallback while loading.
- **Colours (only these four + black/white):** Blue `#AFE6ED`, Yellow `#EDE3AF`,
  Green `#AFEDB9`, White `#FFFFFF`, Black `#000000`. White dominant; black text on
  every pastel field. Defined as CSS custom properties in `styles.css`.
- **Section rhythm:** white hero → yellow *What We Do* → green *Concepts* → blue footer,
  with one shared vertical padding token (`--cc-section-pad-y`) so the white space is
  equal section to section.

## Behaviour

- Sticky `#AFE6ED` status banner, always visible, content sits below it (spacer), one
  line down to ~320px. No close button, no ticker, no countdown.
- Scroll-reveal is pure-CSS progressive enhancement (`animation-timeline: view()`).
  Content is fully visible by default and reveals are disabled under
  `prefers-reduced-motion` — nothing is ever hidden by motion.
- `mailto:` email link; LinkedIn opens in a new tab (`rel="noopener noreferrer"`).
  Concept cards link to each brand site in a new tab. Visible `:focus-visible` outlines
  throughout.

## Outstanding assets / TODOs (search `TODO` in the source)

- **Main Culinary Collective logo** — the brief's `Logo (1).eps` was never supplied, so
  the hero/footer use an interim bold Outfit wordmark. Drop the EPS-derived SVG into the
  two `role="img"` blocks when available.
- **Favicon** — interim plain black ring (inline SVG); final treatment pending approval.
- **Social-sharing image** — `og:image` points at `social-share.png` (not yet supplied).
- **Privacy & Cookies** destinations — footer links are `#` placeholders.
- **Analytics + cookie-consent** — to be added on the live build per the brief.
- Confirm registered company details before launch.
