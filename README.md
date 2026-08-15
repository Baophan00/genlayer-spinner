# GenLayer Spinner — Lens of Justice

Spinner cho GenLayer brand. 3 concentric rings biểu diễn 3 layer của quá trình adjudication: validator diversity → consensus building → verdict.

## Design Concept

3 concentric circles, mỗi vòng có:
- Màu khác nhau (semantic)
- Rotation direction khác nhau (outer CW, middle CCW) — tạo illusion layers converging
- Speed khác nhau (outer slow, inner fast pulse)

Khi mọi ring concurrently berputar dengan arah dan kecepatan berbeda, mata melihat processo adjudication underway — bukan just loading.

## Color Semantics

| Ring | Color | Meaning |
|------|-------|---------|
| Outer | `#4f46e5` (indigo) | Validator diversity — banyak model berbeda beropini |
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
<img src="genlayer-spinner-sm.svg" width="24" height="24" alt="Loading...">

<!-- Page hero -->
<img src="genlayer-spinner-lg.svg" width="96" height="96" alt="GenLayer adjudication">

<!-- Favicon (animated tidak didukung, but static frame bisa dijadikan fallback) -->
<!-- Extract static frame via: -->
<img src="genlayer-spinner-sm.svg" width="32" height="32">
```

## Files

- `genlayer-spinner-sm.svg` — 24×24px
- `genlayer-spinner-md.svg` — 48×48px  
- `genlayer-spinner-lg.svg` — 96×96px

## Why This Design

1. **Tidak literal** — bukan gambar "gavel" atau "mal" yang kaku; spinner abstraction tetap feels như adjudication
2. **Scalable** — SVG resolution-independent, bekerja di 16px → 120px
3. **Brand-aligned** — warna indigo/emerald/orange adalah colors yang mirip dengan visi GenLayer (blue = konsensus, green = verification, orange = decision)
4. **Familiar tapi unique** — concentric spinning ring adalah pattern yang umum (Facebook, LinkedIn dll), tapi 3 layer + 2 direction berbeda membuatnya distinct
