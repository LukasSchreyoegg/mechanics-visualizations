# Energy and momentum

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Energy conservation for a ball on a track you can shape, collisions where momentum is conserved and energy may be lost, and the rocket.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/energy-momentum/

## Energy landscape

![A ball on a track with its energies over time](energy-landscape/preview.png)

A ball on a track: where does it turn, how fast, how long? A small ball slides without friction on a track h(x) (a bead on a wire). Above: the track with its height on the left axis and the potential energy U = mgh on the right axis, the total energy as a dashed line (drawn as the height E/(mg) it could reach), the kinetic energy as the gap at the ball, the turning points and the regions it cannot reach shaded. Below: total, kinetic and potential energy over the last 12 seconds. Drag the ball along the track to choose its start; start speed, mass and friction are sliders. A heavier ball has more potential and kinetic energy in the same place, but moves the same way. Tracks: a valley, two valleys, the cycloid (every swing takes the same time) or your own track, shaped by dragging nine handles. The numbers: total, kinetic and potential energy, height and speed, the highest point it can reach, the turning points, the period and the largest speed.

### How it works

Exact motion of a bead on a wire under gravity, (1 + h′²)ẍ + h′h″ẋ² = −gh′, integrated with Runge–Kutta in real time; friction F = −γmv along the track, reflecting walls at the ends. Your own track is a natural cubic spline through the handles. The period T = 2∫√(1 + h′²) dx / √(2g(h_E − h)) is evaluated with Gauss–Legendre after the substitution x = c − r cos θ, which removes the square-root ends.

### Does it give the right numbers?

- Valley, 40 s: largest change of the total energy 1.1 · 10⁻⁷ of E
- Cycloid, started 0.4 m and 2.0 m from the middle: period from the integral 3.356792 s both times, the tautochrone value 4π√(R/g) = 3.356792 s
- Two valleys from x = 1.55 m: one period in a finer simulation 3.254131 s, the integral gives 3.254131 s

### Limitations

One dimension in the sense of a bead on a wire: the ball slides and does not roll, and it never leaves the track.

## Collisions

![Two carts on an air track with their velocities over time](collisions/preview.png)

Two carts on an air track (1D, with a diagram of both velocities over time) or two pucks on an air table seen from above (2D). Drag a cart or puck to place it and the tip of its arrow to set its velocity; masses and bounciness e (1 elastic, 0 they stay together) are sliders, with presets (track: equal masses, heavy on light, light on heavy, they stick; table: head-on, glancing, both moving). The numbers compare before and after: velocities, total momentum, total kinetic energy, the energy turned into heat, on the table also the deflection and the angle between the paths, and the speed of the centre of mass. A box adds the momenta tip to tail, before and after. The view can follow the centre of mass, where the total momentum is zero.

### How it works

Carts and pucks with a size 10 cm · (m/1 kg)^(1/3); the time of contact is found exactly from the straight paths, the push acts along the line of centres with Newton's rule of restitution, the parts across it are unchanged. Real time, the run stops when a puck reaches the edge of the table.

### Does it give the right numbers?

The collision is also simulated as a very stiff spring with a damper (Runge–Kutta), tuned to give the bounciness e:

- Head-on, 1 kg at 2 m/s on 3 kg at −0.5 m/s, e = 0.6: velocities after, contact model against the formula, difference 2 · 10⁻¹³ m/s
- Glancing, elastic, equal masses, B at rest: angle between the paths after 90.0000°
- Glancing, 2 kg and 1 kg, e = 0.5: energy turned into heat 0.64969 J (½μ(1 − e²)u_n² = 0.64969 J)

### Limitations

No friction and no spin; the collision is instantaneous; the run stops at the end of the track or the edge of the table.

## Rocket

![A rocket in empty space throwing out its gas, with mass, acceleration and speed over time](rocket/preview.png)

A rocket: it throws out mass and gets faster and faster. Set the start mass, the share of fuel, the exhaust speed and the burn time. Two modes:

- **In empty space** (the start view): the rocket from the side, the gas it throws out as dots leaving the nozzle at the speed u, the stars drifting by with its speed. The thrust on the rocket and the equal push on the gas backwards are drawn with their values, the acceleration a = F/m(t) as a growing arrow. Below: the mass dropping at a constant rate, the acceleration growing, and the speed against the straight line F t/m₀ it would follow if the mass stayed the same.
- **Launch from Earth**: straight up, with gravity weakening with height and, if switched on, air that thins out with height. The picture follows the rocket with a height scale that grows with it, so the start on the pad is as visible as the climb to hundreds of kilometres. Thrust, weight and air drag are drawn on the rocket; the diagrams show these forces, the acceleration and the speed during the burn.

The playback speed stays the same during a run (real time, 5×, 20×, 100×). The numbers: speed at burnout, the ideal Δv = u ln(m₀/m₁), thrust and mass flow, mass and acceleration at the start and at burnout; in space also the speed with a constant mass and the distance at burnout; from Earth the speed lost to gravity and to the air, lift-off (a rocket whose thrust is smaller than its weight waits on the pad until enough fuel has burnt, or never lifts off), the largest air drag and its height, the height at burnout and the highest point (or that it escapes).

### How it works

Constant mass flow μ and exhaust speed u, thrust F = μu. In space the exact formulas v = u ln(m₀/m(t)) and the distance are used. From Earth, m dv/dt = F − m g(h) − D with g(h) = g₀R²/(R + h)² and D = ½ρ₀e^(−h/8.5 km) c_w A v² (c_w = 0.5, A = 0.2 m² · (m₀/1 t)^(2/3)) is integrated with Runge–Kutta, 0.01 s steps while burning, together with the two losses ∫g dt and ∫D/m dt; the highest point is found by interpolating within the last step.

### Does it give the right numbers?

For 1 t, 80 % fuel, 2500 m/s, 60 s:

- In space, 200 000 small gas packets thrown out one by one, each time keeping the total momentum: 4023.6148 m/s, against u ln(m₀/m₁) = 4023.5948 m/s (the difference shrinks with smaller packets)
- The integrator of the launch with constant g and no air: burnout speed 3434.994781 m/s (u ln(m₀/m₁) − g t_b), height at burnout 71988.0783 m (exact formula)
- Gravity weakening with height, no air: highest point 753.650844 km, the same as from energy conservation after burnout
- With air: burnout speed 2861.793110 m/s = u ln(m₀/m₁) − ∫g dt − ∫D/m dt; highest point 508.811234 km, unchanged with half the step

### Limitations

Straight up, a single stage, no extra thrust from the pressure of the exhaust, a simple exponential atmosphere; the run ends at the highest point.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
