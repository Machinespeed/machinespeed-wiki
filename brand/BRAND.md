# machinespeed brand guide

> **Name update (Dec 10, 2026):** in all copy, write **Machinespeed** (capital M). The lowercase wordmark logo stays as it is. Where this guide says to write "machinespeed" in lowercase, the logo rule still applies; the copy rule is superseded.


The design canon is Matt's partner deck (Dec 2026): `canon/decks/partner.html` -> `decks/partner.pdf`.
This file is the same guide as `decks/brand.pdf`, as text. An agent can read it in one pass.
Values come from `brand/tokens.css` and `brand/deck.css`. Machine-readable copy: `brand/canon.json`.
Facts, offer, pricing and copy: `canon/FACTS.md`. How to make a deck or a page: `TEMPLATE.md`.

The look has no colour: a near-black ground, off-white and greys, chrome stripes, chrome line icons,
regular-weight two-tone headlines and mono labels.

## 1. Name

`machinespeed`: one word, lowercase, upright, one weight. Set it the same way in a headline, in a sentence and in the logo.

| Do | Do not |
|---|---|
| machinespeed | machine*speed* (italic) |
| The machinespeed harness | **machine**speed (two weights) |
| machinespeed adds scale on that stack. | MachineSpeed |
| Let us run your business at machine speed. | Machine Speed (as the name) |

"At machine speed", two words, is a phrase Matt uses in running text. It is not the name.

## 2. Logo

Three chrome stripes, then the word. Use the files. Do not redraw or retype the logo.

| File | Use |
|---|---|
| `brand/logo/machinespeed-lockup.svg` | Default. On the dark ground. |
| `brand/logo/machinespeed-lockup-light.svg` | On a light ground. The word is `#090909`. |
| `brand/logo/machinespeed-mark.svg` | The stripes alone: a square space, favicon, avatar, the close slide. |
| `brand/logo/machinespeed-wordmark.svg` | The word alone, where the stripes are already near. |
| `brand/logo/machinespeed-lockup-2400.png`, `-800.png` | Transparent raster, for tools that take no SVG. |
| `brand/logo/machinespeed-lockup-light-2400.png` | On `#F1F1EF`, with the clear space included. |
| `brand/logo/machinespeed-mark-1024.png` | Transparent raster of the stripes. |

Geometry (lockup box 1650 x 199 units):

| | |
|---|---|
| Stripes | Three. As tall as the ascender of the word (156 units). Each is 40.5 wide, 72.5 apart. |
| Shear | About 14° to the right. |
| Word | Inter Display ExtraBold, upright, one colour, tracking −0.037em. Drawn as outlines. |
| Word colour | `#F1F1EF` on dark, `#090909` on light. |
| Clear space | One stripe width on each side (about 2.5% of the lockup width). |
| Minimum width | Lockup 90px. Mark 16px. |
| On a slide | Top right, 102.3pt wide. `deck.css` draws it. Do not add it. |

Rebuild the SVGs: `python3 brand/logo/src/make_logo.py path/to/InterDisplay-ExtraBold.ttf`.
Rebuild every PNG (logo, favicons, avatar, banners): `sh brand/logo/src/render.sh` (needs Chrome).

## 3. Chrome

Chrome is the one metal. It appears on the three stripes and on the line icons. It never appears on text.

```css
--chrome: linear-gradient(180deg,#DDE0E7 0%,#C0C2CE 10%,#B2B2BC 26%,#B2AAA8 41%,#B1A79E 49%,#B9AFAD 57%,#C5C3C6 72%,#B5B5BF 80%,#9FA4B7 88%,#7E859A 100%);
```

The gradient runs from the top of a stripe to its foot. The logo SVGs carry the same ten stops.

## 4. Colour

There is no accent colour. Colour appears only inside product screens (`canon/figures/`), where a status dot keeps the colour of the product.

| Token | Hex | Job |
|---|---|---|
| `--ground` | `#090909` | The page |
| `--card` | `#131416` | Every card and panel |
| `--inset` | `#0A0A0A` | Product-screen panels |
| `--line` | `#2A2C30` | Hairlines, footer rule, outlined cards |
| `--fg` | `#F1F1EF` | Headline first half, card titles, bold |
| `--soft` | `#A3A6AA` | Headline second half |
| `--body` | `#8F8F8F` | The lede |
| `--mute` | `#8A8A8A` | Card body, notes |
| `--dim` | `#808080` | Small card body |
| `--label` | `#6B6F73` | Mono labels, the page tag |
| `--label-hi` | `#979DB1` | Mono label inside a card |
| `--dot` | `#B6B9C6` | Bullets, pill dots |

## 5. Type

Inter for words. Inter Display for 24pt and more. JetBrains Mono for labels. Files: `brand/fonts/`.
Sizes are in pt on a slide of 960 x 540pt.

| Role | Font | Size / line | Tracking | Colour |
|---|---|---|---|---|
| Label | JetBrains Mono, uppercase | 10 / 14 | +0.2em | `--label` |
| Headline | Inter Display Regular, two-tone | 28 / 32 | −0.0215em | `--fg`, then `--soft` in a `<span>` |
| Lede | Inter Regular | 13 / 20.3 | −0.0012em | `--body`; bold is `--fg` |
| Card title | Inter Regular | 15 / 20 (14 to 16) | −0.016em | `--fg` |
| Card body | Inter Regular | 11 / 17.2 (10.5 to 11.5) | 0 | `--dim` |
| Footer | Inter Regular | 12 / 16 | 0 | `--mute`; bold is `--fg` |
| Stat | Inter Display Bold | 28 / 32 | −0.024em | `--fg` |
| Stat caption | JetBrains Mono | 9 / 12.45 | 0 | `--mute` |
| Cover tagline | Inter Display Regular | 24 / 28.8 | +0.007em | `--mute` |
| Close headline | Inter Display Regular | 42 / 47.9 | −0.03em | `--fg` |

- Headlines are regular weight. Bold (700) is only for a few words in a sentence, a table column or a stat.
- Do not write text under 9pt, except inside a figure. (The page tag and the pill are 8pt mono. `deck.css` draws them.)
- If the text does not fit at these sizes, cut words or split the slide. Never shrink type.

## 6. Slide anatomy

A slide is 960 x 540pt. Order: label, headline, lede, one block, footer.

| Measure | Value |
|---|---|
| Margins | 54pt left and right. Top padding 44.1pt. Bottom padding 75.7pt. |
| Label baseline | 54.6pt from the top |
| Headline | First baseline at 101.9pt. One or two lines. Max width 760pt. |
| Lede | 8.1pt under the headline. Three lines at most. Max width 600pt. |
| Block | 19.4pt under the lede (228.8pt with a three-line lede), or 29.5pt under the headline. Ends at 464.3pt. The grid stretches to there. |
| Footer rule | 483.8pt from the top, 0.74pt, `--line` |
| Footer | One short line at 493.5pt, left. Max width 650pt. |
| Page tag | Right, under the rule: `<tag> | <page>`. Set the tag once: `<body style='--tag:"machinespeed"'>`. |
| Logo | Top right, 48.7pt from the top, 102.3pt wide. |

`deck.css` draws the logo, the footer rule and the page tag. A slide holds only its own content.

## 7. Parts

Use only the parts in `TEMPLATE.md` (all in `brand/deck.css`). Copy the markup from `canon/decks/partner.html`.

- Cover, close
- Card grid `.grid.c2` to `.c5` of `.card`; `.compact` and `.keyed` (mono key beside the icon); `.steps` (numbered)
- Lists `ul.dots`, `ul.dots.plain`, `ul.dash`
- `.pill` and `.pill.status`: the only badge
- `.stat` with `.cap`; tables in a card; `table.kv`
- `.cols` (text and figure, layer rows and a `.rule-l` side column), `.tiles`, `.board`, `.matrix`, `.three`, `.person`, `.shift`

Cards: flat `#131416`, 4.3pt corners, no border, no shadow. Three to six on a slide. The one outlined card is `.card.line`.
Spacing knobs on a grid: `--pt`, `--gt`, `--gb`. Title size: `t14` or `t16`.
If a slide needs something new, build it from the same tokens and put the CSS in a short `<style>` block in that deck.

## 8. Icons

Chrome line icons, one for each card: `brand/icons/*.png` (132px squares, transparent). Partner logos: `brand/icons/partners/`.

```html
<img class="ico" src="../../brand/icons/key.png" alt="">
```

Add one from the Phosphor set (regular weight): `python3 tools/icon.py <phosphor-name>[:<file-name>]`.
`decks/brand.pdf` page 9 shows every icon with its name.

## 9. Figures and imagery

- **Figures and product screens:** `canon/figures/*.png`. Draw a figure with the template parts when you can. To lift one from a PDF as a PNG: `python3 tools/figure.py deck.pdf PAGE X Y W H canon/figures/name.png`. Colour is allowed only here.
- **Cover:** `brand/imagery/refraction-burst-3840.jpg`. **Close:** `refraction-close-3840.jpg`. **Every other slide:** `slide-ground-2400.jpg`.
- **Team:** `brand/imagery/team/`. Real photos, greyscale, in a circle.
- No stock photos. No stock people. No emoji.

## 10. Voice

Keep Matt's words. The canon lines are in `canon/FACTS.md`, "What we say":

| | Canon line |
|---|---|
| Cover | Your company on autopilot. |
| Sub | We upgrade the infrastructure and data you already own to agent fleets that cut headcount, OpEx and risk. |
| Approach | We run your workflows on the models, data and compute you already own. |
| Promise | Target, not a guarantee: roughly halve AI-related cost, measured against the audit baseline. |
| Stack | A harness, an environment and a knowledge layer, running on infrastructure you own. |
| Lock-in | Any model, any cloud, no token markup and no lock-in. |
| Close | Let us run your business at machine speed. |

Rules:

1. Answer first. The headline is the point of the slide.
2. Plain words. Name the thing: models, keys, tools, budgets.
3. One point per slide.
4. Numbers carry their source in the footer, in one short line (`Source: Gartner, June 2025`).
5. Do not add caveats, badges or hedges that Matt did not write. The caveats that are required are in `canon/FACTS.md`.

Patterns for emails, posts and proposals: `brand/COPY-PATTERNS.md`.

## 11. Never

- An italic "speed", or two weights in the name
- "MachineSpeed" or "Machine Speed" as the name
- Gradients on text
- Accent colours (no green, no amber, no brand colour)
- Card borders (except `.card.line`) and shadows or glows
- Type under 9pt
- Emoji
- Stock photos
- A redrawn logo, or an endorsement line under it

## 12. Files

```
canon/      WHAT we say         FACTS.md, one file per deck, the site pages, figures
brand/      HOW it looks        tokens.css, deck.css, site.css, logo, icons, imagery, fonts
build.py    canon + brand  ->   decks/<name>.pdf  and  public/ (the website)
```

| Path | What |
|---|---|
| `brand/tokens.css` | Colours, chrome, font stacks. Change a value here. |
| `brand/deck.css` | The deck template: every part and measure |
| `brand/site.css` | The same tokens and parts, sized for a browser |
| `brand/canon.json` | The tokens for machines. It must match `tokens.css`. |
| `brand/BRAND.md` | This file |
| `brand/COPY-PATTERNS.md` | Patterns for emails, posts and proposals |
| `brand/logo/` | Logo SVGs and PNGs. `src/` has the scripts that make them. |
| `brand/icons/` | Chrome line icons; `partners/` for partner logos |
| `brand/imagery/` | The two bursts, the slide ground, team photos |
| `brand/fonts/` | Inter, Inter Display, JetBrains Mono (open licences) |
| `brand/favicon/` | `favicon-16/32/48.png`, `apple-touch-180.png`, `android-192.png`, `android-512.png` |
| `brand/social/` | `avatar-800.png` (safe for a circle crop), `x-banner-1500x500.png` |
| `brand/linkedin/` | `linkedin-banner-1584x396.png`, `PAGE-COPY.md` |
| `canon/decks/brand.html` | The source of `decks/brand.pdf` |

Build and check:

```sh
python3 build.py --check                      # self-test of the include step
python3 build.py --pdf brand                  # writes decks/brand.pdf (no name: every deck)
pdftoppm -r 80 -png decks/brand.pdf /tmp/p    # then look at each page
```

## One-shot prompt

Paste this above a request in any AI tool.

```
You make material for machinespeed. Follow these rules exactly.

NAME: "machinespeed". One word, lowercase, upright, one weight. Never italic, never two
weights, never "MachineSpeed" or "Machine Speed". "At machine speed" (two words) is only a
phrase in a sentence.

LOOK: no colour. Ground #090909. Cards flat #131416 with 4pt corners, no border, no shadow.
Text: off-white #F1F1EF, greys #A3A6AA, #8F8F8F, #8A8A8A, #808080, label grey #6B6F73.
Hairlines #2A2C30. No accent colour, no green, no amber, no gradient on text. Colour
appears only inside screenshots of the product.

LOGO: three chrome stripes sheared about 14 degrees, then the word in Inter Display
ExtraBold. Use the supplied logo file. Do not redraw it. Chrome (a grey metal gradient,
#DDE0E7 to #7E859A, top to foot) is only for the stripes and for line icons.

TYPE: Inter; JetBrains Mono for labels. On a 960 x 540pt slide: label 10pt mono uppercase
with +0.2em tracking; headline 28pt REGULAR weight, first half off-white and second half
grey #A3A6AA, one or two lines; lede 13pt grey, three lines at most; card title 15pt
regular; card body 11pt grey; footer 12pt, one short line. Nothing under 9pt. If the text
does not fit, cut words or split the slide.

SLIDE: 54pt side margins. Order: mono label, headline, lede, ONE block (3 to 6 cards, or
one table, or one figure) that fills down to a hairline footer rule, then a one-line
footer. Logo small at top right. One chrome line icon per card.

VOICE: answer first. Plain words. One point per slide. Numbers carry their source in the
footer. Keep these lines word for word:
"Your company on autopilot."
"We upgrade the infrastructure and data you already own to agent fleets that cut
headcount, OpEx and risk."
"We run your workflows on the models, data and compute you already own."
"Any model, any cloud, no token markup and no lock-in."
"Let us run your business at machine speed."
Do not add hedges or caveats. Do not invent numbers, prices or customers.

NEVER: emoji, stock photos, badges, glows, shadows, card borders, coloured accents.
```
