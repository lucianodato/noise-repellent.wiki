# Interface Tour

Overview of the window. What each control does lives in [[Parameters Guide]].

## Full window — no profile yet

![No profile](images/overview-basic.png)

Top bar holds the smoothing method, the profile cluster (Learn / Adaptive / Reset) and the monitoring buttons (Delta / Bypass). The center is the spectrum display, flanked by Reduction faders on the left and Threshold faders on the right. The bottom strip holds the four artifact sliders; the footer shows the hint (left) and the engine status (right).

## Full window — learned tonal profile

![Learned tonal profile](images/overview-tonal.png)

Once a profile exists, the orange noise profile appears in the display with tonal-peak markers over detected hum and whistle. Reduction and Threshold can be unlinked here into separate Broadband + Tonal faders, so tonal parts get their own amounts.

## Full window — reduction curve enabled

![Curve enabled](images/overview-curve.png)

Enabling the Curve button under the Reduction faders overlays the green per-frequency bias line on the display. Double-click adds points, dragging shapes them: less reduction where the signal body lives, more where the hiss sits.

## Regions at a glance

* **Top bar** — smoothing method, Learn / Adaptive / Reset, Delta / Bypass.
* **Center** — spectrum display: input, output, noise profile, residual floor, curve, tonal peaks, transient-protection indicator.
* **Left / Right** — Reduction and Threshold faders, each with a Linked/Unlinked switch.
* **Bottom** — Smoothing, Masking, Whitening, Aggressiveness sliders.
* **Footer** — contextual hint for the next step (left), engine status readout (right).
