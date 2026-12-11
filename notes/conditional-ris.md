# Conditional RIS · Reusing path suffixes

Kettunen et al., SIGGRAPH Asia 2023 · [Paper](https://research.nvidia.com/labs/rtr/publication/kettunen2023conditional/) · [PDF](https://research.nvidia.com/labs/rtr/publication/kettunen2023conditional/kettunen2023conditional.pdf) · [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=conditional2023) · [Prototype](https://github.com/NVlabs/conditional-restir-prototype) · [Home](../README.md)

Imagine two camera paths that reach nearby points on a wall. One finds a continuation through a narrow doorway to a bright room. The other may be able to use that continuation. In Figure 2, the camera-side segment up to the split is the **prefix**. The continuation toward a light is the **suffix**. The prototype delays reuse until at least the second surface hit. Compare that split with the path shift in [ReSTIR PT](restir-pt.md).

## Follow one suffix through Algorithm 1

1. **Choose a supporting prefix (lines 2–5).** Trace a short camera subpath and use GRIS to choose between it and a shifted prefix from the previous frame. The chosen prefix determines the domain in which this pixel samples its suffix.
2. **Update the suffix (lines 6–9).** Trace a new suffix. Use conditional RIS to resample between it and a shifted historical suffix, then reuse spatial neighbors' suffixes. A borrowed suffix leaves its donor prefix behind in the assembled path. The algorithm still needs the donor prefix to compute the shift and multiple importance sampling (MIS) weights, so the reservoir stores both parts.
3. **Gather for the receiver (lines 10–16).** Trace fresh integration prefixes and look for supporting prefixes with nearby endpoints. Shift the borrowed suffixes to continue from each integration prefix. Combine their contributions using MIS, then average across prefixes. A canonical suffix traced from the receiver covers continuations the borrowed suffixes can miss. In §7 the renderer includes the canonical proposal in the MIS weights for **all** $N$ integration prefixes. Russian roulette saves work by tracing its actual contribution for just one of them, scaled by $N$ before averaging.

## Why keep the discarded prefix?

The doorway is easy to find from some wall points and invisible from others. How the donor reached the wall affects which continuations it could have sampled. To estimate the suffix integral, hold the relevant prefixes fixed and use a conditional [unbiased contribution weight](gris.md) (UCW).

Theorem 4.1 gives a sufficient rule for multiplying weights. Once the integration prefix is fixed, its weight must be independent of the pair consisting of the suffix and its conditional weight. Neighboring suffixes can still share history. In §6.3, look for the Jacobian that converts the suffix weight to the receiving domain. Equation 22 uses the resulting joint weight to estimate the full path integral.

## Read the cost in the figures

Figure 1 shows less spatial and temporal blotching on Tower Bridge. Figure 6 shows how that can help denoising even when the raw image has more error at similar render time. The prototype pays for extra prefix rays and larger reservoirs. Delaying reuse reduces correlation, and the final gather uses more prefix samples to reduce the resulting variance.

**Check your understanding.** Suppose every borrowed suffix misses an opening visible from the receiver. Which candidate can sample through it? If a borrowed suffix does pass through, what donor information is still needed to weight that candidate, and whose prefix supplies throughput to the shaded path?

[Continue to reuse quality](../directions/reuse-quality.md) · [Browse research directions](../directions/README.md)
