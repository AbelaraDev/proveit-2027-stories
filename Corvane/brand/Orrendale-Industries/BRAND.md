# Orrendale Industries — Brand Guide (AI-ready)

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

- **Name:** Orrendale Industries
- **What we do:** A maker of gears, shafts and assemblies for vehicles and machines, since 1958, with fourteen plants.
- **Family / ownership:** Parent of Corvane Driveline. Each company keeps its own face; Orrendale stands behind it in one line, “an Orrendale company”, set in Barlow Medium beneath the company’s own name, in that company’s colour. Never the Orrendale mark, never navy, never larger than a third of the company’s name; below 56 px of mark height the line drops. Orrendale’s own slides and posts carry the Orrendale mark alone.
- **ProveIt context:** Orrendale owns Corvane, whose Cookeville plant is one of the three official ProveIt virtual factories.
- **Promise:** “A maker you could hand a ten-year program to.” Dependable, candid and owned. The call is made first, before a customer has to ask. Seeing a problem is not the same as acting on it: the 2027 pilot gives each serious warning an owner, a time limit and a person to call.
- **Sign-off line:** “The door is open.”
- **Brand nouns:** dale, ridge line, gear tooth, shaft, mesh, power, **dependability** (keystone), promise, schedule, **candour** (the call made first), **ownership** (a named hand acts), craft, 1958, 14 plants, partnership (bold = the three that matter most)

## Logo

**The mark — The keystone over an open door.** The O is a stone arch. Its keystone holds the arch up and drops into the bore like a shaft key. Below it, the door stands open onto a ground line: nothing between the customer and the plant.

**Construction.** The keystone’s joints run on radii to the centre of the arch, as a mason would cut them. The door is exactly as wide as the bore, so the bore becomes the door’s round head. A thin white ground line runs across the whole mark at the door’s foot.

**Wordmark.** Barlow Bold, in capitals, set beside the mark. The name’s capital height is 40% of the mark’s, centred on the arch. Always use the outlined artwork; never retype the name.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Orrendale-Industries_Mark_Colour.svg` |
| Horizontal | The first choice | `02-Logos/SVG/Orrendale-Industries_Horizontal_Colour.svg` |
| Stacked | Square spaces; every line centred | `02-Logos/SVG/Orrendale-Industries_Stacked_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #F3F1EA or white | `_Colour` |
| Reverse | The brand colour #14233B or other dark backgrounds | `_Reverse` |
| Black | One-colour printing on light backgrounds | `_Black` |
| White | One-colour use on photos or dark backgrounds | `_White` |

PNG sizes are in `02-Logos/PNG/` (the width is in the file name). Icons and favicons are in `03-Icons/`.

**Clear space.** Keep a quarter of the mark’s height clear on every side.

**Minimum size.** The mark alone below 24 px. The keystone and door hold down to 16 px. Signs: the reversed horizontal lockup on a navy panel.

**Don’ts**

- Don’t turn the mark: the keystone always stands at the top.
- Don’t stretch or squeeze it.
- Don’t fill a background with yellow: it is a signal, not a colour field.
- Don’t add shadows, outlines or effects.
- Don’t close the door or drop the ground line, don’t colour the keystone apart from the arch, don’t retype the name, and don’t put the mark on a company’s own materials.

## Colour

| Name | Hex | RGB | Use |
|---|---|---|---|
| North Star Navy | `#14233B` | 20, 35, 59 | The mark, dark backgrounds |
| Signal Yellow | `#E8B528` | 232, 181, 40 | One accent: look here, someone owns this |
| Steel | `#5D6B7E` | 93, 107, 126 | Charts, secondary text |
| Paper | `#F3F1EA` | 243, 241, 234 | Light backgrounds, reversed marks |
| Ink | `#121A26` | 18, 26, 38 | Text |

Navy reads steady and calm. Yellow is used sparingly, for what needs action, never as decoration or a background.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **Barlow** — Bold: wordmark (capitals), headlines, big numbers. Medium: body text, captions, the endorsement line. Shared with Corvane. Files: `05-Fonts/Barlow/` (static weights). Web: `https://fonts.googleapis.com/css2?family=Barlow`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'Barlow', Arial, sans-serif; font-weight: 700; }
body { font-family: 'Barlow', Arial, sans-serif; font-weight: 500; color: #121A26; background: #F3F1EA; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Title slide: Navy, the promise said plainly, the reversed lockup.
- Content slide: Paper, the honest number and where it comes from.
- Social: one line that could be said to a customer’s face. The yellow bar marks the post; the mark signs it.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Plain, candid, dependable. Never claim more than the record shows.
- Talk about the fix, not the failure.
- Set event names in capitals (PROVEIT 2027): in Barlow a capital I can read as a lowercase l.

**Never**

- No tech or AI start-up look, no boasting, no 1950s nostalgia.
- No target goes on a public slide until it is published.
- Don’t say the Board has decided on the next ten plants.

**Lines we use**

- “The supplier customers never have to chase.”
- “Seeing a problem is not the same as acting on it.”
- “One plant first. Proof before the next ten.”
- “The door is open.”

**Facts that may be used (as written, with their source)**

- On-time delivery: 96.1% (2024), 96.4% (2025), 96.7% (first nine months of 2026).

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
| `07-Guides/` | Construction, clear-space and small-size drawings |
| `design-tokens.json` | Colours, fonts and logo paths for code and AI tools |
