# Parameters Guide

Start values that work for most material: Reduction 12 dB, Threshold 0 dB, Smoothing 20–40%, Masking 100%, Whitening 0–15%, Aggressiveness 0.5.

## Noise profile

* **Learn Noise** — capture from noise-only audio. Supports accumulation across sections.
* **Adaptive + method** — `SPP-MMSE` voice/dynamic, `Brandt` steady hiss/fans, `Martin` slow background. Standalone or on top of Learn.
* **Reset ↺** — delete profile.

## Reduction (left)

* **Reduction 0–40 dB** — master amount. Lower until clean.
* **Tonal Reduction (Unlinked)** — hum/whistle only.
* **Curve** — per-frequency bias, ±24 dB. Protect lows, push highs for hiss.

## Threshold (right)

* **Threshold -12 to +12 dB** — detection nudge. If details get watery, drop Threshold 2–4 dB before touching Reduction.
* **Tonal Threshold (Unlinked)** — separate nudge for hum peaks.

## Advanced (bottom panel)

![Smoothing](images/adv-smoothing.png)
**Smoothing 0–100%** — removes bubbling/musical artifacts. Too much blurs transients — enable TP.

![Masking](images/adv-masking.png)
**Masking Protect 0–100%** — psychoacoustic guard for quiet details. Leave at 100% unless noise leaks, then lower slightly.

![Whitening](images/adv-whitening.png)
**Whitening 0–100%** — makes leftover noise white instead of colored. 10–30% hides artifacts.

![Aggressiveness](images/adv-aggressiveness.png)
**Aggressiveness -1 to +1** — which statistic of the learned noise to use: `-1 Median` safest, `0 Mean` neutral, `+1` most aggressive. Live while stopped — watch the orange profile move.

## Monitoring

* **Delta** — residual listen. Voice clearly audible = going too far.
* **Bypass** — latency-compensated A/B. Engine keeps running so toggles never jump.
