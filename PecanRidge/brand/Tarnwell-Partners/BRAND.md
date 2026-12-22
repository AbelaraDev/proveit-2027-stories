# Tarnwell Partners — Brand Guide (AI-ready)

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

- **Name:** Tarnwell Partners
- **What we do:** A private equity firm that owns Pecan Ridge through Tarnwell Partners Fund III.
- **Family / ownership:** Owns Pecan Ridge. Its companies keep their own names, marks, colours and type. “A Tarnwell company” appears only on Tarnwell’s own portfolio and investor slides, in words, beneath the company’s own logo; never on a company’s own posts. Fund III appears only in words (a footnote or a deal credit) and never has a mark.
- **ProveIt context:** Tarnwell owns Pecan Ridge, whose Waxahachie bakery is one of the three official ProveIt virtual factories.
- **Promise:** “We say the uncomfortable number out loud.” To investors, to a family selling its company, and to the buyer who comes after. Everything in the brand serves that.
- **Sign-off line:** “Shown as it is.”
- **Brand nouns:** tarn, well, depth, **candor**, **proof**, records, measure, **stewardship**, foundation, keystone, handover, continuity, horizon, legacy (bold = the three that matter most). A tarn is a small mountain lake; the name’s words are used for their plain meaning, with no backstory.

## Logo

**The mark — The peak, shown true in the record.** A peak above still water. Below the waterline its reflection is ruled like a ledger page: the thing as it is, written down so anyone can check it.

**Construction.** The mark sits in a square turned 45°. The waterline cuts it in half: above, the solid peak; below, its mirror, ruled in even lines. The lines are all one weight and one spacing, so they read as a record, not a fade.

**Wordmark.** Archivo set wide and in capitals. The point of the A is the peak; the W is its reflection. PARTNERS sits beneath, spaced to the name. Always use the outlined artwork; never retype it.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Tarnwell-Partners_Mark_Colour.svg` |
| Horizontal | Slides, footers, letters | `02-Logos/SVG/Tarnwell-Partners_Horizontal_Colour.svg` |
| Stacked | Covers, posts, signs | `02-Logos/SVG/Tarnwell-Partners_Stacked_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #F4F0EA or white | `_Colour` |
| Reverse | The brand colour #5E1F2C or other dark backgrounds | `_Reverse` |
| Black | One-colour printing on light backgrounds | `_Black` |
| White | One-colour use on photos or dark backgrounds | `_White` |

PNG sizes are in `02-Logos/PNG/` (the width is in the file name). Icons and favicons are in `03-Icons/`.

**Clear space.** Keep a margin a quarter of the mark’s width on every side. Nothing else enters it.

**Minimum size.** Mark: 72 px on screen, 12 mm in print, with every ruled line visible. Lockup: PARTNERS at least 12 px tall.

**Don’ts**

- Don’t turn the mark: the peak always points up.
- Don’t stretch or squeeze it.
- Don’t use gold, ever.
- Don’t add shadows, outlines or effects.
- Don’t add a sun to the water, don’t retype the name, and don’t place it on a portfolio company’s own materials.

## Colour

| Name | Hex | RGB | Use |
|---|---|---|---|
| Oxblood | `#5E1F2C` | 94, 31, 44 | The mark, dark backgrounds |
| Rose | `#C9A9A2` | 201, 169, 162 | The ruled record on Oxblood, rules |
| Deep Rose | `#A0727A` | 160, 114, 122 | Charts on Paper (Rose alone is too faint to read on a projector) |
| Paper | `#F4F0EA` | 244, 240, 234 | Light backgrounds, reversed marks |
| Ink | `#1E1719` | 30, 23, 25 | Text, one-colour printing |

Oxblood: established, never loud. Never use gold.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **EB Garamond** — Headlines. Files: `05-Fonts/EB Garamond/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=EB+Garamond`. Licence: SIL Open Font License 1.1 (`OFL.txt`).
- **Archivo** — Text and figures. Set wide, in capitals, only as the outlined wordmark. Files: `05-Fonts/Archivo/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Archivo`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'EB Garamond', Georgia, serif; font-weight: 600; }
body { font-family: 'Archivo', Arial, sans-serif; font-weight: 400; color: #1E1719; background: #F4F0EA; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Title slide: Oxblood, the lockup top left, one Rose rule.
- Content slide: Paper, the lockup in an Oxblood footer.
- Social: portrait posts at 1080 × 1350. Lead with candor in the serif; sign with the wordmark.
- Profile picture: the mark in Paper and Rose inside an Oxblood circle, 72 px and up.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Candid and exact: say the uncomfortable number, with its source.
- Measured, never loud. No hype, no superlatives.
- Where the record is not complete yet, say so (for example: “Building records a buyer can check”).

**Never**

- Never put Tarnwell’s mark on a portfolio company’s materials.
- Fund III never gets a mark.

**Lines we use**

- “We say the uncomfortable number out loud.”
- “Building records a buyer can check.”
- “The uncomfortable number.”
- “Shown as it is.”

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
