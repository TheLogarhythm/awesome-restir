# Weighted reservoir sampling

[Math guide](README.md) · [Previous: RIS](ris.md) · [DI guide](../notes/restir-di.md)

A GPU thread sees candidates one at a time. How can it choose a winner in proportion to weight before it knows the final sum?

## One slot

For a fixed stream of finite, nonnegative weights, keep the running sum $S$, the number of candidates $M$ and one selected sample $Y$. Start at zero with an empty slot. Each call to `uniform()` draws independently in $[0,1)$.

```text
for each (x, w) in the stream:
    M = M + 1
    S = S + w
    if w > 0 and uniform() * S < w:
        Y = x
```

A zero weight still counts as a draw in this RIS example. It cannot replace the current sample. If the stream ends with $S=0$, there is no selected sample and no division to perform.

## Why order does not matter

Suppose an earlier item of weight $w_i$ occupied the slot with probability $w_i/S$ when $S>0$. On arrival of weight $w$, that item survives with probability $S/(S+w)$. Its new probability is

$$
\frac{w_i}{S}\frac{S}{S+w}=\frac{w_i}{S+w}.
$$

The arriving item takes the slot with probability $w/(S+w)$. The first positive weight always wins its update, which starts the induction. This proves the final distribution for any order of the same stream. A particular run can still change when you reverse the stream.

## Trace a replacement

With weights 2, 1 and 3, the second candidate enters with probability $1/3$ and survives with probability $1/2$. It finishes with probability $1/6$. Put it last and it wins immediately with probability $1/6$.

The [RIS estimator](ris.md) now needs $S$, $M$ and the winning target score to compute $W$. The last replacement probability alone cannot tell you how bright to shade the pixel.

**Check.** What happens to the winner and to $M$ if you append a zero-weight candidate? Would you count a draw that you skipped entirely?

[Wyman, Ray Tracing Gems II, chapter 22](https://link.springer.com/chapter/10.1007/978-1-4842-7185-8_22) · [DI, Algorithms 2–3](https://research.nvidia.com/sites/default/files/pubs/2020-07_Spatiotemporal-reservoir-resampling/ReSTIR.pdf) · [Next: Combining reservoirs](reservoir-combination.md)
