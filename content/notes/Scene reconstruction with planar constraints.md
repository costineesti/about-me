---
title: Scene reconstruction with planar constraints
draft: false
tags:
date: 2026-12-14
---
 
This is section 3.2 from [Manhattan-SDF](https://arxiv.org/pdf/2205.02836). Section 3.3 (Joint optimization of semantics and geometry) is also of interest.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/Manhattan-SDF1.png" style="max-width: 100%; height: auto;">
</div>

>[!danger] Careful
>Manhattan-SDF keeps the **camera poses fixed** (ScanNet's poses are taken as given). It only shapes the geometry, a neural SDF. Useful for *how to write* a parallel/orthogonal constraint, not for fixing poses.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/Manhattan-SDF2.png" style="max-width: 100%; height: auto;">
</div>

# 3.2 Planar constraints

Texture-less regions (where photometric and MVS depth supervision fail) are mostly **floors and walls**, and by the [[Manhattan Frame|Manhattan-world]] assumption these align with three dominant directions. So:

1. A 2D semantic segmentation network labels floor and wall pixels.
2. A normal loss forces surface points in those regions to share a direction. The normal $n(x_r)$ is the gradient of the SDF at the surface point $x_r$ hit by ray $r$.

**Floor**: the normal should point up, $n_f = \langle 0, 0, 1 \rangle$:

$$
\mathcal{L}_f(r) = \left| 1 - n(x_r) \cdot n_f \right|
$$

**Walls**: a **learnable** wall direction $n_w$. Each wall normal must be either parallel or orthogonal to it:

$$
\mathcal{L}_w(r) = \min_{i \in \{-1, 0, 1\}} \left| i - n(x_r) \cdot n_w \right|
$$

* $i = \pm 1$: the wall is parallel (or antiparallel) to $n_w$. $i = 0$: orthogonal to it. The $\min$ picks whichever is closest, so no wall has to be assigned to an axis beforehand.
* $n_w$ is initialized as $\langle 1, 0, 0 \rangle$ and its last component is fixed to $0$ $\Rightarrow$ always perpendicular to $n_f$. Only its **yaw** is learned (1 DoF).
	* Example: a wall at $85°$ from $n_w$ has $n \cdot n_w = \cos 85° \approx 0.087$ $\Rightarrow$ pulled towards orthogonal with loss $0.087$. A wall at $10°$ has $\cos 10° \approx 0.985$ $\Rightarrow$ pulled towards parallel with loss $0.015$.
* Absolute value, not squared.

$$
\mathcal{L}_{geo} = \sum_{r \in F} \mathcal{L}_f(r) + \sum_{r \in W} \mathcal{L}_w(r)
$$

with $F$, $W$ `the rays of pixels predicted as floor and wall`.

>[!info] Why "up" is fixed but $n_w$ is learned (Supp. D)
>Capturing with a gravity sensor (they name **ARKit** and ARCore) already aligns the poses with the real-world $z$-axis, and learn only the wall direction. That matches a 4-DoF reasoning: gravity is solved, yaw is the free part (has to be learned)
>
>* i.e. gravity fixes roll and pitch (tilting left/right and forward/back)

# 3.3 Joint optimization of semantics and geometry

Wrong 2D segmentation $\Rightarrow$ the planar loss flattens things that are not planar. The fix is to learn semantics **in 3D**, together with the geometry.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/Manhattan-SDF3.png" style="max-width: 100%; height: auto;">
</div>

* An extra MLP predicts semantic logits $s(x) \in \mathbb{R}^3$ (floor, wall, other) for every 3D point. They are volume-rendered like colour, then softmaxed into per-pixel probabilities $\hat{p}_f, \hat{p}_w, \hat{p}_b$.
* Each pixel's planar loss is weighted by the probability that it really is floor or wall:

$$
\mathcal{L}_{joint} = \sum_{r \in F} \hat{p}_f(r) \, \mathcal{L}_f(r) + \sum_{r \in W} \hat{p}_w(r) \, \mathcal{L}_w(r)
$$

* If a label is correct, $\mathcal{L}_f$ drops easily. If it is wrong, $\mathcal{L}_f$ stays high, and the cheapest way to lower $\hat{p}_f \mathcal{L}_f$ is to push $\hat{p}_f$ down $\Rightarrow$ the label gets corrected.
* ==Trivial solution==: all probabilities go to $0$. **Prevented** by a cross-entropy term against the 2D segmentation:

$$
\mathcal{L}_s = -\sum_{r} \sum_{k \in \{f, w, b\}} p_k(r) \log \hat{p}_k(r)
$$

* Rendering semantics from 3D also gives multi-view consensus: one wrong 2D label is outvoted by the other views.

>[!note] Same idea as the robust weights
>$\hat{p}$ plays the role of a per-measurement weight, like the switch in [[Switchable Constraints]] or $w_i$ in [[Robust Losses and GNC]]. The difference: the weight is anchored to an external prediction (the segmentation) through $\mathcal{L}_s$, instead of to a fixed prior.

>[!danger] Limits
>* Constrains only **orientation**, never position: two parallel walls can still be at the wrong distance.
>* Not suitable for non-Manhattan scenes (Supp. F): sloped, angled, round walls. Same caveat as [[Fine-To-Coarse Global Registration of RGB-D Scans|fine-to-coarse]].

%%
# Towards feedforward models

How could [[LoopMap]] or [[VGGT-Ω]] be pushed towards parallel/orthogonal walls? I don't know of any published work that applies a Manhattan constraint to these feedforward backbones, so everything below is an open question, not an established method.

The key difference with Manhattan-SDF: these models predict **depth and poses together** ([[Feedforward Reconstruction|feedforward]]). Normals computed from their predicted depth or pointmaps depend on both, so a loss like $\mathcal{L}_w$ would move the **cameras** too, which Manhattan-SDF never does.

Two places such a loss could enter:

* **On the outputs, after inference**: a refinement stage that optimizes depth and poses with gradient descent, as [[MASt3R-SfM]] does (with a reprojection loss, not a planar one). $\mathcal{L}_f + \mathcal{L}_w$ (or $\mathcal{L}_{joint}$) would be added terms. Precedent for structural relations inside pose refinement: [[Fine-To-Coarse Global Registration of RGB-D Scans|fine-to-coarse]].
* **During (post-)training**: LoopMap's post-training only supervises the last iteration with a reconstruction loss $\mathcal{L}_{rec}$. A planar term could in principle be added there, but this is untested.

What carries over directly from this paper, whichever route:

* "Up" is free from ARKit gravity, only the wall yaw $n_w$ needs estimating.
* Semantic labels are needed, and they can be wrong. The ablation says to weight the constraint by label confidence ($\mathcal{L}_{joint}$), otherwise expect the same precision-up / recall-down trade-off.

%%

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/Manhattan-SDF4.png" style="max-width: 100%; height: auto;">
</div>
