# Lantern Ramp

Interactive inclined plane laboratory for the classroom.

Adjust the angle of the ramp, the coefficient of friction, and the mass of the block. Watch the block stay put or slide, measure the time to travel a fixed distance, and compare the observed acceleration with the theoretical value \( a = g (\sin\theta - \mu \cos\theta) \).

Everything runs in the browser. Settings are remembered with localStorage. No accounts, no network calls, no API keys.

Open `index.html` in any modern browser.

## Controls

- Angle: 0–60 degrees
- Friction coefficient μ: 0–1.0
- Mass: 0.5–10 kg (affects display only; acceleration is independent of mass)
- Gravity: 9.8 m/s² fixed
- Start / Pause / Reset
- Distance marker: 1.0 m along the ramp

## Theory

The component of gravity parallel to the ramp is \( mg \sin\theta \).  
The maximum static friction is \( \mu_s N = \mu mg \cos\theta \) (we use the same μ for kinetic).  
Net force down the ramp: \( mg\sin\theta - \mu mg\cos\theta \).  
Acceleration: \( a = g(\sin\theta - \mu\cos\theta) \) when positive, otherwise the block remains at rest.

Measured acceleration is computed from the time taken to travel 1 m after release.

## Files

- `index.html` — the complete application
- `style.css` — styles
- `README.md` — this file

Part of the Lantern Bench series of classroom tools.
