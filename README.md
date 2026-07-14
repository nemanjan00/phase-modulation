# Modulation Playground — it's all phase

An interactive, single-file companion to the
[2D phased array simulation](https://github.com/nemanjan00/phased-array-simulation-2d):
a playground for AM, PM and FM built around one idea —

> every modulated carrier is `s(t) = A(t) · sin(2πf_c·t + φ(t))`,
> and FM is nothing more than phase modulation of the integrated message.
> In fact you can reproduce *any* signal with a unit sine wave by doing
> nothing but moving its phase.

**No build, no dependencies** — everything lives in one `index.html`. Open it
in a browser and you're running.

## Views

### Time domain (scope)
Three synced strips over a scrolling window:
- **x(t)** — the message (sine / triangle / square / sawtooth)
- **s(t)** — the modulated carrier, with the ±A(t) envelope dashed for AM
- **φ(t)** and **fᵢ − f_c** — excess phase and instantaneous frequency,
  auto-scaled, so you can *see* the FM ↔ PM duality: in PM the phase copies
  the message, in FM the frequency does (and the phase copies its integral)

### Phasor — "the wave is the dot's shadow"
The signal as a rotating arrow, with degree ticks and a live angle
arc/readout. The dot's height is projected sideways and streamed off to the
right as a live waveform, so the circle and the wave are visibly one object:
- **carrier frame** — subtract the carrier rotation (I/Q baseband view):
  AM traces a straight line through the origin, PM/FM swing along the circle
- **phase-only** — the same s(t) re-expressed as **sin(ψ(t))**: a unit-length
  phasor pinned to the circle where *only the angle moves*.
  **FM**: ψ runs around the circle faster or slower.
  **AM**: ψ runs faster, slower, even **backwards and forwards** (the arrow
  turns orange when it reverses) — amplitude reproduced without touching
  amplitude. A white dashed trace in the scope overlays sin(ψ) on s(t) to
  prove they are identical.

### Spectrum
A live FFT (Hann-windowed, 0.125 Hz bins) of the modulated signal:
carrier + two sidebands for AM, Bessel sideband forests growing with β for FM.
Off by default (toggle in the Playback panel) — the circle and the scope
carry the intuition; bring in the spectrum when someone asks why FM needs
more bandwidth.

## Modes

- **AM** — `s = [1 + m·x(t)]·sin(2πf_c t)`, depth up to 1.5 so you can show
  overmodulation folding the envelope
- **PM** — `s = sin(2πf_c t + Δφ·x(t))`
- **FM** — `s = sin(2πf_c t + 2πΔf·∫x dτ)`, with a live β = Δf/f_m readout
- **Script** — your code returns `{A, phi}` every sample:

  ```js
  // FM built by hand — nothing changes but the PHASE:
  const dev = 3; // frequency deviation, Hz
  return { A: 1, phi: 2 * Math.PI * dev * msgInt };
  // AM instead?  return { A: 1 + 0.8 * msg, phi: 0 };
  ```

## How the phase-only view works

Any signal with |s| ≤ 1 equals sin(ψ) for a continuous phase track ψ(t).
The tool marches ψ forward in 1/1024 s steps, at each step choosing the
arcsin branch closest to a velocity-extrapolated prediction. The
extrapolation is what disambiguates the top of the circle: FM sails over it
(velocity carries through), while an AM envelope turning around below the
peak sends ψ smoothly through zero velocity and backwards.

## Conventions

Same as the phased-array sim: screen-coordinate angles (0° right, 90° down,
clockwise), and the phasor's Q axis points down.

## License

Do whatever you like with it. If it helps you teach or learn modulation,
that's the point.
