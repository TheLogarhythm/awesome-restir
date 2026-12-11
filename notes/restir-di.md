# ReSTIR DI · Direct illumination

Bitterli et al., SIGGRAPH 2020 · [Paper](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) · [PDF](https://research.nvidia.com/sites/default/files/pubs/2020-07_Spatiotemporal-reservoir-resampling/ReSTIR.pdf) · [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) · [Home](../README.md)

A lamp behind a railing lights one patch of road and leaves the next in shadow. Both pixels might find the same lamp useful enough to test. They can disagree completely about its final contribution.

Before reading, review [light sampling](before-restir.md) and [weighted reservoirs](foundations.md). The [SIGGRAPH 2023 course](https://intro-to-restir.cwyman.org/) and its [ACM presentation](https://dl.acm.org/doi/10.1145/3587423.3595511) give a visual introduction.

## Follow one pixel through Figure 3

Open **View ReSTIR DI pipeline** in [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020). At each pass, ask where the candidate came from and which pixel scores it.

1. **Generate candidates.** Pick lights and points on them. Record the probability of each choice. For an area light, the light-selection probability and the conditional point density both matter.
2. **Resample locally.** Give each candidate a nonnegative target score $\hat p$ at the current surface. A common score uses the luminance of an estimate of unoccluded direct lighting. For candidates from one proposal $p$, the selection weight is $\hat p/p$. The reservoir keeps one light sample, the weight sum and the candidate count.
3. **Check the local winner.** In Algorithm 5, the renderer tests visibility before reuse. If the lamp is blocked, it sets the reservoir's contribution weight to zero. That choice matters at the edge of the railing.
4. **Try history.** Reproject the current surface into the previous frame. If the history is compatible, evaluate its selected sample at the current surface. A camera pan can reveal new pavement with no usable history.
5. **Try neighbors.** A nearby reservoir represents a set of candidates. In Algorithm 4, its [merge weight](../math/reservoir-combination.md) is the receiver's target score times the source's contribution weight $W$ and candidate count $M$. Similar normals and depths do not guarantee similar lighting.
6. **Shade.** Evaluate the selected light's contribution at the receiver and apply the final contribution weight. The shadow test can turn an otherwise promising sample into a zero contribution.

## Why a shadow edge is difficult

Go back to the railing. If the neighbor saw the lamp and the current pixel cannot, borrowing the neighbor's visibility can leak light. Tracing a new shadow ray fixes that particular visibility decision. It cannot recover a candidate that never had a chance to survive selection at the source.

Read §4 with those two cases in mind. The paper describes both biased and unbiased estimators. Look for which source pixels could have produced a surviving sample and how that affects normalization. Counting every neighbor the same way can lose energy. The more careful correction can require extra visibility tests.

## What to look for in motion

- **Ghosting after a camera move.** Did reprojection land on a different surface?
- **Lag under a moving light.** How strongly does old history influence new candidates?
- **Noise shared across a patch.** How many pixels inherited the same winner?

These are diagnostic questions. A still image alone rarely identifies the cause.

## Read the implementation

Compare the [paper video](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/sig20_ReSTIR_goodQuality.mp4) and [supplement](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/sig20_ReSTIR_supplementary.zip) with [RTXDI](https://developer.nvidia.com/rtxdi). In the [SDK samples](https://github.com/NVIDIA-RTX/RTXDI), start with `MinimalSample` and locate the step where a stored light is evaluated for a new receiver. Compare `FullSample` or [Falcor-ReSTIR](https://github.com/karel-tomanec/Falcor-ReSTIR) once you can trace that step.

**Check your understanding.** Could the same lamp be chosen at both pixels and produce different radiance? Which stored value tells you how many candidates were considered? Why does that count tell you little about how many independent samples remain?

[Next: ReSTIR GI](restir-gi.md) · [Compare DI, GI and PT](../comparisons/di-vs-gi-vs-pt.md)
