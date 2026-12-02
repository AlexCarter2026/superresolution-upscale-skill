# SuperResolution Production Troubleshooting Matrix

Common real-world failure modes encountered during **2x/4x/8x neural image super-resolution, 300-DPI print sizing, JPEG artifact cleanup, and texture/typography fidelity**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Upscaling amplifies 8x8 JPEG macroblocks into jagged grids** | Input was heavily compressed social media JPEG (< 60 KB) | Run denoise/de-artifact preprocessing before 4x super-resolution. |
| 2 | **Waxy faces or garbled small text on product labels** | Using aggressive photo-hallucination preset on typography | Use fidelity-preserving or text/illustration mode and inspect small labels at 100% zoom. |
| 3 | **Print shop still warns 'Low DPI' despite 4000 px width** | PNG/JPEG pHYs/EXIF density metadata still tagged at 72 PPI | Stamp -units PixelsPerInch -density 300 onto the upscaled master without resampling pixels. |
| 4 | **Over-sharpened halos around hair and high-contrast edges** | Stacking Lightroom Clarity/Sharpen after AI upscaling | Skip post-sharpening or limit to minimal output sharpening specific to matte/glossy paper. |
| 5 | **Memory blowup from 16,000 px unnecessary 8x upscaling** | Upscaling an already-3000 px image by 4x | Compute exact target pixels first: targetPx = printInches * targetDpi. |
| 6 | **Aspect ratio mismatch with print bleed** | Cropping after upscaling loses edge composition | Add 3 mm bleed margin on each side before final print export. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [SuperResolution Verification Methodology](https://superresolution.pro/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
