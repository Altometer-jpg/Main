# Golden Bonds — luxury redesign

A complete visual upgrade of https://goldenbonds.uz, preserving the original
indigo/violet (`#5657A1` → violet) palette and all real content (RU), rebuilt
to a premium standard.

## What's here
- `index.html` — the entire site in one self-contained file (HTML + CSS + JS
  + fonts inlined as data URIs). Drop it on the server as the homepage.

## Highlights
- Editorial luxury typography — Cormorant Garamond (display) + Manrope (body),
  both with full Cyrillic, embedded so nothing depends on a CDN.
- Animated indigo "constellation" (canvas) in the hero and contact sections,
  echoing the brand's hexagonal bond mark. Respects `prefers-reduced-motion`.
- Smooth scroll-reveal, count-up stats, magnetic buttons, cursor glow,
  index-style services list, gradient portfolio gallery, glass contact form.
- Light + dark themes (toggle in the header); fully responsive.
- Preserved: nav, RU/UZ/EN language links, socials (IG/TG/FB), phone, email,
  working hours, all 8 services, all 10 portfolio projects (links intact),
  the request form + floating call button, and the "created by NOVAS" credit.

## Notes
- The contact/feedback forms post to `/feedback` only when served from
  `goldenbonds.uz`; wire the CSRF token server-side as in the original.
- Real event photography isn't included (the source images are hosted on the
  live site). Portfolio cards use art-directed gradient placeholders labelled
  with each real project — swap in photos via each card's background.
