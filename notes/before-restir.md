# Before reading ReSTIR papers

[Home](../README.md) · [Next: Resampling and reservoirs](foundations.md) · [DI in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020)

Imagine a room lit by one small ceiling panel. A ray sent in a random direction from the floor rarely hits it. Most estimates come back dark. The occasional hit has to carry a lot of energy. That is one reason a low-sample render looks noisy.

## What does a pixel estimate?

At a surface, outgoing radiance includes emitted light and reflected incoming light. Each incoming direction contributes according to the incident radiance, the material's bidirectional scattering distribution function (BSDF) and a cosine factor. The [light transport equation in PBRT](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/The_Light_Transport_Equation) explains the terms. [Kajiya's paper](https://dl.acm.org/doi/10.1145/15886.15902) gives the original formulation.

[Monte Carlo integration](https://pbr-book.org/4ed/Monte_Carlo_Integration) estimates that integral by averaging random contributions. If a renderer draws a direction more often, each such draw must carry proportionally less weight. For continuous samples, the probability density function (PDF) tells you how to make that correction.

## How do we find the panel?

- **Sample the BSDF.** Follow a direction favored by the floor material. This is useful for a polished floor whose reflection is concentrated in a narrow lobe. [Importance sampling](https://youtu.be/C3p2wI4RAi8) explains why.
- **Sample the light.** Pick a point on the panel and test whether the floor can see it. Path tracers call this [next-event estimation](https://youtu.be/FU1dbi827LY). On a matte floor it often helps more than waiting for a random bounce to hit the light.
- **Combine both.** [Multiple importance sampling](https://youtu.be/2S6imDIiFTM) (MIS) weights these estimates to avoid counting the same lighting twice. Convert densities to a common measure before comparing them. [Continuous MIS](https://youtu.be/dxFSwplfdpk) is an optional extension.

Now replace the panel with thousands of small lamps. Even a direct light sampler has a choice to make. Which lamp deserves a shadow ray?

## What can we reuse next frame?

A renderer can use motion vectors to find where today's surface point appeared in the previous frame. This lookup is **temporal reprojection**. Comparing depths and normals helps decide whether to trust the result. If a door opens and exposes a wall, that wall may have no valid history at all.

[Temporal AA and the Quest for the Holy Trail](https://www.elopezr.com/temporal-aa-and-the-quest-for-the-holy-trail/) and this [TAA video](https://youtu.be/WG8w9Yg5B3g) illustrate the failure modes. In ReSTIR DI, the history offers a light sample to try again. The renderer still has to decide how much that light contributes now.

## Where to start

- For a visual introduction, watch [how ray tracing works](https://youtu.be/gsZiJeaMO48).
- To trace your first paths, try [Ray Tracing in One Weekend](https://raytracing.github.io/) or [Scratchapixel's path tracing example](https://www.scratchapixel.com/lessons/3d-basic-rendering/global-illumination-path-tracing/global-illumination-path-tracing-practical-implementation.html).
- For the math, compare [Scratchapixel's integration example](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/monte-carlo-methods-in-practice/monte-carlo-integration.html) with [PBRT](https://pbr-book.org/).

**Check your intuition.** Suppose the lamp moved but the floor stayed still. What can reprojection recover? Which lighting calculation must you revisit? Keep that distinction in mind when you [build a reservoir](foundations.md).
