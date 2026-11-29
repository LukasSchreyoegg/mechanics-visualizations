# Orbits

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Motion under a force that falls off as 1/r²: orbits around the Sun or the Earth, and particles flying past a nucleus or the Sun, compared with a billiard ball bouncing off another.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/orbits/

## Kepler orbits

![An elliptic orbit around the Sun with equal-area slices](kepler/preview.png)

Which path does a body take around the Sun or the Earth? I wanted to see how the orbit follows from nothing but where the body is and how fast it moves. You drag the body and the tip of its velocity arrow (or use the sliders for distance, speed and direction), and the orbit appears at once: circle, ellipse or hyperbola, with the closest and the farthest point, the empty second focus and, as shaded slices, the areas swept in equal times. The presets are real orbits: the Earth, Mars, Halley's comet, the ISS, a geostationary satellite, a transfer orbit, an orbit that hits the Earth and one that escapes. The numbers: eccentricity, semi-major axis, period, T²/a³, distance and speed at the closest and farthest point, energy and angular momentum per kilogram, circular and escape speed at the start. The effective potential can be switched on.

### How it works

From position and velocity the page computes the energy per kilogram ε = v²/2 − GM/r, the angular momentum h = |r × v| and the eccentricity vector, which give the conic r(ν) = p/(1 + e cos ν) with p = h²/GM. Where the body is at time t follows from Kepler's equation M = E − e sin E (for a hyperbola M = e sinh F − F), solved with Newton's method. One orbit is played in about 8 s.

### Does it give the right numbers?

The equation of motion r̈ = −GM r/r³ is also integrated with Runge–Kutta, starting at 1 AU with 35 km/s, 20° outwards:

- Period from the simulation 749.748938 days, from Kepler's third law 749.748938 days
- Area swept in the first quarter period 1.780196986 AU², πab/4 = 1.780196996 AU²
- Distance after 0.37 T: 2.379983899 AU from the simulation and from Kepler's equation
- A hyperbola (50 km/s): x coordinate after 200 days 2.231941199 AU from both

### Limitations

The central body does not move (the orbiting body is much lighter), no other planets, Newtonian gravity.

## Scattering

![A beam of α particles deflected by a gold nucleus, with the Rutherford distribution](scattering/preview.png)

How far is a particle deflected? A parallel beam comes in from the left. Three cases: α particles on a gold, silver or aluminium nucleus (the force pushes), comets past the Sun (it pulls) and a billiard ball hitting another one (a hard sphere: no force until they touch). You drag the highlighted particle up or down to change its impact parameter b and set the energy with a slider (for the billiard ball, the contact distance R). The page marks b, the closest distance and the deflection angle; behind the target the beam leaves a shadow. On the right, the particles of an even beam are counted per solid angle and compared with the formula. The numbers: deflection, closest distance, head-on distance d, the impact parameter for 90°, the cross section dσ/dΩ and the cross section for scattering beyond 90°, and whether the α particle touches the nucleus.

### How it works

For a 1/r² force, tan(θ/2) = d/(2b), with d = kq₁q₂/E for charges and 2GM/v∞² for gravity, and dσ/dΩ = (d/4)²/sin⁴(θ/2). The paths are integrated with Runge–Kutta in units of d. The billiard ball bounces like light off a mirror: θ = 2 arccos(b/R), so dσ/dΩ = R²/4 is the same in every direction and the total cross section is πR².

### Does it give the right numbers?

- Deflection for b = 0.7 d, integrated from a million d away and back: 71.075383°, the formula gives 71.075356° (the small difference comes from starting at a finite distance)
- Closest distance on the same path 1.360232 d, formula 1.360233 d
- Share of an even beam (disc of radius 3 d) scattered into 80°–100°: counted 0.019895, Rutherford's formula integrated over that ring 0.019894
- Billiard ball: share of an even beam (disc of radius 3 R) bounced into 80°–100°: counted 0.019295, R²/4 · ΔΩ/(π b_max²) = 0.019294

### Limitations

The target does not recoil; only the 1/r² force or the hard contact. When the α particle touches the nucleus the strong force takes over and the page only says so.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
