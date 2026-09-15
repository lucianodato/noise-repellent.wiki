# Tips and Troubleshooting

## Recipes

* **Voice + fan/hiss:** Manual Learn, Temporal or BM3D, Reduction 10–14 dB, Smoothing 20–40%, Whitening ~15%.
* **Guitar amp hum:** Manual Learn, Unlink Reduction + Threshold, NLM + DFTT, higher Tonal Reduction, lower Broadband. Curve: dip below 100 Hz.
* **No silence to learn:** Adaptive SPP-MMSE standalone, Aggressiveness ~0.5, Masking 100%.
* **Drums smeared:** frame 23/32 ms, lower Smoothing, TP ON.

## General advice

* Reduce, don't remove. Gentle + second instance (re-learn each) beats one harsh pass.
* Noise varies across sections? Automate or use different settings per part.
* Always check Delta — residue should be noise, not signal.
* A spectrogram helps you see what you're doing.

## Troubleshooting

* **No effect:** status says `NO PROFILE` — Learn again. Frame Size / Low Latency changes clear the profile by design.
* **Watery/robotic voice:** too much Reduction or Threshold too high. Lower Threshold 3 dB first, then Reduction. Raise Masking, move Aggressiveness toward Median (-1).
* **Pumping on transients:** enable TP, lower Smoothing.
* **Latency jump:** normal after Frame Size / Low Latency change (re-reported to DAW). Smoothing Method changes don't affect latency.
* **Lost settings?** Profiles + knobs persist with the DAW session automatically.
