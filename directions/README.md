# Research directions

[Home](../README.md) · [Paper index](../resources/papers.md) · [Explorer](https://thelogarhythm.github.io/restir-lab/)

If you have a particular image in mind, start with what goes wrong. Several papers can address the same symptom at different steps in the renderer.

| What you see | What to investigate | Reading route |
| --- | --- | --- |
| Reuse changes the mean brightness of a static scene | Coverage, weights and visibility | [Foundations](foundations.md) |
| A patch of pixels shares the same noise | Neighbor selection, weighting and sample diversity | [Reuse quality](reuse-quality.md) |
| History breaks on fine wires or newly visible surfaces | Camera samples, reprojection and stored layers | [Cameras and motion](cameras-and-motion.md) |
| A caustic rarely appears in the initial candidates | How paths are discovered and connected | [Light transport](light-transport.md) |
| Colors look right but the quantity you need is a derivative or arrival time | What the estimator integrates | [Estimator extensions](estimator-extensions.md) |
| A paper result and a demo look different | Sampling settings, implementation choices and comparison budgets | [Learning and implementation](learning-and-implementation.md) |

## Follow an idea across papers

Start at [Area ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=area2024). In **Method lineage**, follow the edge to [Reservoir Splatting](https://thelogarhythm.github.io/restir-lab/#paper=splatting2025). Open the connection to see which part of the earlier method the authors use. Now look at the two branches for [occluded layers](https://thelogarhythm.github.io/restir-lab/#paper=multilayer2026) and [changing geometry](https://thelogarhythm.github.io/restir-lab/#paper=lod2026). Both move history forward, but they lose track of a surface for different reasons.

The routes here are reading suggestions. The Explorer records [evidence for individual relationships](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/literature/restir-map/relations.json). A missing arrow can also mean a relationship has yet to be checked. For publication details and links to primary sources, use the [index](../resources/papers.md).
