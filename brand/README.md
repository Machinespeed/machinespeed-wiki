# Machinespeed brand

Official logos, marks, favicons, social assets, type, and usage rules for Machinespeed.

Machinespeed builds AI workforces that run on infrastructure companies already own. Use these assets as shipped. Do not redraw the logo or invent a new mark.

This folder is the public, publication-ready Machinespeed brand kit. Keep logo files as shipped.

## Name

- Wordmark logo stays lowercase: `machinespeed`.
- In running copy, write **Machinespeed** (capital M).
- Phrase in prose: "at machine speed" (two words) is fine; it is not the product name.

## Logo files (`assets/logo/`)

| File | Use |
|---|---|
| `machinespeed-lockup.svg` | Default lockup on dark ground |
| `machinespeed-lockup-light.svg` | Lockup on light ground (`#090909` word) |
| `machinespeed-mark.svg` | Three chrome stripes alone (avatar, favicon, close slide) |
| `machinespeed-wordmark.svg` | Word alone when the stripes are already nearby |
| `machinespeed-lockup-2400.png`, `-800.png` | Transparent raster lockup |
| `machinespeed-lockup-light-2400.png` | Lockup on `#F1F1EF` with clear space |
| `machinespeed-mark-1024.png` | Transparent raster of the stripes |

Geometry (lockup box 1650 × 199): three chrome stripes, ~14° shear, Inter Display ExtraBold word, tracking −0.037em. Clear space: one stripe width on each side. Minimum lockup width 90px; mark 16px.

## Favicons (`assets/favicon/`)

`favicon-16.png`, `favicon-32.png`, `favicon-48.png`, `apple-touch-180.png`, `android-192.png`, `android-512.png`.

## Social & LinkedIn

| File | Use |
|---|---|
| `assets/social/avatar-800.png` | Square avatar (chrome mark on `#090909`) |
| `assets/social/x-banner-1500x500.png` | X / Twitter banner |
| `assets/linkedin/linkedin-banner-1584x396.png` | LinkedIn company banner |
| `assets/linkedin/PAGE-COPY.md` | LinkedIn page copy notes |

GitHub org avatar prepared from `avatar-800.png` → `/workspace/machinespeed-org-build/mia-v1/org-avatar.png` (512×512 PNG).

## Colour

No accent colour. Colour appears only inside product screens.

| Token | Hex | Job |
|---|---|---|
| `--ground` | `#090909` | Page |
| `--card` | `#131416` | Cards / panels |
| `--line` | `#2A2C30` | Hairlines |
| `--fg` | `#F1F1EF` | Headlines / bold |
| `--soft` | `#A3A6AA` | Headline second half |
| `--body` | `#8F8F8F` | Lede |
| `--mute` | `#8A8A8A` | Notes |
| `--label` | `#6B6F73` | Mono labels |

Chrome gradient (stripes and line icons only — never on text):

```css
--chrome: linear-gradient(180deg,#DDE0E7 0%,#C0C2CE 10%,#B2B2BC 26%,#B2AAA8 41%,#B1A79E 49%,#B9AFAD 57%,#C5C3C6 72%,#B5B5BF 80%,#9FA4B7 88%,#7E859A 100%);
```

## Type

- **Inter** for body; **Inter Display** at 24pt+; **JetBrains Mono** for labels.
- Fonts: `assets/fonts/` (and `assets/fonts/web/` for web subsets).
- Headlines are regular weight; bold is for a few words, a table column, or a stat.

## Tokens & CSS

- `tokens.css`, `site.css`, `deck.css`, `canon.json` — machine-readable tokens and deck/site styles.
- Full narrative guide: `BRAND.md`. Copy patterns: `COPY-PATTERNS.md`.

## Icons & imagery

- Chrome line icons: `assets/icons/` (132px PNG squares; partner and model logos under subfolders).
- Photography / hero stills: `assets/imagery/` (refraction stills, slide ground, partner banners).
- Open Graph defaults: `assets/og/`.

## Do / Do not

| Do | Do not |
|---|---|
| Use the shipped SVG/PNG files | Redraw or retype the logo |
| Keep the chrome gradient on stripes/icons only | Put chrome on text |
| Write Machinespeed in prose | Stack side-brand jargon in a bio |
| Keep clear space around the lockup | Shrink below minimum sizes |

Contact for brand questions: matt@machinespeed.com · https://machinespeed.com
