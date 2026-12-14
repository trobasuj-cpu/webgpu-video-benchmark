# WebGPU & WebCodecs 4K AI Video Upscaling Benchmark

**Live Browser Benchmark:** [https://trobasuj-cpu.github.io/webgpu-video-benchmark/](https://trobasuj-cpu.github.io/webgpu-video-benchmark/)

A lightweight, zero-dependency diagnostic and micro-benchmark tool for testing browser **WebGPU** compute shaders (`shader-f16` / `FP32`) and **WebCodecs** hardware 4K H.264 (`avc1.640033` High@L5.1) video encoding for client-side neural video super-resolution.

## Features

- **WebGPU Adapter Inspection:** Verifies `navigator.gpu`, high-performance discrete GPU selection, and `shader-f16` half-precision support.
- **WebCodecs 4K Check:** Probes hardware `VideoEncoder.isConfigSupported` at `3840×2160 @ 30fps`.
- **UHD 4K WGSL Compute Benchmark:** Dispatches 24 full-frame 8.29M-element compute passes (`3840×2160`) and measures real GPU execution latency (`ms/pass`).

## Related Production Tools

- **[UpscaleX Video (Free Local WebGPU 4K Upscaler)](https://upscalex.video/)** — 100% client-side AI video super-resolution in your browser with zero watermarks and complete privacy.
- **[How to Enable WebGPU in Chrome, Edge & Firefox](https://upscalex.video/enable-webgpu/)** — Quick flag guide (`chrome://flags/#enable-unsafe-webgpu`) for Windows, Android, Brave, Linux Vulkan, and macOS.
- **[Upscale Video to 4K Guide](https://upscalex.video/upscale-video-to-4k/)** — Browser WebGPU vs. FFmpeg pipeline specs for 2160p renders.
- **[Upscale Video With Audio](https://upscalex.video/upscale-video-with-audio/)** — Preserve lossless audio tracks during AI video super-resolution.
- **[Kling & Veo AI Video Upscaler](https://upscalex.video/kling-veo-video-upscaler/)** — Temporal artifact cleanup and 4K upscaling for Kling, Veo, and Sora clips.
- **[Compare WebGPU vs. Cloud RTX vs. Desktop Apps](https://upscalex.video/compare/)** — Side-by-side latency, privacy, and bitrate benchmarks.
- **[Upscale AI-Generated Video (Sora / Kling / Runway) to 4K](https://upscalex.video/ai-generated-video-upscaler/)** — Remove compression blocks and sharpen 720p AI clips to 2160p.
- **[Fast Cloud RTX Video Upscaler](https://fast.upscalex.video/)** — Serverless NVIDIA RTX Real-ESRGAN pipeline (Sharpen, Restore, Anime 6B) for laptops, mobile devices, and bulk video queues.

## Running Locally

Simply open `index.html` over `http://localhost` (WebGPU requires a secure context `https://` or `localhost`):

```bash
npx serve .
```

## License

MIT
