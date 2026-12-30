# WebGPU & WebCodecs 4K AI Video Upscaling Benchmark

**Live Browser Benchmark:** [https://trobasuj-cpu.github.io/webgpu-video-benchmark/](https://trobasuj-cpu.github.io/webgpu-video-benchmark/)

A lightweight, zero-dependency diagnostic and micro-benchmark tool for testing browser **WebGPU** compute shaders (`shader-f16` / `FP32`) and **WebCodecs** hardware 4K H.264 (`avc1.640033` High@L5.1) video encoding for client-side neural video super-resolution.

## Features

- **WebGPU Adapter Inspection:** Verifies `navigator.gpu`, high-performance discrete GPU selection, and `shader-f16` half-precision support.
- **WebCodecs 4K Check:** Probes hardware `VideoEncoder.isConfigSupported` at `3840×2160 @ 30fps`.
- **UHD 4K WGSL Compute Benchmark:** Dispatches 24 full-frame 8.29M-element compute passes (`3840×2160`) and measures real GPU execution latency (`ms/pass`).

## Measured Cloud RTX 4× Benchmarks (2026-12-28)

Reproducible notebook: **[Kaggle Public Benchmark (Apache 2.0)](https://www.kaggle.com/code/beatsprom/720p-to-4k-video-upscaling-benchmark-webgpu-vs-rtx)**.

| Scenario | Model (4× FP16) | GPU Exec | Mean Sobel Gain | Proof Card |
| :--- | :--- | :---: | :---: | :--- |
| `01-kling-720p` (CRF 26) | `RealESRGAN_x4plus` | `0.67s/f` | `1.85×` | [400% Card](https://upscalex.video/assets/benchmarks/01-kling-720p/comparison-400-card.webp) |
| `02-vhs-480p` (CRF 28) | `RealESRGAN_x4plus` | `0.39s/f` | `2.03×` | [400% Card](https://upscalex.video/assets/benchmarks/02-vhs-480p/comparison-400-card.webp) |
| `03-anime-480p` (CRF 27) | `RealESRGAN_x4plus_anime_6B` | `0.35s/f` | `1.56×` | [400% Card](https://upscalex.video/assets/benchmarks/03-anime-480p/comparison-400-card.webp) |
| `04-whatsapp-compressed` (CRF 35) | `RealESRGAN_x4plus` | `0.54s/f` | `1.70×` | [400% Card](https://upscalex.video/assets/benchmarks/04-whatsapp-compressed/comparison-400-card.webp) |

![400% detail comparison of Kling AI 720p H.264 video frame vs UpscaleX Cloud RTX 4K Real-ESRGAN upscale](https://upscalex.video/assets/benchmarks/01-kling-720p/comparison-400-card.webp)

## Related Production Tools & Free Browser Utilities

- **[UpscaleX Free Browser WebGPU 4K Upscaler (`$0`)](https://upscalex.video/)** — 100% client-side AI video super-resolution, zero watermarks, zero uploads.
- **[Compare Two Videos Side by Side Online](https://upscalex.video/compare-videos-online/)** — Zero-upload split curtain, frame stepping, `4×` zoom & PNG export.
- **[Video Bitrate, Codec & FPS Checker](https://upscalex.video/video-bitrate-checker/)** — Slice-based MP4/MOV/WebM/MKV binary inspector & BPP grade.
- **[Fast Cloud RTX Studio](https://fast.upscalex.video/upscale/?utm_source=github&utm_medium=benchmark_pages)** — Pay-as-you-go from `$5` (`$0.05/min` 1080p, `$0.08/min` 2K, `$0.12/min` 4K; Creator Pack `$25 → $30`). Balance never expires, no subscription.

## 2026 Comparisons & Canonical Workflows

- **[UpscaleX vs Topaz Video AI ($5 vs $299/yr)](https://upscalex.video/compare/upscalex-vs-topaz-video-ai/)** · **[vs TensorPix](https://upscalex.video/compare/upscalex-vs-tensorpix/)** · **[vs HitPaw & CapCut](https://upscalex.video/compare/upscalex-vs-hitpaw-capcut/)**
- **[Kling, Veo 3, Sora & Runway 4K Upscaler](https://upscalex.video/kling-veo-video-upscaler/)**
- **[Fix Blurry WhatsApp & Telegram Videos](https://upscalex.video/whatsapp-telegram-blurry-video-fix/)**
- **[Restore Old 480p / VHS Video](https://upscalex.video/restore-old-video/)** · **[Anime 4K](https://upscalex.video/anime-video-upscaler/)** · **[Upscale Video to 4K](https://upscalex.video/upscale-video-to-4k/)**
- **[Enable WebGPU Guide](https://upscalex.video/enable-webgpu/)** · **[System Architecture](https://upscalex.video/technical/architecture/)**
- **[Affiliate Program (45% via Whop)](https://fast.upscalex.video/affiliates/?utm_source=github&utm_medium=benchmark_pages)**

## Running Locally

Simply open `index.html` over `http://localhost` (WebGPU requires a secure context `https://` or `localhost`):

```bash
npx serve .
```

## License

MIT
