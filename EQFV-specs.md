# Equivalent Fractions Visualizer – Specifications

## Idea & requirements:
I want to create a HTML interactive that will visually aid Singaporean Primary 5 students in understanding that fractions with different denominators can be equivalent fractions.

The interactive must have these features:
Elements: 3 fractions (1/2, 2/3, 3/7) that students can select between; the equivalent fraction of the selected fraction; a circular pie divided into slices; a slider.

All fractions must be displayed as stacked fractions, not slash fractions.

Based on the selected fraction, dynamically update:
(i) The equivalent fraction (initial value = selected fraction, value then changes dynamically).
(ii) The slice slider range (minimum value = denominator of selected fraction, maximum value = 5 * denominator of selected fraction) and step interval (= denominator of selected fraction), e.g. slider range 2 to 10 and step interval 2 for selected fraction 1/2.

Whenever a new fraction is selected, the equivalent fraction should be set back to its initial value for that selected fraction, and the toggle of the slider should jump back to the leftmost position.

When the toggle of the slider is moved:
(i) The number of slices that the pie is divided into increases or decreases accordingly.
(ii) The numerator and denominator of the equivalent fraction increases or decreases accordingly.
(iii) The number of slices that the pie is divided into and the denominator of the equivalent fraction must match.

The pie is always a complete circle, with only the number of slices that it is divided into changing. The portion of the pie shaded corresponds to the fraction selected (1/2, 2/3 or 3/7).

The equivalent fraction can be hidden (default state) or revealed by clicking a button.

There is a reset button to reset the interactive. Resetting means that the selected fraction is set back to 1/2, the equivalent fraction and pie update accordingly, and the toggle of the slider jumps back to the leftmost position.

The elements on the page must be displayed in the following sequence from top to bottom:
1. Header bar with fraction selectors (left-aligned), followed by Reset button (right-aligned)
2. Selected fraction + “=” + Equivalent fraction (all in a single row, centre-aligned)
3. Circular pie divided into slices (centre-aligned)
4. Slider (centre-aligned)

## BUILD CONTRACT:
### 1. Goal & Non-Goals
- Goal: A single-file HTML interactive where a Singaporean P5 student selects 1/2, 2/3, or 3/7, adjusts a slider to change slice count, and watches a shaded pie plus a hidden equivalent fraction update in real time.
- Non-goals:
  1. No fraction entry of arbitrary/custom fractions.
  2. No lesson text, quizzes, scoring, or audio.
  3. No server, network calls, or build tooling.

### 2. Hard Constraints
1. Single self-contained `.html` file with inline `<style>` and `<script>`.
2. Offline-first: vanilla JS, HTML5 Canvas, or inline SVG only. Zero external CDNs, fonts, or image URLs.
3. Persistence via a single `safeStorage` wrapper (`get`, `set`, `remove`) backed by `localStorage` with an in-memory `Map` fallback when blocked.
4. High-DPI & responsive: CSS custom properties for palette tokens, flexbox/grid responsive layout, and `devicePixelRatio` scaling for any `<canvas>`.
5. All fractions render as stacked fractions (numerator, horizontal bar, denominator), never slash form.

### 3. Data Schema & Sample Data
- Storage key: `p5-equiv-frac-v1`
- State shape: `{ selected: "1/2" | "2/3" | "3/7", sliderValue: number, revealed: boolean }`
- Derived (not stored): `den` = selected denominator, `equivalentDen` = `sliderValue`, `equivalentNum` = `selectedNum * sliderValue / den`, `shadedSlices` = `equivalentNum`.
- Sample data:
```json
[
  {"selected": "1/2", "sliderValue": 2, "revealed": false},
  {"selected": "1/2", "sliderValue": 6, "revealed": true},
  {"selected": "2/3", "sliderValue": 9, "revealed": true},
  {"selected": "3/7", "sliderValue": 14, "revealed": false}
]
```

### 4. UI Layout & Key DOM IDs
- DOM IDs:
  - `#app-root` — full-page column container, top-to-bottom order fixed: header bar, fraction row, pie, slider.
  - `#header-bar` — flex row; fraction buttons left-aligned, reset right-aligned.
  - `#frac-btn-1-2`, `#frac-btn-2-3`, `#frac-btn-3-7` — stacked-fraction selector buttons; selected one gets `aria-pressed="true"` and accent border.
  - `#reset-btn` — resets state per F4.
  - `#fraction-row` — centre-aligned single row: selected stacked fraction, `=`, equivalent stacked fraction.
  - `#selected-fraction` — stacked fraction of the selected value.
  - `#equals-label` — static text "=".
  - `#equivalent-fraction` — stacked fraction; default `display:none` (hidden).
  - `#eq-reveal-btn` — toggles `#equivalent-fraction` visibility; label switches "Show equivalent" / "Hide equivalent".
  - `#pie-canvas` — `<canvas>`, full circle, centre-aligned.
  - `#slice-slider` — `<input type="range">`, centre-aligned.
- Palette: #ffffff (background), #000000 (text and outlines), #f2bd29 (shaded slices of pie), #c4c4c4 (remaining slices of pie, unselected fraction buttons), #5ee6dc (selected fraction button, reset button, hide/reveal button).
- Layout: `#app-root` flex column, gap 1rem, max-width 48rem centred; header flex row `space-between`; fraction row flex row centre, gap 0.75rem; spacing scale 0.5/1/1.5/2rem. Below 480px: header wraps to two rows, pie canvas shrinks to `min(90vw, 320px)`.
- Typography: system font stack (`system-ui, -apple-system, "Segoe UI", sans-serif`), base 16px; slider readout in `ui-monospace, monospace`. Stacked fraction: numerator above denominator, 2px solid `--border` bar between, line-height 1.1.

### 5. Feature Checklist (MVP)
- **F1** — Trigger: click a fraction button | Behaviour: set `selected`; slider `min=den`, `max=5*den`, `step=den`, `value=den` (leftmost); equivalent fraction resets to the selected fraction (e.g. 1/2 → 6/10 at slider max stays proportional); selected button highlighted; `#selected-fraction` updates | Test: click 3/7, slider reads 7, range 7–35 step 7, row shows 3/7 = 3/7.
- **F2** — Trigger: move `#slice-slider` | Behaviour: `equivalentDen = value`, `equivalentNum = selectedNum * value / den`; pie redraws with `equivalentDen` equal slices, `equivalentNum` shaded; `#equivalent-fraction` updates; pie always a full circle | Test: with 1/2 selected, drag slider to 6 — pie shows 6 slices, 3 shaded, row shows 3/6.
- **F3** — Trigger: click `#eq-reveal-btn` | Behaviour: toggle `#equivalent-fraction` between `display:none` and visible; `=` remains visible; button label toggles | Test: click twice; equivalent fraction hides then reappears.
- **F4** — Trigger: click `#reset-btn` | Behaviour: `selected="1/2"`, `sliderValue=2`, `revealed=false`; canvas, row, slider, and button states all update; state saved via `safeStorage` | Test: after F1–F3 activity, click reset — everything returns to 1/2 = 1/2, slider left, equivalent hidden.
- **F5** — Trigger: page load | Behaviour: hydrate state from `safeStorage`; if absent, seed `{selected:"1/2", sliderValue:2, revealed:false}`; render all components; zero console errors | Test: reload page, state preserved from last interaction.

### 6. Slice Plan
1. **Slice 1 (Skeleton + State):** All DOM IDs, CSS tokens/styles, stacked-fraction markup, `safeStorage`, F5, sample-data hydration path, zero console errors.
2. **Slice 2 (Core Loop):** F1, F2 — slider attribute updates, canvas pie render with `devicePixelRatio` scaling and `ResizeObserver`, live equivalent-fraction sync.
3. **Slice 3 (Remaining + Polish):** F3, F4 — reveal toggle, reset, input clamping (integer numerator guaranteed since step = den), keyboard focus states, `aria-pressed`/`aria-label` polish.

## Issue / Console Error / Visual Change Needed:
* Change the colour of the reset button from #5ee6dc to #c4c4c4.
* Change the colour of the hide/reveal button to #c4c4c4 when it says “Hide equivalent fraction”.
