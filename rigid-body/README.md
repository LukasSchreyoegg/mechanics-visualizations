# Rigid bodies

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Bodies that turn as well as move: the rolling race, free rotation about the principal axes and the gyroscope. From Experimental Physics 1 and Theoretical Physics 1 at TU Munich.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/rigid-body/

## Rolling race

![A block, a solid sphere, a solid cylinder, a thick tube and a thin ring racing down a ramp](rolling/preview.png)

Which shape rolls down the ramp first? A frictionless block, a solid sphere, a solid cylinder, a hollow sphere, a thick tube and a thin ring start together. You drag the top of the ramp to set the slope and pick the surface (rubber on concrete, wood on wood, steel on ice, no friction); on a steep slope with little friction the bodies slip instead of rolling. Mass and size do not matter, only how far the mass sits from the axis. Next to the race: the speed of every body over time, how the energy is split into translation, rotation and heat, and a free-body diagram of the chosen body with its forces or the velocities of its points. The numbers: finish times and order, acceleration, friction force, final speed and the shares of the energy.

### How it works

With I = β m r² and rolling without slipping (v = ω r), the energy m g h is shared as ½ m v² (1 + β), so v_end = √(2 g h / (1 + β)): m and r cancel. With forces: m a = m g sin α − f and I ω̇ = f r give a = g sin α / (1 + β) and f = m g sin α · β / (1 + β), the same as turning about the contact point with I_P = I_S + m r² (Steiner). If the needed friction exceeds μ m g cos α the body slips, and the page switches to a = g (sin α − μ cos α) with heat at the contact point.

### Does it give the right numbers?

α = 20°, L = 2 m, μ = 0.4; the simulation solves the contact problem in every step (velocity Verlet, Δt = 0.25 ms):

- Solid sphere: finish time 1.291914187 s from the simulation and from t = √(2L/a)
- Solid cylinder 1.337258229 s, thick tube 1.415221085 s, thin ring 1.544132797 s, frictionless block 1.091866772 s, each equal to the formula to about 10⁻¹³
- Energy at the finish: translation + rotation + heat = m g h = 6.710435212 J for every body

### Limitations

Rigid bodies on a rigid surface, no rolling resistance, no air drag, one coefficient for static and sliding friction, uniform bodies. Bodies are drawn larger than to scale when the true radius would be too small to see.

## Free rotation

![Why does a spinning phone flip over?](free-rotation/preview.png)

**Why does a spinning phone flip over?** Spin the box about its axis of smallest or largest moment of inertia and it keeps spinning; spin it about the middle axis and it flips over again and again. Drag the scene to turn the view.

The model, its limits and a check of the numerics against an exact result are under *How it works* and *Check* on the page.

## Gyroscope

![Why doesn't a spinning wheel fall off its stand?](gyroscope/preview.png)

**Why doesn't a spinning wheel fall off its stand?** Gravity's torque turns the angular momentum sideways, so the axle swings around (precession) and nods (nutation) instead of falling. Drag the wheel to set its tilt; drag elsewhere to turn the view.

The model, its limits and a check of the numerics against an exact result are under *How it works* and *Check* on the page.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
