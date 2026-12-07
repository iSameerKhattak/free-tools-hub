# MailoGames — Logo & Brand Guidelines

*Compact usage guide for **Direction A — Mailo Wink**. Written for day-to-day use across YouTube, socials, web, and merch.*

---

## 1. The Logo

- **Concept:** A smooth, approachable mascot head whose pointed ears form the letter **`M`** across the brow, winking with a rounded chevron (`<`) eye. Friendly and recognizable at tiny feed sizes—and flipped 180°, it subtly echoes a winking game controller.
- **Wordmark:** Custom-built rounded geometric **`MailoGames`** constructed entirely from vector `<path>` outlines (**Mailo** bold, **Games** medium for clean single-colour separation). No live fonts are required to open or scale the SVG files.
- **Versions included:**
  - **Horizontal lockup** — primary format for YouTube banners, website headers, end-screens, and wide spaces.
  - **Stacked lockup** — square or tall spaces (apparel chest prints, intro bumpers, event cards, posters).
  - **Symbol only** — avatars, profile pictures, video watermarks, app icons, favicons, and stickers.
  - **Wordmark only** — tight horizontal strips where the symbol already appears nearby (features a signature **Mailo Flame** `i`-dot).
  - **Special optical cuts:**
    - `mailogames-symbol-small.svg` — opened eye cutouts (+14%) and wider `38°` wink for **16–32 px** favicons and tiny comment avatars.
    - `mailogames-symbol-reversed-thinned.svg` — perimeter slimmed ~2.8% and eyes slightly enlarged to counter white-on-dark irradiation bloom.

---

## 2. Clear Space

Keep an unobstructed margin of at least **`1 × E`** around all sides of the logo, where **`E` = the height of the left eye capsule** inside the symbol.

- Because `E` scales with the logo, the clear zone is always proportional—never use a fixed pixel margin.
- Inside **circular avatars** (YouTube, Discord, TikTok, X), keep at least **`1.5 × E`** between the ear tips/chin and the outer edge of the circle (already baked into the `youtube/` 800×800 exports).

---

## 3. Minimum Size

| Version | Screen minimum | Print minimum | Notes |
|---|---|---|---|
| **Horizontal lockup** | **110 px wide** | **28 mm wide** | Switch to symbol-only below this size |
| **Stacked lockup** | **80 px wide** | **22 mm wide** | Switch to symbol-only below this size |
| **Wordmark only** | **90 px wide** | **24 mm wide** | — |
| **Symbol (standard)** | **33 px+** | **10 mm+** | Use `mailogames-symbol-color.svg` |
| **Symbol (small cut)** | **16–32 px** | **6–9 mm** | Use `mailogames-symbol-small.svg` or `web-icons/favicon.svg` |

---

## 4. Colour Palette

Only the **two primary colours** (plus pure white `#FFFFFF`) appear inside the logo itself. The secondary accents are reserved for **thumbnails, badges, lower-thirds, overlays, and UI highlights (≈ 5–15% of a layout)**.

### Primary (Logo)

| Name | Role | HEX | RGB | CMYK (approx.) | Pantone (approx.) | WCAG Contrast |
|---|---|---|---|---|---|---|
| **Mailo Flame** | Signature brand colour | `#F04E23` | `240, 78, 35` | `0 / 80 / 95 / 0` | `172 C` | `3.61:1` on `#FFF` · `5.31:1` on `#0F0F0F` |
| **Carbon Ink** | Primary dark neutral | `#14151B` | `20, 21, 27` | `78 / 72 / 60 / 82` | `Black 6 C` | `18.22:1` on `#FFF` (AAA) |
| **Pure White** | Reversed logo & dark-mode eyes | `#FFFFFF` | `255, 255, 255` | `0 / 0 / 0 / 0` | — | `18.22:1` on `#14151B` (AAA) |

### Secondary (Channel Graphics & UI — not inside the logo)

| Name | Role | HEX | RGB | CMYK (approx.) | Pantone (approx.) | Use |
|---|---|---|---|---|---|---|
| **Warm Canvas** | Light surface neutral | `#F8F7F3` | `248, 247, 243` | `2 / 2 / 4 / 0` | — | Light backgrounds, merch cards, brand decks |
| **Neon Ember** | Dark-UI bright tint | `#FF6B3D` | `255, 107, 61` | *Digital / RGB* | — | Hover states, dark thumbnail highlights (`6.5:1` on Ink) |
| **Arcade Gold** | Highlight accent | `#FFB703` | `255, 183, 3` | `0 / 28 / 100 / 0` | `1235 C` | "NEW" badges, milestone sparks (`10.4:1` on Ink) |
| **Power Mint** | UI / live pop | `#2AD4A5` | `42, 212, 165` | `68 / 0 / 48 / 0` | `339 C` | Live indicators, stream overlays (`9.6:1` on Ink) |
| **Controller Slate** | Secondary copy | `#4B4E5C` | `75, 78, 92` | `68 / 61 / 46 / 28` | `431 C` | Captions, metadata on light grounds (`8.26:1` on `#FFF`) |

*(Pantone & CMYK figures are approximations; check against a physical swatch book before large commercial print runs.)*

### Approved Logo / Background Pairs

- **Light backgrounds (`#FFFFFF` / `#F8F7F3`):** Full-colour primary (`*-color`), one-colour **Mailo Flame**, or one-colour black (`*-black`).
- **Dark backgrounds (`#14151B` / YouTube `#0F0F0F`):** Dark-background lockups (`*-dark`, featuring `#F04E23` symbol with `#FFFFFF` eyes and `#FFFFFF` type), or pure white reversed (`*-white` / `symbol-white-thinned`).
- **Mailo Flame (`#F04E23`) background:** Pure white reversed only (`*-white` / `symbol-white-thinned`).
- **Photos / busy gameplay thumbnails:** Place the white reversed symbol over a calm dark area, or inside a solid `#F04E23` / `#14151B` circle or pill badge.

---

## 5. Companion Typography (Beyond the Logo)

The `MailoGames` logo wordmark is custom vector artwork—never re-type it in a stock font. For **video titles, thumbnails, overlays, website copy, and merch slogans**, pair these open-licensed (**SIL OFL**, free for commercial use) families:

- **Headlines & Thumbnails:** **Fredoka** (SemiBold / Bold) or **Plus Jakarta Sans** (Bold / ExtraBold) — rounded-geometric energy matching `Mailo Wink`.
- **Body & UI Text:** **Inter** or **DM Sans** (Regular / Medium / SemiBold).
- **Web Fallback Stack:** `system-ui, -apple-system, 'Segoe UI', Helvetica, Arial, sans-serif`.

---

## 6. Quick Don'ts

- Don't stretch, squash, tilt, or rotate the logo or wordmark independently.
- Don't recolour outside the approved palette (avoid YouTube red `#FF0000`, neon purple, or rainbow gradients).
- Don't add drop shadows, outer strokes, glows, bevels, or glitch blurs to the master mark.
- Don't change the gap, size ratio, or weight balance between `Mailo` and `Games`.
- Don't place the light-mode `#14151B` lockup on dark backgrounds, or `#F04E23` type directly on cluttered gameplay footage without a container.
- Don't swap the custom winking `<` eye or recreate the wordmark with a system font.

---

## 7. Quick-Start YouTube Studio Upload Guide

| YouTube Studio Slot | Recommended File | Alternate File | Dimensions |
|---|---|---|---|
| **Picture (Avatar)** | `youtube/youtube-avatar-tangerine-800.png` | `youtube/youtube-avatar-dark-800.png` or `light` | `800 × 800 px` |
| **Banner image** | `youtube/youtube-banner-dark-2560x1440.png` | `youtube/youtube-banner-tangerine-2560x1440.png` | `2560 × 1440 px` (logo inside `1546 × 423` safe zone) |
| **Video watermark** | `youtube/youtube-watermark-white-150.png` | `youtube/youtube-watermark-dark-150.png` | `150 × 150 px` transparent PNG |

---

## 8. File Map (`mailogames-logo/kit/`)

- **`masters/`** — Final audited vector SVG masters (symbol standard, small cut, reversed-thinned, dark two-tone, horizontal light/dark, stacked light/dark, wordmark light/dark).
- **`variants/`** — Subfolders `symbol/`, `horizontal/`, `stacked/`, `wordmark/` with `color`, `dark`, `black`, `white`, `mono-f04e23`, `mono-14151b`, `square`, `favicon`, and `app-icon` SVGs plus high-res transparent PNG exports (`512`, `1024`, `800w`, `1200w`, `1600w`, `2400w`).
- **`web-icons/`** — Ready-to-deploy `favicon.svg`, `favicon-mark.svg`, multi-size `favicon.ico` (`16/32/48 px`), `favicon-{16,32,48}.png`, `apple-touch-icon.png` (`180×180`), `icon-{192,512}.png`, `maskable-512.png`, `site.webmanifest`, and `head-snippet.html`.
- **`youtube/`** — Ready-to-upload channel avatars (`800×800`), banners (`2560×1440` PNG + SVG source), and video watermarks (`150×150`).
- **`presentation/`** — `brand-sheet.png` (+ `.svg`) full-colour one-page overview, interactive 5-slide `presentation-board.html` (`presentation-spec.json`), and `test-sheet.html` with gaming library comparisons.

---

## 9. Handover Notes

- **Audit summary:** All primary symbol masters (`symbol-color`, `symbol-small`, `symbol-reversed-thinned`) score **100/100** with zero warnings in `svg_audit.py`. Light lockups & standalone wordmarks score **99/100** (zero warnings). The three two-tone dark-background files (`symbol-on-dark`, `horizontal-dark`, `stacked-dark`) intentionally fill `#FFFFFF` inside the pre-cut `evenodd` eye holes so the eyes stay bright white on dark UI (flagged by the heuristic `white-knockout` notice; for vinyl cutting, laser etching, or one-colour embroidery, always use `symbol-color`, `symbol-black`, or `symbol-white-thinned` which have true empty holes).
- **Boolean union note for cutters/embroidery:** Wordmark paths `a` and `m` combine simple overlapping subpaths with `nonzero` fill winding (clean on screen and standard print). Before sending the wordmark to a vinyl plotter or embroidery digitiser, run *Path → Union* in Inkscape or *Pathfinder → Unite* in Illustrator.
- **Print PDF/EPS/AI:** Convert the `.svg` masters to CMYK PDF/EPS/AI in Illustrator or Inkscape when handing off to a commercial print shop.
- **Trademark clearance:** Automated creation cannot guarantee trademark availability. Run a reverse-image search and check relevant trademark registers before formal registration or large merchandise runs.
