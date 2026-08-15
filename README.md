# GenLayer Spinner — Lens of Justice

A 3-ring concentric spinner for the GenLayer brand. The three rings represent the three layers of the adjudication process: validator diversity → consensus building → verdict.

## Design Concept

3 concentric circles, each with:

- Different color (semantic)
- Different rotation direction (outer CW, middle CCW) — creates illusion of converging layers
- Different speed (outer slow, inner fast pulse)

When all rings spin concurrently in different directions and at different speeds, the viewer sees adjudication underway — not just loading.

## Color Semantics

| Ring | Color | Meaning |
|------|-------|---------|
| Outer | `#4f46e5` (indigo) | Validator diversity — many independent models forming opinions |
| Middle | `#10b981` (emerald) | Consensus building — models reaching agreement |
| Inner pulse | `#f97316` (orange) | Verdict — decision moment |

## Animation Spec

| Ring | Duration | Direction |
|------|----------|-----------|
| Outer | 5s | Clockwise |
| Middle | 3.5s | Counter-clockwise |
| Inner pulse | 1.5s | Scale 8↔12 + opacity 0.5↔1 |

## Usage

```html
<!-- Loading button -->
<img src="assets/genlayer-spinner-sm.svg" width="24" height="24" alt="Loading...">

<!-- Page hero -->
<img src="assets/genlayer-spinner-lg.svg" width="96" height="96" alt="GenLayer adjudication">
```

## Files

- `assets/genlayer-spinner-sm.svg` — 24×24px
- `assets/genlayer-spinner-md.svg` — 48×48px
- `assets/genlayer-spinner-lg.svg` — 96×96px

## Why This Design

1. **Not literal** — not a "gavel" or "hammer" image; spinner abstraction still feels like adjudication
2. **Scalable** — SVG resolution-independent, works from 16px to 120px
3. **Brand-aligned** — indigo/emerald/orange palette mirrors GenLayer's vision (blue = consensus, green = verification, orange = decision)
4. **Familiar yet unique** — concentric spinning ring is a common pattern, but 3 layers + 2 different directions makes it distinctive
