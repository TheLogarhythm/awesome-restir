# ReSTIR GI · Reusing indirect light

Ouyang et al., HPG 2021 · [Paper](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing) · [PDF](https://d1qx31qr3h6wln.cloudfront.net/publications/ReSTIR%20GI.pdf) · [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) · [Home](../README.md)

Sunlight hits a wall and bounces onto the floor. Two nearby floor pixels can see the same bright patch of wall. If one pixel has already traced a path from that patch toward the sun, how much of its work can the other pixel use?

## From a lamp to a wall

In [ReSTIR DI](restir-di.md), we can take a point on a lamp and test it from another pixel. Here the wall itself reflects light. We need an estimate of how much radiance leaves it toward the floor.

Call the first floor point **A**, its neighbor **B** and the sampled wall point **C**. The source ray goes from A to C. Reuse connects B to C. The segment changes direction, length and possibly visibility, even though C stays fixed.

## Follow the buffers

Open **View ReSTIR GI pipeline** in [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) beside Figures 4 and 10 of the paper.

| Pass | What to trace in the paper |
| --- | --- |
| Initial sampling, Algorithm 2 | Trace a direction from A. Record C, its normal and an estimate of outgoing radiance. Tracing farther from C can include more bounces. |
| Temporal resampling, Algorithm 3 | Combine a fresh sample with compatible history. Follow the temporal reservoir into the next frame. |
| Spatial resampling, Algorithm 4 | At B, try samples from nearby temporal reservoirs. Test the new connection, account for its change of measure and normalize the winner. |
| Shading | Use the spatial result to estimate indirect light at B. The floor's material and the new incident direction matter here. |

The sample record in Figure 3 keeps both endpoints, their normals and the radiance estimate. It also records random numbers for replay. The reservoir in Algorithm 1 adds a running weight sum, count and contribution weight to its selected sample.

Figure 10 includes a low-sample exception. The implementation can also draw from neighbors' spatial reservoirs. Repeated sharing can spread a good sample faster, at the cost of accumulating bias.

## Two ways reconnection can go wrong

**A change of measure.** A patch of wall subtends a larger solid angle as you approach it head-on. The same patch therefore occupies different fractions of the two pixels' directional sampling domains. The [Jacobian in Equation 11](../math/jacobians.md) measures how solid angle changes. Divide the donor's directional density by the absolute Jacobian determinant to express it at the receiver. Figure 7 shows the bright band near the wall when the correction is missing.

**A change of radiance.** The basic method uses the radiance estimated toward A when shading B. That approximation fits a diffuse wall. A polished wall might reflect the sun toward A and show a dark ceiling to B. The diffuse assumption concerns C. The visible floor at A or B can still be glossy.

**Try the diagram.** Move B behind a chair that blocks C. Which test fails? Now remove the chair and polish the wall. The connection passes, yet its radiance can be wrong. A visibility ray can answer only the first question.

[Next: GRIS](gris.md) · [Compare DI, GI and PT](../comparisons/di-vs-gi-vs-pt.md)
