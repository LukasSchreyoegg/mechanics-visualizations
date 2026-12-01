# Analytical mechanics

Part of [Mechanics visualizations](../README.md) · Lukas Schreyögg · Physics B.Sc., TU Munich

Lagrange and Hamilton: the principle of least action, the bead on a rotating hoop and motion in phase space. From Theoretical Physics 1 at TU Munich.

**Open it:** https://lukasschreyoegg.github.io/mechanics-visualizations/analytical-mechanics/

## Least action

![Which path does nature choose between two moments?](least-action/preview.png)

**Which path does nature choose between two moments?** Drag the dots to bend the trial path q(t); the true motion is the one path whose action S = ∫(T − V) dt does not change when you bend it a little.

The model, its limits and a check of the numerics against an exact result are under *How it works* and *Check* on the page.

## Bead on a rotating hoop

![Why does a bead on a spinning hoop climb up the side?](bead-on-hoop/preview.png)

**Why does a bead on a spinning hoop climb up the side?** Drag the bead along the hoop and set the spin rate Ω; above Ω_c = √(g/R) the bottom is no longer stable and the bead settles where cos θ₀ = g/(RΩ²).

The model, its limits and a check of the numerics against an exact result are under *How it works* and *Check* on the page.

## Phase space

![Why does a cloud of states keep its area in phase space?](phase-space/preview.png)

**Why does a cloud of states keep its area in phase space?** Click the phase portrait to launch a trajectory and drag the grey cloud of start states; without damping its area stays exactly the same (Liouville), with damping it shrinks as e^(−γt).

The model, its limits and a check of the numerics against an exact result are under *How it works* and *Check* on the page.

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.
