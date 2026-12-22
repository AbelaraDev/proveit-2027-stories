# Corvane Driveline — Brand Guide (AI-ready)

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

- **Name:** Corvane Driveline
- **What we do:** Transmission gears, shafts and the assemblies that join them, made by 82 people under one roof in Cookeville, Tennessee. Quiet-running and noise-tested.
- **Family / ownership:** An Orrendale company. Corvane first; Orrendale behind it in one line, “an Orrendale company”, in Barlow Medium beneath CORVANE, in Corvane’s own colour, about a third of the name’s size. Never Orrendale’s mark or navy. Below 56 px of mark height the line drops and Corvane stands alone.
- **ProveIt context:** Corvane’s Cookeville plant is one of the three official ProveIt virtual factories.
- **Promise:** “The small plant that agreed to be tested in the open.” One roof, honest, owned. Follow-through, not polish. A warning needs an owner: from the 2027 pilot, serious warnings reach a named leader, and repairs are checked.
- **Sign-off line:** “Made under one roof. Told straight.”
- **Brand nouns:** vane (which way the wind really blows), core, gear, shaft, **assembly**, quiet, life, **ownership**, proof, **trust**, Cookeville, one roof, small, the record (bold = the three that matter most)

## Logo

**The mark — A C that is a part.** A heavy C, three square teeth on its back, a shaft at its heart. The C, the gear and the shaft are one assembly: what Cookeville makes, under one roof.

**Construction.** The C is one thick arc around a single centre, open to the right. Three square teeth sit on its back, set on radii from that centre, so they read as machined, not drawn. The shaft is a solid circle at the same centre: everything turns on one axis.

**Wordmark.** Barlow Bold, in capitals, set beside the mark, with “an Orrendale company” beneath in Barlow Medium. Always use the outlined artwork; never retype the name.

**Lockups and when to use them**

| Lockup | Use for | File (SVG) |
|---|---|---|
| Mark | Icons, avatars, small spaces | `02-Logos/SVG/Corvane-Driveline_Mark_Colour.svg` |
| Horizontal | The first choice; name and endorsement centre together on the mark | `02-Logos/SVG/Corvane-Driveline_Horizontal_Colour.svg` |
| Stacked | Square spaces; every line centred | `02-Logos/SVG/Corvane-Driveline_Stacked_Colour.svg` |

**Versions** (every lockup comes in all four; true transparent backgrounds)

| Version | Use on | File suffix |
|---|---|---|
| Colour | Light backgrounds: #F4F1E8 or white | `_Colour` |
| Reverse | The brand colour #355E4E or other dark backgrounds | `_Reverse` |
| Black | One-colour printing on light backgrounds | `_Black` |
| White | One-colour use on photos or dark backgrounds | `_White` |

PNG sizes are in `02-Logos/PNG/` (the width is in the file name). Icons and favicons are in `03-Icons/`.

**Clear space.** Keep a quarter of the mark’s height clear on every side.

**Minimum size.** The C and its teeth hold at 16 px. The endorsement drops below 56 px of mark height. Signs: the reversed horizontal lockup on a green panel, endorsement included.

**Don’ts**

- Don’t turn the mark: the C always opens to the right.
- Don’t stretch or squeeze it.
- Don’t use Orrendale’s navy: Corvane wears its own green.
- Don’t add shadows, outlines or effects.
- Don’t add more teeth (it becomes a cartoon gear), don’t retype the name, and don’t put Orrendale’s mark beside Corvane’s.

## Colour

| Name | Hex | RGB | Use |
|---|---|---|---|
| Machine Green | `#355E4E` | 53, 94, 78 | The mark, dark backgrounds |
| Cream | `#E9E3D3` | 233, 227, 211 | Rules and accents on green |
| Sage | `#7C8B82` | 124, 139, 130 | Charts, secondary marks |
| Paper | `#F4F1E8` | 244, 241, 232 | Light backgrounds |
| Ink | `#1C2420` | 28, 36, 32 | Text, one-colour printing |

The green of old machine tools: practical, steady, never slick. On the floor green means “running”, so copy about problems stays plain.

Files: `04-Colour/` (CSS variables, JSON, Adobe .ase swatches, a swatch sheet) and `design-tokens.json`.

## Typography

- **Barlow** — Bold: wordmark (capitals), headlines, big numbers. Medium: body text, captions, the endorsement line. Shared with Orrendale. Files: `05-Fonts/Barlow/` (static weights). Web: `https://fonts.googleapis.com/css2?family=Barlow`. Licence: SIL Open Font License 1.1 (`OFL.txt`).

CSS:
```css
h1, h2, h3 { font-family: 'Barlow', Arial, sans-serif; font-weight: 700; }
body { font-family: 'Barlow', Arial, sans-serif; font-weight: 500; color: #1C2420; background: #F4F1E8; }
```

Set event names in capitals in eyebrows, footers and posts: **PROVEIT 2027** (in several of these fonts a capital I reads like a lowercase l).

## Layouts

- Title slide: Green, what the plant is changing, the reversed lockup.
- Content slide: big numbers, labelled as targets, not results.
- Social: a few short lines in the plant’s own voice. The rule marks the post; the lockup signs it, endorsement included.

Ready-made examples are in `06-Templates/`.

## Voice and copy

- Said the way the floor says it: short, plain, honest.
- Say what the plant does and what it is still fixing, never more.
- Set event names in capitals (PROVEIT 2027): in Barlow a capital I can read as a lowercase l.

**Never**

- Never slick, boastful, software or AI, a cartoon gear, or dressed up as the flagship.
- An owner is there to act, not to take the blame.

**Lines we use**

- “A warning needs an owner.”
- “82 people. One roof. Serious warnings get an owner.”
- “See the plant that tells the truth about itself.”
- “Made under one roof. Told straight.”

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
