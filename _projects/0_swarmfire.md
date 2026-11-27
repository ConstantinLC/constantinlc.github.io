---
layout: page
title: swarmfire
description: A differentiable, GPU-batched wildfire environment for learning optimal water-dropping strategies of firefighting aircraft.
img: assets/img/projects/swarmfire.gif
importance: 1
category: work
github: https://github.com/ConstantinLC/swarmfire
related_publications: false
---

**Code:** [github.com/ConstantinLC/swarmfire](https://github.com/ConstantinLC/swarmfire)

swarmfire is a differentiable, GPU-batched wildfire propagation model with suppressant dynamics, together with a platform abstraction for delivering that suppressant under realistic operational constraints. It is a foundation for developing optimal, automatic drone-based wildfire response, with the goal of eventually being operational on real events.

The current dynamics use a simple Rothermel-shaped rate-of-spread model with moisture-based suppression. The plan is to make the simulation progressively more realistic while learning aircraft strategies on top of it.

<div class="row mt-3">
  <div class="col-sm">
    <img src="{{ '/assets/img/projects/swarmfire.gif' | relative_url }}" class="img-fluid rounded z-depth-1" alt="The same fire under free burn, helicopter and drone swarm suppression" loading="lazy">
  </div>
</div>
<div class="caption">
  The same fire under three regimes (free burn, helicopter, drone swarm), sharing one ignition and one clock: grass, wind (5, 2) m/s, 192 × 192 cells at 30 m, 2.8 hours. The fleet is grounded for the first ten minutes. The white cross is the vehicle.
</div>

## Design choices

- **Continuous fire state.** Every gate in the physics is smooth, so gradients survive hundreds of fire steps. The burned area can be backpropagated directly into the network that chose where to drop water, a much stronger signal than a scalar reward.
- **Suppression through fuel moisture.** Water raises a cell's moisture; past the fuel's moisture of extinction, the fuel stops carrying fire. Water works hard but evaporates in minutes; retardant is weaker but persists for hours, which is why one is dropped *on* the front and the other *ahead* of it.
- **Fully batched.** No Python loop over environments: the whole propagation step is a 3×3 stencil plus elementwise algebra on `[B, H, W]` tensors.

## Platforms

All platforms reduce to the same primitive, adding a mass field to the water or retardant layer. They differ in footprint, capacity, reload time and speed. Footprints have soft edges, so they are differentiable with respect to drop position and heading.

| | capacity | footprint | reload | agent |
|---|---|---|---|---|
| tanker | 12,000 L | 300 × 30 m line | 30 min | retardant |
| helicopter | 3,000 L | 25 m disc | 10 min | water |
| drone swarm | 32 × 20 L | 6 m discs | 2 min | water |

## Next steps

Implement the full Rothermel rate-of-spread model and validate it against [pyretechnics](https://pyregence.github.io/pyretechnics/), load real fuel, canopy and elevation rasters from LANDFIRE, calibrate the suppression constants against drop-test data, and train an amortised policy that generalises across fires.
