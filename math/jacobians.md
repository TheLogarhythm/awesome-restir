# Jacobians

[Math guide](README.md) · [Previous: Shift mappings](shift-mappings.md)

For a smooth shift $y=T(x)$ from donor to receiver, $J$ measures the local change in volume for the measures used by the two densities. For ordinary Euclidean volume, $J(x)=\lvert\det DT(x)\rvert$. For directional densities we must compare solid angles. Assume the shift is bijective on its valid domain and has a nonsingular derivative there. A small donor region of measure $dx$ maps to a region of measure $dy=J(x)\ dx$. Probability mass stays the same, so

$$
p_{\mathrm{new}}(T(x))J(x)\ dx=p_{\mathrm{old}}(x)\ dx,
\qquad
p_{\mathrm{new}}(T(x))=\frac{p_{\mathrm{old}}(x)}{J(x)}.
$$

On the image of the shift, this density integrates to the probability that the shift succeeds. If some draws fail, the integral can be less than one. We keep those failures as zero contributions without renormalizing the successful draws.

Let $Y=T(X)$ on success. If $W_{\mathrm{old}}$ is an [unbiased contribution weight](unbiased-contribution-weights.md), set $W_{\mathrm{new}}=W_{\mathrm{old}}J(X)$ on valid draws and count failed shifts as zero. Apply the weight identity on the donor side to $g(T(x))J(x)$ over the valid part $D$ of the donor support, then change variables.

$$
\mathbb E[g(Y)W_{\mathrm{new}}]
=\int_D g(T(x))J(x)\ dx
=\int_{T(D)} g(y)\ dy.
$$

See [Lin et al., §4.3, Equations 13–16](https://graphics.cs.utah.edu/research/projects/gris/sig22_GRIS.pdf#page=6).

## Solid angle at the wall

In the [ReSTIR GI wall scene](../notes/restir-gi.md), a small wall patch $dA$ at C projects to $d\omega_P=\lvert\cos\theta_P\rvert\ dA/r_P^2$ at floor point $P$. Here $r_P$ is the distance from C to $P$ and $\theta_P$ is the angle between the wall normal and the direction from C to $P$. On a visible, non-grazing patch the area cancels, giving

$$
J_{A\to B}=\frac{d\omega_B}{d\omega_A}
=\frac{\lvert\cos\theta_B\rvert/r_B^2}{\lvert\cos\theta_A\rvert/r_A^2}.
$$

Place C at $(0,0,1)$ on the wall $x=0$, with A at $(2,\sqrt{3},0)$ and B at $(1,0,0)$ on the floor. Both wall cosines are $1/\sqrt{2}$ and the squared distances are $8$ and $2$. Thus $J=4$. A donor density of $0.8\ \mathrm{sr}^{-1}$ becomes $0.2\ \mathrm{sr}^{-1}$ at B. An inverse-density weight of $1.25\ \mathrm{sr}$ becomes $5\ \mathrm{sr}$.

Figure 6 shows the geometry and Figure 7 shows the lighting error from omitting this correction. Algorithm 4 uses the adjusted target score $\hat p'_q$ in the reservoir merge and checks visibility separately. The density and contribution-weight equations above describe the change of measure for a mapped sample. See [Ouyang et al., Equation 11 and Algorithm 4](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing).

**Reading check.** If you shift back from B to A across the same patch, what factor restores the original density?

[Next: Correlation and convergence](correlation-and-convergence.md) · [GRIS paper notes](../notes/gris.md)
