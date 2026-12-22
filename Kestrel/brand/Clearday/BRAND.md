# Clearday — Brand Guide (AI-ready)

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

- **Name:** Clearday
- **What we do:** Kestrel’s skin-care brand for cleansers and liquids: the morning wash.
- **Family / ownership:** A Kestrel brand. “from Kestrel” always sits under the name, in Figtree Medium: Rufous on light grounds, paper white on Clearday Blue. The mark is the Kestrel drop shape at sunrise.
- **ProveIt context:** Clearday is a Kestrel brand; Kestrel’s Greenville plant is one of the three official ProveIt virtual factories.
- **Promise:** “The morning wash, made simple.” Light, short, morning.
- **Sign-off line:** “The morning wash, made simple.”
- **Brand nouns:** the morning wash, warmth, the bathroom shelf, the drop of Kestrel

## Logo

**The mark — A sun coming up inside the Kestrel drop.** The family’s drop shape, at sunrise. A sun clears the horizon, its rays cut into the drop in white. The morning, the wash, a clean start.

**Construction.** The same circle and square corner as Kestrel, at the same 90° tilt. A white horizon cuts across the full width. Above it, a half sun and five rays inside a solid rim, so the drop keeps its edge. The middle rays are heavier.

**Wordmark.** Instrument Sans Medium, in lowercase, with “from Kestrel” beneath in Figtree Medium. Always use the outlined artwork; never retype the name.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Clearday_Mark_Colour.svg` |
| Horizontal | The first choice | `02-Logos/SVG/Clearday_Horizontal_Colour.svg` |
| Stacked | Square spaces; every line centred | `02-Logos/SVG/Clearday_Stacked_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #F6FAFC or white | `_Colour` |
| Reverse | The brand colour #3A87BC or other dark backgrounds | `_Reverse` |
| Black | One-colour printing on light backgrounds | `_Black` |
| White | One-colour use on photos or dark backgrounds | `_White` |

PNG sizes are in `02-Logos/PNG/` (the width is in the file name). Icons and favicons are in `03-Icons/`.

**Clear space.** A quarter of the mark’s height clear on every side.

**Minimum size.** The horizon reads down to 24 px. Below that, use the Kestrel mark.

**Don’ts**

- Don’t turn the mark: the horizon stays level.
- Don’t stretch or squeeze it.
- Don’t mirror it: the square corner stays top right.
- Don’t recolour it, or swap colours with a sister brand.
- Don’t drop “from Kestrel”, retype the name, or set it beside another company’s mark.

## Colour

| Name | Hex | RGB | Use |
|---|---|---|---|
| Clearday Blue | `#3A87BC` | 58, 135, 188 | The mark, dark grounds |
| Deep Blue | `#2C6F9E` | 44, 111, 158 | Text on light grounds, backgrounds |
| Rufous | `#A4472A` | 164, 71, 42 | “from Kestrel” on light grounds only |
| Morning Paper | `#F6FAFC` | 246, 250, 252 | Light backgrounds |

Blue for water and a clear sky. Rufous ties it to Kestrel, used only for the endorsement. Use one blue per surface as a background.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **Instrument Sans** — The wordmark (Medium, lowercase), headlines, body text. Files: `05-Fonts/Instrument Sans/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Instrument+Sans`. Licence: SIL Open Font License 1.1 (`OFL.txt`).
- **Figtree** — Medium: the “from Kestrel” line, the same in every Kestrel brand. Files: `05-Fonts/Figtree/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Figtree`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'Instrument Sans', Arial, sans-serif; font-weight: 600; }
body { font-family: 'Instrument Sans', Arial, sans-serif; font-weight: 400; color: #2C6F9E; background: #F6FAFC; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Social: one plain line and the lockup, on Clearday Blue. The foot names the line, cleansers and liquids, and its maker.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Light, short, morning.
- Simple and fresh; never clinical.

**Never**

- Never clinical or pharmaceutical, tech or AI, or hype (as for Kestrel).
- Never run down store brands.

**Lines we use**

- “The morning wash, made simple.”
- “Cleansers and liquids, from Kestrel.”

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
| `06-Templates/` | A social post example (PNG and SVG) |
| `07-Guides/` | Construction, clear-space and small-size drawings |
| `design-tokens.json` | Colours, fonts and logo paths for code and AI tools |
