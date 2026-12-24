# Design

Premium corporate, photo-led, mobile-first. Third direction (2026-12-22); the certificate look and the plain navy version were both rejected.

## Colour
- --ink #0B1B44 (headings, solid sections), --ink-2 #071232 (hero tint, footer, menu)
- --cyan #1597D3 (brand accent: icons, numbers, links on dark); --cyan-text #0D73AA for text links on white
- --paper #F4F6FA (services, form), --line #DDE3EE, --text #172036, --muted #535D75
- No gold, no gradients except the dark photo overlays.

## Type
Hanken Grotesk (self-hosted, variable). Big headlines at weight 500 with tight tracking (-0.03 to -0.045em); hero up to 6.2rem.

## Layout
- Full-screen photo hero with dark overlay, headline bottom-left, pill buttons.
- Seven services grouped into three areas (Advice and planning, Brand and digital, Supply and logistics), each with a large photo; photos alternate sides and stick on desktop.
- Full-bleed bands: credentials (navy), watchmaker split, Black Star Square call to action.
- Phones: full-screen menu overlay, floating WhatsApp button after the hero.

## Photos
All from Unsplash (free licence), credits embedded in each webp in assets/img. Swap in real company photos when available.

## Motion
Hero: headline words rise in, then subline, buttons and facts (all done by about 1.3s); hero photo settles and drifts with scroll. Section headings rise word by word. Photos unclip, then parallax gently (individual scale/translate properties, rAF scroll loop). Service-name marquee before Services. Service and promise icons draw in; list rows stagger. Credentials numbers roll into place. Step lines draw across. Header tucks on scroll down, returns on scroll up; cyan progress line at the top. Desktop buttons lean toward the cursor; phone WhatsApp button pulses. Everything off under prefers-reduced-motion.

## Logo
From the client's CorelDRAW PDF (Downloads/Peculiar solutions logo.pdf), converted to SVG and cropped.
- assets/logo-full.svg (royal blue #00339B + cyan #1096CD), assets/logo-full-white.svg (white + cyan, used on dark header and footer)
- assets/logo-mark.svg / logo-mark-white.svg (PS mark only; favicon), assets/apple-touch-icon.png
- Site accent --cyan matches the logo cyan #1096CD.
