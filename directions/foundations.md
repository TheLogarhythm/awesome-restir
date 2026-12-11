# Foundations · When is reuse valid?

[Directions](README.md) · [Sources](../resources/papers.md#foundations) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020)

A reference render gives a pixel 4 units of light. With reuse switched on, its average over many independent runs is closer to 3. Where would you look first?

## Follow the quantity that changed

| Question | Read | What to check |
| --- | --- | --- |
| Did we account for the random choice of winner? | [RIS](https://thelogarhythm.github.io/restir-lab/#paper=ris2005) | Reconstruct the [two-lamp estimate](../math/ris.md). The probability of selecting candidate $i$ is $w_i/S$. Apply the contribution weight $S/(M\hat p(Y))$ when shading the winner. |
| Could every contributing light survive? | [ReSTIR DI](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) | In [the railing example](../notes/restir-di.md), a lamp can be invisible to the donor and visible to the receiver. Review which donors belong in the normalization. |
| Does the new connection cover the same solid angle? | [ReSTIR GI](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) | Compare Figures 6 and 7 with the [wall calculation](../math/jacobians.md). Measure conversion and directional reflectance are separate issues. |
| Can we trust a sample whose density is unknown? | [GRIS](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) | In [Equation 8](../notes/gris.md), test the sample together with its contribution weight. Check the support of the source before using the identity. |
| Which previous choices affected the reused part? | [Conditional RIS](https://thelogarhythm.github.io/restir-lab/#paper=conditional2023) | Trace the [doorway example](../notes/conditional-ris.md). A path prefix that drops out of the final geometry can still affect a suffix's distribution. |

## Run a thought experiment

Let the neighbor supply only lamp B. A local sampler can still draw A and B. On B, both sources can share the work. On A, the local sampler must carry the whole contribution. Giving both sources half the responsibility everywhere would lose half of A's contribution. The [partial-domain example](../math/shift-mappings.md) gives the continuous version.

Now suppose the average is correct but the same noisy patch survives many frames. Read [correlation and convergence](../math/correlation-and-convergence.md) and continue to [reuse quality](reuse-quality.md).

For an engineering perspective, [Production ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=production2021) rearranges how candidates are prepared and when visibility is evaluated. Ask which changes save memory traffic and which alter the estimate.
