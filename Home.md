# Noise Repellent — User Guide (v0.4.1)

Spectral noise reduction plugin (VST3, AU, LV2) for dialogue, voice, guitar/amp hiss, fans, hum and tape noise. It learns what your noise looks like, then turns it down without eating the wanted signal.

Download installers from [Releases](https://github.com/lucianodato/noise-repellent/releases).

![Basic view](images/overview-basic.png)

## Quick start — pick one workflow

**A. Manual (best quality, most cases)**
1. Find 1–2 seconds of noise-only audio (no voice, notes or breaths). Loop it.
2. Press play, click **Learn Noise**. Let it run 4–5 loops.
3. Click **Learn Noise** again to stop.
4. Start with **Reduction ~12 dB**, play the full mix, adjust until artifacts disappear.

**B. Adaptive (no clean noise section available)**
1. Press play.
2. Enable **Adaptive**.
3. Click `▼` next to Adaptive: `SPP-MMSE` for voice/dynamic noise, `Brandt` for steady hiss/fans, `Martin` for slow room background.

**C. Hybrid (stubborn noise)**
Learn a manual profile first (A), then also enable **Adaptive** to refine it in real time.

> Reduce, don't remove. Two gentle instances (e.g. 8 dB + 8 dB, re-learn each) beat one at 20 dB.

## Pages

* [[Interface Tour]] — what every button, fader and line means, with pictures.
* [[Parameters Guide]] — each parameter in plain English with recommended starting values.
* [[Tips and Troubleshooting]] — recipes for voice, hum, drums + fixing artifacts.

## Status bar

Bottom-right tells you the state: `NO PROFILE (PASS-THROUGH)` / `STATIONARY NOISE PROFILE` / `ADAPTIVE`.

![Status](images/status-bar.png)

Profiles and knobs save automatically with your DAW session.
