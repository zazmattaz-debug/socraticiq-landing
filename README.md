# Socratic IQ — Landing Page

Static marketing landing for **Socratic IQ**, an AI textbook tutor that teaches through Socratic dialogue.

## Stack
- Plain HTML / CSS / vanilla JavaScript
- Zero framework, zero build step
- Google Fonts: EB Garamond (serif) + JetBrains Mono (nav / labels)
- Hero: Alma-Tadema-style painting (WebP, 1600w + 2400w retina)

## File structure
```
socraticiq-landing/
├── index.html          home (hero + method + contact)
├── about.html          Our Story + mission
├── why-us.html         4 differentiators + CTA
├── logo.png            full Thinker + wordmark (raw)
├── logo-thinker.png    nav logo (transparent, tinted #1A1611)
├── hero-full.webp      1600w landscape hero
└── hero-full@2x.webp   2400w retina hero
```

## Run locally
```bash
python3 -m http.server 8766
# → http://localhost:8766
```
Or any static server: `npx serve`, VS Code Live Server, etc.

## Deploy on Render
1. New → Static Site → connect this repo
2. **Build command:** *(leave blank)*
3. **Publish directory:** `.`
4. Deploy. Push to `main` to redeploy.

## Environment / integrations
- **None.** No API keys, no env vars, no backend.
- Google Fonts loaded via public CDN (no auth required).
- Contact form uses `mailto:info@socraticiq.org` — no form handler wired up. Swap the `<form action="…">` line on `index.html` if you add Formspree, Basin, or similar.

## Contact
`info@socraticiq.org` — public email on the site.
