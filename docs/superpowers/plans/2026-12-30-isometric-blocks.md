# Isometric Blocks Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the site flat isometric blocks in the logo colours, on an experiment branch.

**Architecture:** One SCSS mixin draws the right face and underside with skewed pseudo-elements. Existing selectors include it. No markup or JavaScript changes.

**Tech Stack:** Jekyll 4.3, SCSS (`_sass/main.scss`), headless Chrome for checks.

**Spec:** `docs/superpowers/specs/2026-12-30-isometric-blocks-design.md`

## Global Constraints

- Branch: `experiment/isometric`. `main` stays unchanged.
- **No commits and no push** until the user asks.
- Site title and colophon box stay flat and unchanged.
- Colours: front `#4AB4C0`, right face `#419DC3`, underside `#274256`, row tint `#F4FAFB`.
- CSS only. No tilted layout, grid background or cube illustrations.

## Review Focus

1. Phone width (375px): faces must not cause horizontal page scroll.
2. Filter bar: it scrolls sideways, so it must not clip faces at the bottom or at the last button.
3. Filtered or hidden rows: no leftover faces and no overlap between rows.
4. Keyboard focus on filter buttons: the focus outline stays visible.
5. Long titles and long teaching locations: the block grows and the tag stays inside it.

---

### Task 1: Branch, colours and mixin

**Files:**
- Modify: `_sass/main.scss` (`:root`, new mixin after it)
- Modify: `_config.yml` (`exclude`)

**Interfaces:**
- Produces: `@mixin iso($depth)`; `--iso-front`, `--iso-side`, `--iso-under`, `--iso-tint`.

- [ ] **Step 1:** Run `git switch -c experiment/isometric`. The untracked `docs/` folder moves with it.
- [ ] **Step 2:** Build the baseline for later comparison: `bundle exec jekyll build -d <scratchpad>/base`.
- [ ] **Step 3:** Add `- docs/` to `exclude` in `_config.yml`.
- [ ] **Step 4:** Add the four colour properties to `:root`, set `--accent: #419DC3`, and add the mixin:

```scss
// Flat isometric block. The element must leave --d free on the right
// and --d * .577 free below.
@mixin iso($depth) {
  --d: #{$depth};
  position: relative;

  &::before, &::after { content: ""; position: absolute; pointer-events: none; }
  &::after {
    left: 100%; top: 0; width: var(--d); height: 100%;
    background: var(--iso-side);
    transform-origin: 0 0; transform: skewY(30deg);
  }
  &::before {
    left: 0; top: 100%; width: 100%; height: calc(var(--d) * .577);
    background: var(--iso-under);
    transform-origin: 0 0; transform: skewX(60deg);
  }
}
```

- [ ] **Step 5:** `bundle exec jekyll build -d <scratchpad>/iso`. Expected: `done`, and no `docs` folder in the output.

### Task 2: Apply the blocks

**Files:**
- Modify: `_sass/main.scss` (selectors below)

**Interfaces:**
- Consumes: `@include iso($depth)` and the colour properties from Task 1.

| Selector | Depth mobile / desktop | Front | Also |
|---|---|---|---|
| `.idx-row` (posts, teaching) | 6px / 12px | `--iso-tint` | inner padding, gap between rows |
| `.project-card` | 6px / 12px | `--iso-tint` | remove the 1px border |
| `.idx-pill` | 3px / 5px | `--fill`; pressed `--iso-front` | square, no border, ink text |
| `.idx-tag`, `.post .post-tag`, `.post .tags li` | 3px / 4px | `--iso-front` | square, ink text |

- [ ] **Step 1:** Include the mixin in each selector. Reserve `margin-right: var(--d)` and `margin-bottom` or grid gap for the underside.
- [ ] **Step 2:** `.idx-tag` on mobile: add `justify-self: start` and padding, so the block fits its text.
- [ ] **Step 3:** `.idx-filters`: add bottom and right padding inside the scroll area so faces are not clipped.
- [ ] **Step 4:** `.idx-pill`: add `&:focus-visible { outline: 2px solid var(--ink); outline-offset: 6px; }`. `.idx-pill-n` in a pressed button uses `--ink`.
- [ ] **Step 5:** `bundle exec jekyll build -d <scratchpad>/iso`. Expected: `done`.

### Task 3: Check and show

**Files:**
- Create: `<scratchpad>/check.html` (copied into each build, not into the repo)

- [ ] **Step 1:** Load `/`, one post, `/teaching/` and `/projects/` in iframes at 375px and 1100px. Assert `scrollWidth <= clientWidth` for each.
- [ ] **Step 2:** Assert that the computed `color`, `background-color`, `text-shadow` and `transform` of `.site-title-desktop`, `.site-title`, `.colophon` and `.colophon p` are equal in `base` and `iso`.
- [ ] **Step 3:** Screenshot the four pages at both widths. Check the five Review Focus points, including a filtered view (`/#lang=en`).
- [ ] **Step 4:** `git status --short` shows only `_sass/main.scss`, `_config.yml` and `docs/`.
- [ ] **Step 5:** Run `bundle exec jekyll serve --livereload` in the background and give the user the URL. Wait for their review.
