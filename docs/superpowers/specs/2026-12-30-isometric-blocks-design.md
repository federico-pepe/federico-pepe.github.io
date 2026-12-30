# Isometric "Blocks" experiment

## Intent
Try the look of the old isometric "F" logo on the website. This is an experiment on the
branch `experiment/isometric`. The current design on `main` stays as it is.

## Goals
- Flat isometric blocks in the logo colours: teal `#4AB4C0` (front), blue `#419DC3`
  (right face), navy `#274256` (underside).
- Text stays flat and easy to read.

## Non-goals
- No tilted layout or cube illustrations.
- Added after review: a faint grey page grid with the same geometry as the blocks.
- No change to content, URLs or JavaScript behaviour.

## Approaches
- A, accents only: safest, but the effect feels like decoration.
- **B, blocks (chosen):** depth on the post list and controls. Text is not distorted.
- C, isometric world: most striking, harder to read, difficult on mobile.

## Decided
- Mockup B.
- The site title stays flat, as now.
- The colophon box is extruded in warm amber, so it does not read as a post (changed after review).

## Proposed (not shown in full in the mockup)
- Post list rows: pale tinted blocks with right and bottom faces.
- Filter buttons: square blocks. The active one is teal.
- Category tags: small teal blocks, on the homepage and on post pages.
- Tag pills at the end of a post, teaching rows and project cards: same block style.
- Link accent colour: blue `#0000FF` becomes `#419DC3` for underlines and hover.
- Mobile: same blocks with less depth, and no horizontal scroll.

## Constraints
- CSS only, in `_sass/main.scss`. Colours are custom properties in `:root`.
- Add `docs/` to `exclude` in `_config.yml`, so Jekyll does not publish this file.

## Left to the builder
Exact depth, spacing and selector structure.

## Check
`bundle exec jekyll build` passes. Review homepage, one post, teaching and projects on
desktop and mobile widths in a local server before any commit.
