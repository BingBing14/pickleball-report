# DESIGN-v2: gold and black redesign (the live site since Dec 14, 2026)

Made with the `ui-ux-pro-max` skill (BingBing14/design-skills). Its design-system search for a
university sports tournament report recommended the **Vibrant & Block-based** style with
**Bebas Neue / Source Sans 3** type and a red palette. The group chose UST gold and black instead,
to stay close to the team colour White and the university. Its sources are `src/v2/` (style.css, icon.svg, site.js); content and data are in `content/` and `data/`.
The original green design (DESIGN.md, `src/style.css`) was the graded version until Dec 14 and is kept for reference.

## Tokens
| Token | Value | Role |
|---|---|---|
| `--ink` | `#111111` | Text, header, page heads, scoreboards, footer |
| `--paper` | `#FFFFFF` | Page background (team colour White) |
| `--gold` | `#F5B800` | Blocks: champion card, stats tops, stripes, active nav, buttons, winner scores (ink text on gold 11:1) |
| `--gold-soft` | `#FFF3C4` | Callouts, explorer, highlighted rows |
| `--accent` | `#6B4C00` | Links and small gold-toned text on white (7:1) |
| `--surface` / `--line` | `#F7F5EF` / `#E3DDCD` | Bands, light dividers |

Type: Bebas Neue (all headings and numbers, one weight, `font-synthesis: none`), Source Sans 3 body at 16px+.

## Style rules taken from the skill
- Bold blocks: 2px ink borders, 10px gold stripes under the header, page heads and hero, offset gold shadow on hover (200ms).
- Large type: h1 80px on desktop, hero title 104px, scores 68px.
- Contrast 7:1 for text; focus ring is an ink outline plus a gold halo, visible on dark and light.
- 48px+ section spacing; reduced-motion respected.

## Deliberately not used
- Continuous animated background patterns and scroll-snap (both suggested by the style): they hurt reading a long report and can trouble motion-sensitive readers.
