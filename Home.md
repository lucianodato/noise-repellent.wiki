# Noise Repellent — User Guide (v0.4.1)

Spectral noise reduction plugin (VST3, AU, LV2) for dialogue, voice, guitar/amp hiss, fans, hum and tape noise.

## Overview

Noise Repellent removes stationary or slowly changing noise by learning a profile of the offending noise and subtracting it from the signal. Useful for tape hiss, HVAC, fans, line noise, ground loops, camera motors, wind, and complex buzz with many harmonics.

It learns a profile of the background noise, then suppresses it where the signal drops toward the noise floor. Broadband (hiss-like) and tonal (hum, whistle) parts are detected separately, so you can de-hum without dulling the signal. Artifact controls, a per-frequency reduction curve, and a live spectrum display keep the processing transparent.

Download installers from [Releases](https://github.com/lucianodato/noise-repellent/releases).

![Basic view](images/overview-basic.png)

## Quick start — pick one workflow

**A. Manual (best quality).** Loop 1–2 s of noise-only audio. Play, click **Learn Noise** for 4–5 loops, click again to stop.

**B. Adaptive (no clean noise section).** Play, enable **Adaptive**, pick a method from its `▼` menu.

**C. Hybrid.** Do A first, then also enable Adaptive to refine the snapshot.

> Rule of thumb: reduce, don't remove. Two gentle passes beat one harsh pass.

## Where to go next

* [[Interface Tour]] — overview of the window, with annotated sections.
* [[Parameters Guide]] — controls reference: profile, threshold, reduction, quality, artifacts, display, curve, monitoring, advanced settings.
* [[Tips and Troubleshooting]] — learning tips, recipes and fixes.
