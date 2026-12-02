# SuperResolution Agent Skill (`superresolution-upscale-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **2x/4x/8x neural image super-resolution, 300-DPI print sizing, JPEG artifact cleanup, and texture/typography fidelity** powered by [SuperResolution](https://superresolution.pro).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. SuperResolution Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI 4K & 300-DPI Print Image Upscaler](https://superresolution.pro/upscale-image-to-4k) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/superresolution-upscale-skill.git ~/.claude/skills/superresolution-upscale-skill
```

Then invoke the skill whenever your task involves 2x/4x/8x neural image super-resolution, 300-DPI print sizing, JPEG artifact cleanup, and texture/typography fidelity. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **4K UHD Target** | `3840 x 2160 px (8.3 MP)` | Standard for 4K displays, hero banners, and YouTube thumbnails |
| **A4 Print @ 300 DPI** | `2480 x 3508 px` | Crisp magazine, flyer, and academic poster handouts |
| **18x24 in Poster @ 200 DPI** | `3600 x 4800 px` | Viewing-distance optimal resolution for wall posters |
| **E-Commerce Zoom Canvas** | `>= 2000 x 2000 px` | Enables Amazon/Shopify hover zoom without pixelation |
| **Upscale Factor Ceiling** | `2x–4x per pass` | Avoids hallucinated micro-textures from extreme 16x jumps |
| **JPEG Pre-Artifact Cleanup** | `Enabled for q < 80 sources` | Prevents upscaling 8x8 DCT compression blocks |

## Supported Formats

- **Primary Formats**: PNG (lossless RGB), TIFF (300 DPI print master), JPEG (q92–95), WebP (q88)
- **Verification Standard**: Aligned with [SuperResolution Verification Methodology](https://superresolution.pro/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (1024 px AI Artwork to 300-DPI 12x16 in Fine-Art Print) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Shopify Catalog 600 px Legacy Thumbnails -> 2400 px Zoom Masters) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Rescuing Low-Bitrate 720p Video Frame Grab for 4K Thumbnail) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [SuperResolution](https://superresolution.pro)
- **Primary Workflow Tool**: [AI 4K & 300-DPI Print Image Upscaler](https://superresolution.pro/upscale-image-to-4k)
- **Quality & Testing Methodology**: [SuperResolution Methodology](https://superresolution.pro/methodology)
- **Maintainer**: [Alex Carter](https://superresolution.pro/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/4IlJKLwlX3A)

## License

MIT — see [`LICENSE`](./LICENSE).
