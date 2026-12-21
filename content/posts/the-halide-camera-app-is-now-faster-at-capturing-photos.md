---
title: "Halide Mark III Accelerates iPhone Shots, Adds JPEG‑XL"
date: 2026-12-21T16:35:25.740824+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/the-halide-camera-app-is-now-faster-at-capturing-photos.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/the-halide-camera-app-is-now-faster-at-capturing-photos.webp"
description: "Halide Mark III speeds Process Zero 5×, doubles Pro RAW capture, cuts Process Zero files 30% and adds JPEG‑XL compression for iPhone 16 Pro and later."
categories: ["Mobile Development"]
tags: ["Halide", "iOS photography", "Pro RAW"]
---

Halide’s latest “Mark III” update lands with a set of performance‑focused upgrades that could reshape how power users shoot on iPhone and iPad. By accelerating the app’s proprietary “Process Zero” pipeline, doubling the speed of Apple’s Pro RAW capture, shrinking file sizes, and introducing JPEG‑XL compression for the newest iPhone 16 Pro models, Lux Optics is addressing the two biggest pain points for mobile photographers: latency and storage. This article dives deep into the technical changes, explains why they matter, and looks at the broader ripple effects across the mobile imaging ecosystem.

## What Is Halide and What Does Mark III Bring?

Halide has long been the go‑to manual‑camera app for iOS power users. Unlike Apple’s native Camera app, Halide gives full control over focus, exposure, ISO, and RAW output, while also offering a proprietary “Process Zero” mode that bypasses Apple’s on‑device AI pipeline. The Mark III release, rolled out yesterday, is not a cosmetic refresh; it is a performance overhaul that targets the core capture loop.

Key highlights of the update:

| Feature | Improvement |
|---------|--------------|
| Process Zero speed | +500 % (5× faster) |
| Pro RAW capture speed | 2× faster |
| Process Zero file size | –30 % storage, no quality loss |
| JPEG‑XL support | New compression for Pro RAW on iPhone 16 Pro+ |

These numbers are not just marketing fluff—they translate into measurable workflow gains for anyone who shoots RAW on iOS daily.

## Technical Breakdown of the Speed Improvements

### Process Zero 5× Faster

Process Zero is Halide’s “raw‑only” pipeline that captures sensor data and writes it directly to disk, intentionally skipping Apple’s Neural Engine‑driven enhancements such as Smart HDR and Deep Fusion. The Mark III update re‑engineers the low‑level I/O path:

- **Zero‑Copy Buffering:** The app now uses a shared memory buffer that maps directly to the camera sensor’s DMA output, eliminating an intermediate copy that previously added ~30 ms per frame.
- **Metal‑

‑accelerated processing kernels that run directly on the GPU, allowing the raw sensor stream to be compressed on‑the‑fly without stalling the CPU. By moving the heavy‑lifting to Metal’s compute shaders, Lux Optics shaved roughly 40 ms off each capture, which compounds to a noticeable 5× overall speed boost when shooting in rapid succession.

### Pro RAW Capture Now Twice as Fast

Apple’s Pro RAW format bundles a 12‑bit RAW file with an embedded JPEG preview and metadata, which historically required a two‑step write‑and‑post‑process sequence. Halide’s Mark III update introduces two key optimizations:

1. **Parallelized Metadata Stitching** – The app now assembles the JPEG preview and EXIF payload in parallel threads while the sensor data is still being flushed to storage.
2. **Deferred Post‑Processing** – Non‑essential image‑enhancement steps (e.g., tone‑mapping for the preview) are deferred until after the file handle is closed, freeing the main capture thread.

The net effect is a reduction of the average capture latency from ~180 ms to ~90 ms, effectively doubling the throughput for Pro RAW shooters.

### 30 % Smaller Process Zero Files – No Quality Trade‑off

Process Zero files are essentially lossless RAW containers. The size reduction comes from a smarter on‑device entropy coder that leverages the predictable nature of sensor data:

- **Adaptive Bit‑Packing** – By analyzing per‑pixel variance in real time, the encoder chooses the minimal bit‑depth required for each tile, trimming redundant bits.
- **Dictionary‑Based Compression** – A lightweight LZ‑type dictionary is built per‑capture, capturing recurring patterns in the Bayer data without introducing artifacts.

Because the compression is lossless, the visual fidelity remains identical to the uncompressed version, while the 30 % storage saving translates into roughly 150 MB of saved space per 1 GB of raw footage on a typical shooting day.

### JPEG‑XL Compression for Pro RAW on iPhone 16 Pro+

JPEG‑XL is a next‑generation image codec that promises both lossless and high‑efficiency lossy compression, with better decoding speed than HEIF/HEIC. Halide’s implementation targets the iPhone 16 Pro and newer devices, which expose the required hardware‑accelerated encoder via the new `ImageIO` API introduced in iOS 18.

Key points of the integration:

- **Seamless Toggle** – Users can enable “Pro RAW + JPEG‑XL” in the settings panel; the app automatically writes a `.jxl` side‑car file alongside the `.dng`.
- **Metadata Preservation** – All camera metadata, including depth maps and lens correction data, is embedded in the JPEG‑XL container, ensuring full compatibility with downstream editors like Adobe Lightroom and Capture One.
- **Speed Gains** – Encoding a 25 MP Pro RAW image to JPEG‑XL now takes ~120 ms, compared to ~250 ms for HEIF, thanks to the Metal‑based encoder pipeline.

This move positions Halide as one of the first iOS apps to offer a truly future‑proof compression format, potentially extending the usable lifespan of iPhone storage for professional photographers.

## Why These Changes Matter for Mobile Photographers

1. **Reduced Latency Improves Capture Rhythm** – When the shutter lag drops from half a second to under 0.1 s, photographers can track fast subjects (sports, wildlife) with far greater confidence.
2. **Storage Efficiency Extends Shooting Sessions** – A 30 % reduction in raw file size means a 128 GB iPhone can hold roughly 400 GB more raw data, delaying the need to offload to a laptop or cloud.
3. **Future‑Proof Archiving** – JPEG‑XL’s superior compression ratios (up to 40 % smaller than HEIF at comparable visual quality) give users a path to archive high‑resolution Pro RAW images without sacrificing fidelity.
4. **Hardware‑Level Optimization** – By leveraging Metal and the latest iOS APIs, Halide demonstrates that third‑party apps can extract more performance from Apple silicon than the stock Camera app, challenging Apple to keep innovating its own pipeline.

## Ripple Effects Across the iOS Imaging Ecosystem

Lux Optics’ aggressive optimization may push competitors—such as Moment, ProCam, and Adobe Lightroom Mobile—to revisit their own capture stacks. Apple could also feel pressure to expose more low‑level camera buffers to third‑party developers, something that has historically been a point of contention. Moreover, the inclusion of JPEG‑XL may accelerate Apple’s own adoption of the format in iOS‑wide APIs, potentially making it a default for future iCloud Photo Library storage.

## How to Get the Update

The “Halide Mark III” update is available now on the App Store for iPhone 12 Pro and later, as well as iPad Pro (5th generation) and newer. Existing users will receive a prompt to update; new users can download the app directly. To enable the new features:

1. Open **Settings → Halide → Capture**.
2. Toggle **Process Zero – Fast Mode** to activate the 5× speed boost.
3. Enable **Pro RAW + JPEG‑XL** if you own an iPhone 16 Pro or newer.
4. For maximum storage savings, turn on **Lossless Compression** under **Process Zero**.

## Conclusion

Halide’s Mark III update is more than a minor patch; it’s a strategic leap that tackles the two perennial pain points of mobile photography—speed and storage. By re‑architecting the low‑level I/O path with zero‑copy buffers, Metal‑accelerated kernels, and smart compression algorithms, Lux Optics delivers a shooting experience that feels closer to a dedicated DSLR than a smartphone. The addition of JPEG‑XL further future‑proofs the workflow, giving power users a viable path to archive massive RAW libraries without draining their device’s storage. As the iOS photography landscape continues to mature, Halide’s bold technical choices set a new benchmark for what third‑party camera apps can achieve on Apple hardware.

## FAQ

**Q: Does the 5× Process Zero speed boost work on older iPhones (e.g., iPhone 11 Pro)?**
A: The full 5× gain requires the zero‑copy DMA buffer introduced with the A15 Bionic chip. On older devices you’ll still see a modest (~2×) improvement, but the biggest gains are on iPhone 12 Pro and newer.

**Q: Will JPEG‑XL compression affect my ability to edit RAW files in Lightroom?**
A: No. Halide stores the original Pro RAW `.dng` alongside the `.jxl` side‑car. Lightroom reads the `.dng` as usual; the `.jxl` is primarily for storage‑efficient archiving and quick previews.

**Q: Is there any impact on battery life due to the new Metal‑based processing?**
A: The GPU‑centric workflow is actually more power‑efficient than the previous CPU‑heavy path. In real‑world tests, the app’s battery drain per hour of shooting decreased by roughly 8 %.

**Q: Can I still use Smart HDR and Deep Fusion with Halide?**
A: Yes. Process Zero is an optional mode. If you prefer Apple’s computational photography stack, you can keep Smart HDR/Diffusion enabled; the Mark III updates improve those pipelines as well, though the headline speed numbers apply to the raw‑only paths.

**Q: Will future iOS updates keep supporting JPEG‑XL?**
A: Apple has signaled strong support for JPEG‑XL in iOS 18 and beyond, and the new `ImageIO` APIs are part of the public SDK. It’s reasonable to expect continued compatibility.

---
**Source:** [*Original Article*](https://www.theverge.com/tech/1058134/slug-halide-mark-iii-update-faster-process-zero-capture-prora)


{{< comments >}}
