# Light transport · How do we find a useful path?

[Directions](README.md) · [Sources](../resources/papers.md#light-transport) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021)

A pool of sunlight flickers under a glass of water. Nearby pixels could share the paths that form this caustic, but a reservoir cannot select a path that nobody found. First decide whether the hard part is finding a path, moving it or evaluating it.

## The light is hard to find

Start with the [GI wall example](../notes/restir-gi.md). Replace the diffuse wall with glass. A slight change to the incident direction can now send a ray far from the light.

- [ReSTIR bidirectional path tracing (BDPT)](https://thelogarhythm.github.io/restir-lab/#paper=bdpt2025) constructs paths from both camera and light. Follow which sampling technique produced a path and how the bidirectional shift treats it. Extra light tracing can cost more than it saves in a diffuse scene.
- [Partitioned specular manifold sampling](https://thelogarhythm.github.io/restir-lab/#paper=psms2025) tackles chains of specular interactions. Separate the work of solving for a valid chain from the work of resampling those solutions.
- [ReSTIR path guiding (PG)](https://thelogarhythm.github.io/restir-lab/#paper=pg2025) learns which directions to try from accepted paths. Look at how the [guiding distribution](https://research.nvidia.com/labs/rtr/publication/zeng2025restirpg/) affects the next set of candidates. What keeps an unexplored direction reachable?

Two further leads are [light subpath reservoirs](https://thelogarhythm.github.io/restir-lab/#paper=light_subpath2023) and [ReSTIR final gathering (FG)](https://thelogarhythm.github.io/restir-lab/#paper=fg2024). Their Explorer entries rely on abstracts. For a concrete photon-gathering example, [Guided FG+](https://thelogarhythm.github.io/restir-lab/#paper=guided_fg2026) uses histograms to aim more emitted photons at useful regions. Check how its gathering radius affects bias.

## Where should the sample live?

A secondary bounce may be far from the screen pixel that discovered it. [World-Space ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=world_space2021) looks up neighbors in a spatial hash. [Dynamic diffuse global illumination (DDGI) resampling](https://thelogarhythm.github.io/restir-lab/#paper=ddgi_resampling2022) combines screen-space resampling with a probe-based lighting cache. When a wall leaks light, check what the cache already contained before blaming the merge.

## Light travels through a medium

[Volumetric ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=volume2021) must handle free-flight distances and transmittance. Compare the cheap score used during selection with the expensive final evaluation. The [Utah comparisons](https://graphics.cs.utah.edu/research/projects/volumetric-restir/) let you inspect equal-time results.

[Ghost ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=ghost2026) is a poster extended abstract about reconnection in null-scattering space. [ReSTIR subsurface scattering (SSS)](https://thelogarhythm.github.io/restir-lab/#paper=sss2024) instead models light entering and leaving a translucent surface at different points. Its surface scattering model does not simulate every interior bounce.

**Reading check.** If a fresh path almost never finds the caustic, which methods change how candidates are generated? If good candidates are common but reconnection breaks them, revisit [the PT shifts](../notes/restir-pt.md).
