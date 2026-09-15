# Parameters Guide

One section per control. Window layout is in [[Interface Tour]].

Starting point for most material: Reduction 12 dB, Threshold 0 dB, Smoothing 20–40%, Masking 100%, Whitening 0–15%, Aggressiveness 0.5.

## Smoothing Method

![Smoothing method](images/smoothing-method.png)

Four characters, none outranks the others. `Temporal`: fast, lowest CPU. `Patch-Based NLM`: texture and detail. `NLM + DFTT Refinement`: tonal and difficult material. `Collaborative BM3D`: smooth and steady noise. Switching is gapless and keeps the profile.

## Learn Noise

Part of the group shown below:

![Noise profile](images/noise-profile.png)

Captures a static profile from noise-only audio. Click `+ Learn` again to accumulate another section into the same profile. Stop before mixing.

## Adaptive + method

Part of the group shown below:

![Noise profile](images/noise-profile.png)

Continuous estimation. Works alone or on top of a learned profile. `SPP-MMSE`: voice and changing noise. `Brandt`: steady hiss and fans. `Martin`: slowly changing background.

## Reset profile

Part of the group shown below:

![Noise profile](images/noise-profile.png)

The `↺` button. Deletes the profile, returns to pass-through.

## Delta (residual listen)

Part of the group shown below:

![Delta Bypass](images/delta-bypass.png)

Solos what is being removed. Clearly audible voice or instrument = going too far.

## Bypass

Part of the group shown below:

![Delta Bypass](images/delta-bypass.png)

Click-free A/B with latency compensation. Engine keeps running so toggles never jump in time.

## Reduction toggle (Linked / Unlinked)

![Reduction toggle](images/reduction-toggle.png)

Linked = one knob for everything. Unlinked = separate Broadband + Tonal faders. Unlinked tonal needs a learned profile to detect peaks.

## Reduction fader (Broadband)

![Reduction single](images/reduction-single.png)

Master amount, 0–40 dB. Lower until artifacts disappear.

## Tonal Reduction fader

![Reduction dual](images/reduction-dual.png)

Right fader of the Unlinked pair. Hum and whistle only, 0–40 dB. Use it to de-hum without dulling the signal.

## Reduction Curve

![Curve toggle](images/curve-toggle.png)

Enables the per-frequency bias line:

![Curve](images/reduction-curve.png)

Green line, ±24 dB. Double-click adds points, drag shapes them, `↺` flattens. Example: less below 150 Hz to protect body, more at 5–8 kHz for hiss.

## Threshold toggle (Linked / Unlinked)

![Threshold toggle](images/threshold-toggle.png)

Same link logic as Reduction, independent switch: separate Broadband vs Tonal detection nudge.

## Threshold fader (Broadband)

![Threshold single](images/threshold-single.png)

Shifts the whole noise floor −12 to +12 dB. Up = more aggressive. If details get watery, drop this 2–4 dB before touching Reduction.

## Tonal Threshold fader

![Threshold dual](images/threshold-dual.png)

Right fader of the Unlinked pair. Separate nudge for hum peaks only.

## Smoothing

![Smoothing](images/adv-smoothing.png)

0–100%. Removes bubbling and musical-noise artifacts across frames. Too much blurs transients — enable TP.

## Transient Protection (TP)

![TP](images/tp-led.png)

Freezes gain updates on transient bins so smoothing doesn't smear hits and consonants.

## Masking Protect

![Masking](images/adv-masking.png)

0–100%. Psychoacoustic guard for quiet details. Leave at 100% unless noise leaks through, then lower slightly.

## Whitening

![Whitening](images/adv-whitening.png)

0–100%. Reshapes leftover noise toward white instead of colored. 10–30% hides artifacts nicely.

## Aggressiveness

![Aggressiveness](images/adv-aggressiveness.png)

−1 to +1. Which statistic of the learned noise to use: −1 Median (safest), 0 Mean (neutral), +1 Mean + 2σ (most aggressive). Live while stopped — the orange profile moves as you drag.

## Options menu (Frame Size / Low Latency)

Top-left `▼`. Frame Size 23/32/46/64/93 ms: 23–32 for transients, 46 default, 64–93 for hum resolution. Low Latency ~11 ms: live use, locks to Temporal. Both rebuild the engine and clear the profile — re-learn afterwards.
