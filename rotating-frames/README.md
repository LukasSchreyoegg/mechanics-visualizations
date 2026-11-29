# Rotating frames

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Motion seen from a frame that turns: circular motion, the turntable, the centrifugal and the Coriolis force, and the Foucault pendulum.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/rotating-frames/

## Circular motion

![A ball thrown across a turntable, seen from outside and from the turntable](circular-motion/preview.png)

Seen from a turning frame. Two pictures of the same motion, in two setups. A ball on a string: Left, seen from outside: the ball runs on a circle because the string pulls it towards the centre with F = mv²/r. Right, seen from the hand that turns with the string, drawn so that the string always points straight ahead (up): the ball stands still, and the pull of the string is balanced by the centrifugal force; the crosses are fixed marks in the room and turn backwards. Cut the string at any moment: from outside the ball flies straight on along the tangent, from the turning hand it drifts outward on a curve, pushed by the centrifugal and the Coriolis force. Speed, length of the string (also by dragging the ball) and mass are free; the arrows for velocity, forces (with their values) and acceleration can be switched on and off. The numbers: ω, period, turns per minute, v²/r, the pull of the string, the angular momentum, and after the cut the time and distance from the hand. A ball thrown across a turntable: someone on the rim aims at the centre; seen from the room the ball flies straight but carries the speed of the rim and misses, seen from the turntable (thrower always at the bottom, throwing upwards) it curves away. Turns per minute, throw speed and direction are free; the numbers give the speed of the rim, the speed seen from the room, how close it comes to the centre, the time on the turntable and the Coriolis force.

### How it works

The right picture is the left one rotated back by ωt; velocities in the turning frame are v′ = v − ω × r, the forces drawn there are the centrifugal force mω²r′ and the Coriolis force −2mω × v′. The hand keeps turning at the same ω after the cut. After a cut everything runs at ¼ speed at most, so that the curve can be followed.

### Does it give the right numbers?

At 3 m/s, 1.2 m, 200 g:

- After the cut, the equation of motion of the turning frame, m a′ = mω²r′ − 2mω × v′ (Runge–Kutta, 0.1 ms steps), against the straight flight seen from outside rotated back by ωt: difference 1 · 10⁻¹⁴ m after 1 s
- The string as a very stiff spring that alone moves the ball: average pull over one turn 1.499953 N (m v²/r = 1.499953 N)
- Angular momentum 1 s after the cut, from the turning-frame solution transformed back: 0.720000000 kg m²/s (m r v)

### Limitations

Top view in a horizontal plane without gravity; massless string; the hand turns at a constant rate.

## Foucault pendulum

![The floor under a Foucault pendulum with the turning swing plane](foucault/preview.png)

How fast does the swing plane of a Foucault pendulum turn? Pick a place (Paris, Munich, North Pole, equator), drag the pendulum on the globe or set the latitude, the length and the amplitude. The big picture is the floor under the pendulum from above with a compass fixed to the floor, the track of the bob and the plane it was released in. The clock can run in real time, a minute per second or an hour per second; the Earth can turn 500 times faster to show the curved swings; the clock then shows Earth time, 500 times the swinging time, because the plane has turned as far as on the real Earth after that time. The numbers: the turning rate Ω sin φ, the time for a full turn 23.93 h/|sin φ|, the period of one swing, swings per hour, the sideways shift per swing, and the angle turned so far from the simulation against Ω sin φ · t.

### How it works

The small-swing equations in the frame of the floor with the vertical part of the Coriolis force, ẍ = −ω₀²x + 2Ω sin φ ẏ, ÿ = −ω₀²y − 2Ω sin φ ẋ, integrated with Runge–Kutta at 1/200 of a period. The direction of the swing plane is read off the last swing as the main axis of the track.

### Does it give the right numbers?

- Paris, 67 m, after 1 h: plane turned 11.3004° in the simulation, Ω sin φ · (t − T/2) = 11.2999° (the direction belongs to the middle of the last swing)
- North Pole, 20 m, after 3 h: 45.1021°, Ω (t − T/2) = 45.1045°
- Energy over those 3 h: change 3 · 10⁻⁶ (the Coriolis force does no work; the rest is the numerical drift)

### Limitations

Small swings, no damping, the centrifugal part of the Earth's rotation included in g.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
