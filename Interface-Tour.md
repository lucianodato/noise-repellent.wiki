# Interface Tour

## Top bar

![Smoothing method](images/smoothing-method.png)
**Smoothing Method** — pick by material, none is "better": `Temporal` (fast/low CPU), `Patch-Based NLM` (texture/detail), `NLM + DFTT` (tonal/difficult), `BM3D` (smooth/steady). Switching is gapless, profile is kept.

![Noise profile](images/noise-profile.png)
**Noise Profile** — `Learn Noise` captures (click `+ Learn` again to accumulate another section). `Adaptive` tracks continuously, alone or on top of Learn. `↺` clears back to pass-through.

![Delta Bypass](images/delta-bypass.png)
**Delta** solos what you're removing — if you hear clear voice in it, back off. **Bypass** is click-free A/B.

## Middle: visualizer

![Legend](images/visualizer-legend.png)
Dark blue = Input, orange = Noise Profile, light blue = Output.

![Tonal peaks](images/tonal-peaks.png)
Red labels = detected hum/resonance peaks. Only shown when Unlinked + a profile is learned.

![TP](images/tp-led.png)
**TP** = Transient Protection. Click to freeze reduction on hits/consonants so smoothing doesn't smear them.

Full views:

![Tonal view](images/overview-tonal.png)
![Curve view](images/overview-curve.png)

## Left / Right faders

![Reduction](images/reduction-unlinked.png)
**Reduction (left, 0–40 dB)** — how much to turn noise down.

![Threshold](images/threshold-unlinked.png)
**Threshold (right, -12 to +12 dB)** — shifts detection. Up = more aggressive.

`Linked` = one knob. `Unlinked` = separate `BROADBAND` + `TONAL` faders — de-hum without dulling voice. Tonal needs a learned profile.

![Curve toggle](images/curve-toggle.png)
`Curve` button enables the per-frequency bias line:

![Curve](images/reduction-curve.png)
Green line. Double-click adds points, drag to shape (e.g. less below 150 Hz, more at 5–8 kHz), `↺` flattens. `ADVANCED ▼` opens the bottom panel.

## Options menu (top-left ▼)

* `Frame Size 23/32/46/64/93 ms`: 23–32 for drums/transients, 46 default, 64–93 for hum. Changing it clears the profile — re-learn.
* `Low Latency ~11 ms`: live/jam use. Locks to Temporal, clears profile, installs safe defaults.
