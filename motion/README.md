# Motion

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

How things move under a force: a thrown ball and a block on a slope.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/motion/

## Projectile motion

![A ball thrown from a platform with its highest point and landing point](projectile/preview.png)

Throw a ball: how far, how high, how long? Aim with the arrow (direction = launch angle from 0° to 90°, length = launch speed) and drag the top of the platform to set the launch height, then let go to throw; sliders set exact values. The picture marks the highest point and the landing point with their times, on a grid in metres. Below it: the range, the time in the air, the time to the highest point, the highest point above the ground, and the speed and angle at landing, plus the best angle for the current speed and height (with a button to use it). Options: air resistance (drag ∝ v², with the same throw without air dashed), velocity arrows with their components, and Earth, Moon or Mars.

### How it works

A tennis ball (57 g, 6.7 cm, c_w = 0.5). Earth g = 9.81 m/s² with air 1.2 kg/m³, Mars 3.71 m/s² with 0.020 kg/m³, Moon 1.62 m/s² without air. Paths are integrated with Runge–Kutta (4th order, 1/240 s); the landing point is found between the last two steps. Without air the numbers come from the exact formulas, with air from the computed path; the best angle with air is found by a golden-section search. Long flights are played faster, shown in the corner.

### Does it give the right numbers?

From 15 m at 20 m/s and 30°, without air:

- Range 52.715414 m (v₀ cos α · T)
- Time in the air 3.043526 s ([v₀ sin α + √(v₀² sin²α + 2gh)]/g)
- Landing speed 26.349573 m/s (√(v₀² + 2gh))
- Best angle from 15 m at 20 m/s by searching the computed ranges: 37.1994° (tan α* = v₀/√(v₀² + 2gh))
- With air: a tennis ball falling 3 s from rest reaches 19.692769 m/s (v_T tanh(gt/v_T))

### Limitations

No spin (no Magnus force), no wind, constant drag coefficient; the platform does not get in the way of steep throws.

## Incline

![A block on a slope with its weight split into two parts and the forces along the slope against the angle](incline/preview.png)

A block on a slope: does it slide, and how fast? Drag the block to its start and the top corner of the slope to set the angle; optionally a rope runs over a pulley at the top to a hanging mass. Masses, static and sliding friction and a push at the start are sliders. The forces on the block are drawn with their values (weight, normal force, static or sliding friction, rope force, and the two parts of the weight), and a diagram shows the velocity along the slope over time. The run plays at ¼ speed by default (½ speed and real time are pills). The geometry view splits the weight into m₁g sin α along the slope and m₁g cos α into it, with the right angle and the angle α between the weight and the part into the slope marked, and replaces the diagram by the forces along the slope against the angle: the pull down the slope (with the rope |m₂g − m₁g sin α|), the largest static friction μ_s m₁g cos α and the sliding friction μ_k m₁g cos α, with the angles where the block moves shaded and the angle from which the weight wins; dragging in this diagram sets the angle. Below the picture: what the block does (stays, slides down, moves up, stops and slides back), the acceleration in each phase, all forces, the time to the end and the speed there, and the steepest angle at which it stays (tan α = μ_s).

### How it works

The motion is computed in phases of constant acceleration: at rest the static friction decides whether the block starts, while sliding the friction points against the velocity, and a new phase starts whenever the block stops. Both masses move together, a = [m₂g − m₁g sin α ∓ μ_k m₁g cos α]/(m₁ + m₂), rope force T = m₂(g − a). Slope 3 m long, massless rope, frictionless pulley; the run ends at the bottom, at the pulley, or when the hanging mass reaches the floor.

### Does it give the right numbers?

- No friction, 25°, from 2.5 m: time to the bottom 1.055631532 s (√(2d/(g sin α)))
- Rope, friction, 20°: kinetic energy at the end 7.290494554 J, the work of all forces 7.290494554 J (work–energy theorem, not used in the code)
- Pushed up at 2.5 m/s on 35°: distance until it stops 0.353461307 m (v₀²/(2g(sin α + μ_k cos α)))
- Angle at which it starts to slide, by bisection on the simulation: 24.227745° (arctan μ_s for μ_s = 0.45)

### Limitations

Constant friction coefficients, the block treated as a point for the forces, no tipping.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
