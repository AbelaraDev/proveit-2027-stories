# Kindhour — Brand Guide (AI-ready)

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

- **Name:** Kindhour
- **What we do:** Kestrel’s skin-care brand for creams and lotions: the kind hour before bed.
- **Family / ownership:** A Kestrel brand. “from Kestrel” always sits under the name, in Figtree Medium: Rufous on light grounds, paper white on Night Plum. The mark is the Kestrel drop shape at night.
- **ProveIt context:** Kindhour is a Kestrel brand; Kestrel’s Greenville plant is one of the three official ProveIt virtual factories.
- **Promise:** “The kind hour, before bed.” Slow, short, evening.
- **Sign-off line:** “The kind hour, before bed.”
- **Brand nouns:** the end of a long day, comfort, hands, the drop of Kestrel

## Logo

**The mark — A moon rising inside the Kestrel drop.** The family’s drop shape, at night. A full moon rises over still water, its light on the surface in three lines. Slow, kind care at the end of the day.

**Construction.** The same circle and square corner as Kestrel, at the same 90° tilt. A white horizon cuts across the full width. Above it, the moon: a circle on the drop’s centreline. Below it, three lines of moonlight, each shorter than the last.

**Wordmark.** Instrument Serif, in lowercase, with “from Kestrel” beneath in Figtree Medium. Always use the outlined artwork; never retype the name.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Kindhour_Mark_Colour.svg` |
| Horizontal | The first choice | `02-Logos/SVG/Kindhour_Horizontal_Colour.svg` |
| Stacked | Square spaces; every line centred | `02-Logos/SVG/Kindhour_Stacked_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #FAF6F4 or white | `_Colour` |
| Reverse | The brand colour #4E3558 or other dark backgrounds | `_Reverse` |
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
| Night Plum | `#4E3558` | 78, 53, 88 | The mark, dark grounds |
| Moonlight | `#FAF6F4` | 250, 246, 244 | Light backgrounds, the moon |
| Rufous | `#A4472A` | 164, 71, 42 | “from Kestrel” on light grounds only |
| Night Ink | `#2A1C30` | 42, 28, 48 | Text on light grounds |

Plum for the evening, paper white for the moon. Rufous ties it to Kestrel, used only for the endorsement.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **Instrument Serif** — The wordmark (lowercase) and headlines. Files: `05-Fonts/Instrument Serif/` (Regular and Italic, static). Web: `https://fonts.googleapis.com/css2?family=Instrument+Serif`. Licence: SIL Open Font License 1.1 (`OFL.txt`).
- **Figtree** — Body text and the “from Kestrel” line (Medium), the same in every Kestrel brand. Files: `05-Fonts/Figtree/` (variable font plus static weights in `static/`). Web: `https://fonts.googleapis.com/css2?family=Figtree`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'Instrument Serif', Georgia, serif; font-weight: 400; }
body { font-family: 'Figtree', Arial, sans-serif; font-weight: 400; color: #2A1C30; background: #FAF6F4; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Social: one plain line and the lockup, on Night Plum. The foot names the line, creams and lotions, and its maker.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Slow, short, evening.
- Gentle and kind; never clinical.

**Never**

- Never clinical or pharmaceutical, tech or AI, or hype (as for Kestrel).
- Never run down store brands.

**Lines we use**

- “The kind hour, before bed.”
- “Creams and lotions, from Kestrel.”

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
