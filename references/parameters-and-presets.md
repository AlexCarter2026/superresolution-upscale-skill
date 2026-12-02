# SuperResolution Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **2x/4x/8x neural image super-resolution, 300-DPI print sizing, JPEG artifact cleanup, and texture/typography fidelity** aligned with [SuperResolution Methodology](https://superresolution.pro/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **4K UHD Target** | `3840 x 2160 px (8.3 MP)` | Standard for 4K displays, hero banners, and YouTube thumbnails |
| **A4 Print @ 300 DPI** | `2480 x 3508 px` | Crisp magazine, flyer, and academic poster handouts |
| **18x24 in Poster @ 200 DPI** | `3600 x 4800 px` | Viewing-distance optimal resolution for wall posters |
| **E-Commerce Zoom Canvas** | `>= 2000 x 2000 px` | Enables Amazon/Shopify hover zoom without pixelation |
| **Upscale Factor Ceiling** | `2x–4x per pass` | Avoids hallucinated micro-textures from extreme 16x jumps |
| **JPEG Pre-Artifact Cleanup** | `Enabled for q < 80 sources` | Prevents upscaling 8x8 DCT compression blocks |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
identify -format "File: %f | %wx%h px | 300-DPI print size: %[fx:w/300] x %[fx:h/300] in | Colorspace: %[colorspace]\n" "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (PNG (lossless RGB)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [SuperResolution](https://superresolution.pro).
