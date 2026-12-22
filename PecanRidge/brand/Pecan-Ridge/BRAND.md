# Pecan Ridge — Brand Guide (AI-ready)

> Fictional brands designed by Abelara for our ProveIt 2027 demo, based on the three official virtual factories provided by ProveIt.

This file is the brand book in plain text, written so a person or an AI model can follow it exactly. When this file and a picture disagree, follow this file. Use only the assets in this package.

## Rules for AI tools (read first)

1. Never draw, type or recreate the logo. Always place a file from `02-Logos/` (SVG preferred).
2. Use only the hex colours listed below. Do not invent tints or new colours.
3. Use only the listed fonts (all free Google Fonts). Use the weights given.
4. Keep the clear space and minimum sizes. Never stretch, rotate, mirror, recolour or add effects to the logo.
5. Write in the brand voice below, and respect every “Never” line.
6. These are fictional brands made for a ProveIt 2027 demo. Do not present them as real companies, and do not invent facts, figures or quotes about them.

## Who we are

- **Name:** Pecan Ridge
- **What we do:** Bakes the bread and buns a family buys every week, overnight and close to home, in nine bakeries across Texas, the Plains and the Gulf coast. Baking since 1961, founded in North Texas.
- **Family / ownership:** Owned by Tarnwell Partners. Pecan Ridge keeps its own name, mark, colours and type; Tarnwell never appears on Pecan Ridge materials.
- **ProveIt context:** Pecan Ridge’s Waxahachie bakery is one of the three official ProveIt virtual factories.
- **Promise:** “No shelf goes empty because of us.” Older than any owner, and still how every bakery judges a day’s work. Everything in the brand serves it.
- **Sign-off line:** “Baking since 1961.”
- **Brand nouns:** pecan, ridge, **North Texas**, 1961, family, sunrise, horizon, loaf, pecan roll, oven, night shift, **morning**, **full shelf**, kitchen table (bold = the three that matter most)

## Logo

**The mark — The pecan, the ridge and the sunrise.** A pecan, for the name. A ridge and a furrow cut across its shell, for North Texas land. The sun rising over its shoulder, for the morning every shelf must be full.

**Construction.** The shell is where two equal circles overlap, tilted 14° so it reads as a nut. The sun is one more circle. A single cut width carves the ridge, the furrow and the gap around the sun; every line in the system takes its weight from that cut.

**Wordmark.** Fraunces ExtraBold with its SOFT axis at full, so the letters share the mark’s rounded cuts. The dot of the i is the sun, in Sunrise orange. Always use the outlined artwork; never retype the name.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Pecan-Ridge_Mark_Colour.svg` |
| Horizontal | Slides, footers, headers | `02-Logos/SVG/Pecan-Ridge_Horizontal_Colour.svg` |
| Stacked | Posts, covers, signs | `02-Logos/SVG/Pecan-Ridge_Stacked_Colour.svg` |
| Badge | Things people keep: aprons, caps, stickers, anniversaries. Use it large; everywhere else sign with a lockup. | `02-Logos/SVG/Pecan-Ridge_Badge_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #F7F0E1 or white | `_Colour` |
| Reverse | The brand colour #6E3B1F or other dark backgrounds | `_Reverse` |
| Black | One-colour printing on light backgrounds | `_Black` |
| White | One-colour use on photos or dark backgrounds | `_White` |

PNG sizes are in `02-Logos/PNG/` (the width is in the file name). Icons and favicons are in `03-Icons/`.

**Clear space.** Keep a margin as wide as the sun on every side. Nothing else enters it.

**Minimum size.** Mark: 72 px on screen, 12 mm in print. Horizontal lockup: wordmark at least 28 px tall on a slide, so the sun dot stays visible.

**Don’ts**

- Don’t straighten or turn the mark: the 14° tilt is part of it.
- Don’t stretch or squeeze it.
- Don’t fill a page with Sunrise orange.
- Don’t add shadows, outlines or effects.
- Don’t retype the name in another font, and don’t move the sun.

## Colour

| Name | Hex | RGB | Use |
|---|---|---|---|
| Pecan | `#6E3B1F` | 110, 59, 31 | The shell, dark backgrounds |
| Sunrise | `#F08A24` | 240, 138, 36 | The sun only, plus one rule or word |
| Flour | `#F7F0E1` | 247, 240, 225 | Light backgrounds, reversed marks |
| Crust | `#2A1D16` | 42, 29, 22 | Text, one-colour printing |

Keep Sunrise small: the sun, a rule line, three words at most. A page of orange turns Pecan Ridge into a sweet wrapper.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **Fraunces** — Headlines: ExtraBold, sentence case, short. Also the wordmark (outlined). Files: `05-Fonts/Fraunces/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Fraunces`. Licence: SIL Open Font License 1.1 (`OFL.txt`).
- **Inter** — Body, labels and numbers: Regular and SemiBold. Files: `05-Fonts/Inter/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Inter`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'Fraunces', Georgia, serif; font-weight: 800; }
body { font-family: 'Inter', Arial, sans-serif; font-weight: 400; color: #2A1D16; background: #F7F0E1; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Title slide: Pecan background, Flour text, one orange rule.
- Content slide: Flour background, the lockup in a Pecan footer.
- Social: portrait posts at 1080 × 1350. Lead with the promise; sign with the stacked lockup.
- Profile picture: the mark reversed in a Pecan circle, 72 px and up.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Plain, warm and practical: a bakery talking to the people who stock and buy its bread.
- Sentence case. Short headlines.
- Lead with the promise: full shelves, every morning.

**Never**

- Never call the brands or companies real.
- No sweet-wrapper styling: Sunrise stays an accent.

**Lines we use**

- “No shelf goes empty because of us.”
- “Seeing a warning isn’t enough.”
- “A warning needs an owner.”
- “Baking since 1961.”

## Event

PROVEIT 2027 · February 9–12, 2027 · Hilton Anatole, Dallas, Texas · Booth 16. Source: the ProveIt conference website (proveitconference.com).

## Credit line

Use on any piece that leaves the team: “Fictional brands designed by Abelara for our ProveIt 2027 demo, based on the three official virtual factories provided by ProveIt.”

## Files in this package

| Folder | Contents |
|---|---|
| `01-Brand-Book/` | The full brand book as a PDF. |
| `02-Logos/` | Mark and lockups in SVG and PNG: Colour, Reverse, Black, White |
| `03-Icons/` | App icons, social avatar, favicons (.ico, .svg, .png) |
| `04-Colour/` | Palette as CSS, JSON, Adobe .ase and a swatch sheet |
| `05-Fonts/` | Google Fonts used by the brand, with their licences |
| `06-Templates/` | Slide and social post examples (PNG and SVG) |
| `07-Guides/` | The construction drawing |
| `design-tokens.json` | Colours, fonts and logo paths for code and AI tools |
