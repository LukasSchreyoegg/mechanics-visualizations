# Oscillations

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Things that swing: a driven oscillator with its resonance, the pendulum at large amplitudes, two coupled pendulums, the chaotic double pendulum and a swing pumped by moving its suspension point.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/oscillations/

## Driven oscillator

![A block on a spring with x(t) and the resonance curve](oscillator/preview.png)

When does an oscillator swing the most? A block on a spring with a damper, pushed by a force F₀ cos Ωt. Two rows of buttons choose what you look at: driven or free (no drive), and the damping case: undamped, underdamped, critical or overdamped. The damping buttons set the damping relative to the critical value 2√(km), so they stay right when you change mass or spring; the damping slider moves freely between them. You set mass, spring constant, damping, drive amplitude and frequency (also by dragging in the resonance curve), or drag the block to start it elsewhere. Below the block its position over the last 20 s, with the transient, the beats and the steady amplitude; for a free, underdamped block also the decaying envelope. On the right the resonance curve A(Ω) and the phase lag φ(Ω). The numbers: steady amplitude, ω₀, damping and regime, ω_d, the resonance frequency and the amplitude there, the quality factor, the phase lag, the static deflection, the decay time of the transient, the beat period and the mean power fed in.

### How it works

The page uses the exact solution of m ẍ + b ẋ + kx = F₀ cos Ωt: the steady response A cos(Ωt − φ) plus the free solution for the given start, for all damping cases. With γ = b/2m: undamped and underdamped it swings with ω_d = √(ω₀² − γ²) under the envelope e^(−γt); critical (γ = ω₀) it returns as fast as possible without overshooting; overdamped it creeps back with two real decay rates.

### Does it give the right numbers?

- Position after 10 s (driven at 2.8 rad/s, ω₀ = 3.162 rad/s, from 5 cm), Runge–Kutta: −53.354764271 cm, the same as the exact solution
- Steady amplitude at Ω_res for γ = 0.5/s, from a 62 s simulation: 32.025631 cm, formula F₀/(2mγω_d) 32.025631 cm
- Free and damped: energy left after one period 0.671942591, e^(−2γT_d) = 0.671942591

### Limitations

A linear spring and damping proportional to the velocity, no friction on the floor.

## Pendulum

![A pendulum next to its small-angle approximation, with the period against the amplitude](pendulum/preview.png)

How much slower is a wide swing? You drag the bob to any angle up to 179°, or drag in the diagram of the period against the amplitude; next to it swings a pendulum that obeys the small-angle approximation with the same amplitude, overlaid or side by side, and the two drift apart. Each pendulum counts its swings. Presets: a pendulum clock (5°), the seconds pendulum, 90° and almost upright. Length, mass and Earth, Moon or Mars are free; arrows show the velocity, the weight and the rod force, and the playback can be slowed down or sped up. On the right the period against the amplitude (exact, 1 + θ₀²/16 and the logarithmic limit near the top) and both angles over time. The numbers: the exact period, T₀ = 2π√(ℓ/g), how much longer the swing is, the error of the estimate, after how many swings the two are half a swing apart, the largest speed and the rod force at the bottom and at the turning point (above 90° a rope would go slack).

### How it works

The motion θ̈ = −(g/ℓ) sin θ is integrated with Runge–Kutta in real time. The exact period T = 4√(ℓ/g) K(sin θ₀/2) uses the complete elliptic integral, computed with the arithmetic-geometric mean. Near the top T/T₀ ≈ (2/π) ln(8/(π − θ₀)) grows without bound. The rod force is mg(3 cos θ − 2 cos θ₀).

### Does it give the right numbers?

- Released from 120° (ℓ = 1 m): period from the simulation 2.754089829 s, from the elliptic integral 2.754089829 s
- Energy E/(mℓ²) after 10 swings: 4.9050000000 1/s², unchanged
- At 10°: T/T₀ = 1.0019071881 from K, the series 1 + θ₀²/16 + 11θ₀⁴/3072 gives 1.0019071815 (the next term is about 7 · 10⁻⁹)
- At 179.5°: T/T₀ = 4.342286 from K, the logarithmic limit gives 4.342266

### Limitations

A point mass on a massless rod, no friction, no air.

## Coupled pendulums

![Two pendulums joined by a spring with their displacements and energy shares](coupled-pendulums/preview.png)

How does the energy move over? Two equal pendulums joined by a spring. You drag the bobs to choose the start, drag the spring up or down the rods, or pick a preset (only left, in step, opposite), and set spring, its height, length and mass. Small pairs beside them show the two normal modes with their frequencies. Below, both displacements with their slow envelope, or the two normal-mode coordinates, and the energy of each pendulum and of the spring over time. In step and opposite keep their shape; any other start moves the energy from one pendulum to the other and back. The numbers: both mode frequencies, the beat period, the time for the energy to move over, how many swings that takes, the coupling and the largest share that can move over.

### How it works

The small-angle equations separate into the sum and the difference of the two angles, which swing with ω₁ = √(g/ℓ) and ω₂ = √(g/ℓ + 2kd²/(mℓ²)), d the height of the spring below the pivots: a spring higher up couples more weakly. The page uses this exact solution.

### Does it give the right numbers?

- Left angle after 30 s (k = 2 N/m at d = 0.7 ℓ, start only left), Runge–Kutta: 1.140709628°, the normal-mode solution gives 1.140709627°
- Total energy after 30 s unchanged (0.1643410980 J)
- Period of the opposite mode from the simulation 1.831435537 s, 2π/√(g/ℓ + 2kd²/(mℓ²)) = 1.831435537 s

### Limitations

Small angles, a massless spring, no friction.

## Double pendulum

![Two double pendulums started a tiny angle apart, with their difference on a log scale](double-pendulum/preview.png)

How fast does a tiny difference grow? Two double pendulums, white and grey, start almost the same way: the lower rod of the grey one is turned by δ = 10⁻⁹ to 10⁻¹ rad more. Overlaid you see the moment they split, side by side each on its own. You drag the white bobs or use the sliders for the start, the upper length, and the length and mass ratio; presets: a small swing, the two normal modes (which stay together), both rods horizontal, a high start and a wild one. While it runs, the page measures the Lyapunov exponent λ. The diagrams: the difference on a logarithmic scale with the prediction δe^(λt), and the horizontal position of both lower bobs. The numbers: when they become visibly different and when λ predicts it, λ and the doubling time, the difference now, the frequencies and shapes of the two normal modes, whether either rod can flip over, and how well the integration keeps the energy.

### How it works

The Lagrange equations of the double pendulum are integrated with Runge–Kutta, at most 1/2000 s per step, for both pendulums with the same steps. A third copy, 10⁻⁸ away, is pulled back every 0.05 s; the logarithms of how far it has moved, divided by the time, give λ (Benettin's method). The difference reaches 0.1 rad after about ln(0.1/δ)/λ. The normal modes come from m₁ℓ₁ℓ₂ω⁴ − (m₁ + m₂)g(ℓ₁ + ℓ₂)ω² + (m₁ + m₂)g² = 0. A rod can flip over only if the energy exceeds 2m₂gℓ₂ (lower) or 2(m₁ + m₂)gℓ₁ (upper).

### Does it give the right numbers?

- Energy after 20 s of a wild start (120°, −20°): 30.021615389 J against 30.021615390 J at the start
- Tiny swings in the two normal-mode shapes (equal masses and lengths): periods 2.6210524 s and 1.0856755 s, linear theory 2π/√(g/ℓ (2 ∓ √2)) gives the same
- Unequal pendulum (m₂/m₁ = 0.5, ℓ₂/ℓ₁ = 1.5), faster normal mode: 1.4185034 s from the simulation and from the quartic equation

### Limitations

Point masses on massless rods, no friction. Once the difference has grown to about 10⁻¹³ of the angles, rounding errors take part as well.

## Parametric resonance

![A pendulum with a moving suspension point and the stability map](parametric/preview.png)

How does a swing get going? The suspension point of a pendulum moves up and down, like a child pumping a swing. You set the drive frequency as a multiple of the pendulum's own frequency, the amplitude of the pivot (drawn to scale, also by dragging its end stop), the start angle, the damping and the length, or drag the ring in the map, which shades where small swings grow. Presets: pumping at twice the frequency, just outside the band, the second tongue at Ω = ω₀, below the damping threshold, and no pumping. At twice the pendulum's frequency a swing grows exponentially from a tiny start; at large angles it falls out of step and stops growing. The angle diagram shows θ(t) with the linear Mathieu equation dashed, or the amplitude on a log scale with the predicted growth. The numbers: the pumping strength h = aΩ²/g, both frequencies, how fast small swings grow (from Floquet theory and measured), the width of the unstable band, the threshold h > 4γ/ω₀ and the largest angle so far.

### How it works

In the frame of the pivot, gravity pulses: θ̈ + 2γθ̇ + ω₀²(1 + h cos Ωt) sin θ = 0. The animation integrates this nonlinear equation and, alongside, the linear (Mathieu) one. The map integrates the linear equation over one drive period for every point and shades where a Floquet multiplier is larger than 1. Near Ω = 2ω₀ + ε small swings grow at μ = ½√((hω₀/2)² − ε²) − γ.

### Does it give the right numbers?

- Growth rate at Ω = 2ω₀, h = 0.02: 0.0049999 per unit ω₀t, first-order theory h/4 = 0.005
- With damping γ = 0.004 ω₀: 0.0010000, h/4 − γ/ω₀ = 0.0010000
- Upper edge of the unstable band for h = 0.02: 2.0099874, second order √(4 + 2h + h²/8) = 2.0099876
- The nonlinear simulation from 10⁻⁶ rad (h = 0.3) grows by 10.485737 from drive period 20 to 30, the Floquet multiplier predicts 10.485788

### Limitations

A point mass on a massless rod, damping proportional to the velocity, the pivot moving exactly sinusoidally. The map is for small swings.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
