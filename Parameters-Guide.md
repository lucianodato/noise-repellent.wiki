# Parameters Guide

Controls reference. Window layout is in [[Interface Tour]]. Starting point for most material: Reduction 12 dB, Threshold 0 dB, Smoothing 20–40%, Masking 100%, Whitening 0–15%, Aggressiveness 0.5.

## Learn

Captures a fixed noise profile from noise-only audio. Best suited to constant, continuous noise.

1. Loop the longest noise-only section you can find (ideally 1–2 s).
2. Play, click `+ Learn` for 4–5 loops, click again to stop.
3. Click `+ Learn` again on another noise-only section to accumulate it into the same profile.

### Tip

Your Learn selection should contain only noise — no voice, instrument, or room tone you want to keep. Silence at the start/end of a take or pauses between phrases work well.

## Adaptive mode

When enabled, the noise estimate follows the incoming audio instead of staying fixed. Works alone or on top of a learned profile. Good for changing noise: outdoor recordings, traffic, ocean, wandering hiss.

* `SPP-MMSE` — voice and changing noise.
* `Brandt` — steady hiss and fans.
* `Martin` — slowly changing background.

> **Note:** Adaptive costs more CPU than a fixed profile. For a stable, unchanging background, Manual Learn alone is cheaper and more predictable.

## Threshold (Broadband / Tonal)

Controls the amplitude separation of noise and useful signal levels.

* Higher threshold reduces more noise, but also suppresses low-level signal detail.
* Lower threshold preserves detail, but lets noise modulate with the signal. A good default is 0 dB.

The Linked/Unlinked switch decides whether one knob drives everything (Linked) or Broadband and Tonal get separate nudges (Unlinked, −12 to +12 dB each). Unlinked tonal needs a learned profile so peaks can be detected.

### Tip

If the noise breathes in amplitude over time (traffic, record surface), raise Threshold a few dB to cover the louder moments. If details turn watery, drop Threshold 2–4 dB before touching Reduction.

## Reduction (Broadband / Tonal)

Controls the desired amount of noise suppression in dB (0–40). Broadband covers hiss-like parts, Tonal covers hum, buzz and whistle only — e.g. reduce unpleasant buzz while leaving unobjectionable hiss.

Linked gives one master fader; Unlinked splits into Broadband + Tonal faders plus the Curve button underneath.

> **Note:** Strong suppression also degrades low-level signal. Apply only as much as needed to make the noise unobjectionable.

## Smoothing Method (Quality)

Selects the denoising character and CPU cost. Switching is gapless and keeps the profile.

* `Temporal` — fast, lowest CPU and latency. Best for live use and transients.
* `Patch-Based NLM` — texture and detail preservation.
* `NLM + DFTT Refinement` — tonal and difficult material.
* `Collaborative BM3D` — smoothest on steady noise, highest CPU.

## Artifact control (Smoothing / Masking / Whitening / TP)

**Smoothing (0–100%)** reduces musical-noise artifacts ("chirpy", "watery" bubbling) by smoothing gain across frames. Too much smears transients — enable TP to compensate.

**Transient Protection (TP)** freezes gain updates on transient bins so hits and consonants survive heavy smoothing. The indicator sits top-right of the display and is clickable.

**Masking Protect (0–100%)** is a psychoacoustic guard for quiet details: where noise is inaudible it backs off processing to preserve signal integrity. Leave at 100% unless noise leaks through, then lower slightly.

**Whitening (0–100%)** shapes the residual floor toward white noise instead of the original colored shape. At 0 the residue keeps the original spectrum; higher values sound more neutral. 10–30% hides artifacts nicely without detaching the background from the scene.

## Noise spectrum display

The center display shows, during playback and processing:

* **Input** — spectrum of the incoming signal.
* **Output** — spectrum of the denoised signal.
* **Noise profile (orange)** — learned profile plus Threshold offset.
* **Residual floor** — desired noise floor after denoising, shifted by the Reduction Curve.
* **Tonal peaks** — markers over detected hum/whistle bins (Unlinked tonal acts here).

## Reduction Curve

Enables a per-frequency bias line (green, ±24 dB, up to 25 points): higher points reduce less in that region, lower points reduce more. For example, ease off below 150 Hz to protect body and push at 5–8 kHz for hiss. Double-click adds points, drag shapes them, `↺` flattens. The Smoothing slider interpolates between points.

## Delta / Bypass (monitoring)

**Delta** solos what is being removed. Clearly audible voice or instrument in Delta means you are going too far.

**Bypass** is a click-free A/B with latency compensation. The engine keeps running so toggles never jump in time.

## Reset

The `↺` button deletes the profile and returns to pass-through. Frame Size / Low Latency changes also rebuild the engine and clear the profile by design — re-learn afterwards.

## Advanced settings

**Frame Size (Options menu `▼`, 23/32/46/64/93 ms)** trades time vs frequency resolution. 23–32 ms reacts faster and smears transients less; 46 ms is the default; 64–93 ms resolves hum harmonics better. Re-learn the profile after changing it.

**Low Latency (~11 ms)** locks to Temporal for live use. Re-learn after toggling.

**Aggressiveness (−1 to +1)** selects which statistic of the learned noise to use: −1 Median (safest), 0 Mean (neutral), +1 Mean + 2σ (most aggressive). Live while stopped — the orange profile moves as you drag.
