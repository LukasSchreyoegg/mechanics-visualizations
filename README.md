# Mechanics visualizations

Lukas Schreyögg · Physics B.Sc., TU Munich

I took Experimental Physics 1 and Theoretical Physics 1 (classical mechanics) at TU Munich. I wanted to play with the situations from the lectures and exercises instead of only calculating them, so I build one interactive page per topic: a scene where you set the parameters yourself and read off the numbers, the model behind it, and a check of the numerics against an exact result.

**Try it:** https://lukasschreyoegg.github.io/mechanics-visualizations/

## Topics

The pages are grouped by topic. Each group has its own overview page and its own README with the details, the checks and the limitations of every page.

- **[Motion](motion/README.md)**: projectile motion with launch height, angle and speed; a block on a slope with friction and a pulley
- **[Energy and momentum](energy-momentum/README.md)**: a ball on a track you can shape, with turning points and period; collisions on a track or a table; the rocket
- **[Rotating frames](rotating-frames/README.md)**: a ball on a string and a ball across a turntable, seen from outside and turning along; the Foucault pendulum
- **[Orbits](orbits/README.md)**: Kepler orbits around the Sun or the Earth from any start; scattering of α particles on a nucleus, of comets at the Sun and of a billiard ball, with Rutherford's formula
- **[Oscillations](oscillations/README.md)**: a driven or free oscillator with its resonance and all damping cases; the pendulum at large amplitudes; coupled pendulums; the chaotic double pendulum; parametric resonance
- **[Rigid bodies](rigid-body/README.md)**: a rolling race of a sphere, a cylinder, a tube, a ring and a sliding block, with rolling and slipping; free rotation about the principal axes (tennis racket theorem); the gyroscope with precession and nutation
- **[Waves](waves/README.md)**: pulses, plucks and standing waves on a string; a wave packet with group and phase velocity; the Doppler effect and the Mach cone
- **[Fluids](fluids/README.md)**: Bernoulli in a Venturi tube; viscous flow in a pipe and a ball at its Stokes terminal velocity; buoyancy
- **[Analytical mechanics](analytical-mechanics/README.md)**: the principle of least action; a bead on a rotating hoop; phase space and Liouville's theorem

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.

## How it was made

I built this together with Claude (Anthropic) as a coding assistant. The idea, the choice of what to show and the physics checks are mine. Most of the JavaScript was written by Claude.
