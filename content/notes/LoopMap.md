---
title: LoopMap
draft: false
tags:
date: 2026-12-10
---

[Structure from Motion by Looping a Feedforward Transformer](https://facebookresearch.github.io/loopmap/assets/loopmap.pdf)

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/loopmap1.png" style="max-width: 100%; height: auto;">
</div>

>[!info] Context
>In [[Feedforward Reconstruction|Feedforward Reconstruction Backbones]], The $L$ aggregator layers provide a fixed transformer compute budget for every image collection, and neither the decoded geometry nor the final latent representation is returned to the aggregator for further refinement. This budget does not scale with problem difficulty: a single pass poses a view-graph radius of only about one hop per global-attention layer, and on real scenes the number of iterations needed grows linearly with radius.
>

> LoopMap preserves the encoder, aggregator, and heads but turns this single-pass computation into a variable-depth loop.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/loopmap2.png" style="max-width: 100%; height: auto;">
</div>
q
They adapted the input-injected looped-transformer update $S_{k+1} := M(S_k + P)$, where

* $S_k$ is the recurrent state changing across iterations.
	* in [[LoopMap]] the final multi-view representation $Z$ becomes the recurrent latent state.
* $P$ is the problem embedding which remains fixed.
	* in [[LoopMap]] the encoded image representation $X$ becomes the fixed problem input.

This approach focuses on post-training, not necessarily changing the architecture of the backbone ([[VGGT-Ω]]).

>[!quote] LoopMap learns an optimizer-like behavior, akin to iterative matching, triangulation, disambiguation, pose graph optimization, and BA all at once. On image sets of up to 128 views, BA does not further improve its poses.

The post-training recipe is as follows:

1. Encode the images once and retain $X$ for the complete trajectory i.e. **Preserve the stationary input**
2. Run the original aggregator directly on $X$ in the first pass; in every later pass, combine the previous latent state with $X$ and feed the result through the same shared multi-view aggregator. The fusion is initialized to ignore the latent state i.e. **Fuse and replay**
3. Sample a random number of iterations, run gradients only on the last one, and supervise only the last iteration i.e. **Post-train at random depths**.

**Recurrent Latent Update**

Let $A^{(k)}$ and $Z^{(k)}:=G(A^{(k)})$ be the aggregator's input and output at iteration $k$. The recurrence applies:

$$
A^{(k)} := 
\begin{cases} 
X, & k = 1, \\ 
F(X, Z^{(k-1)}), & k \geq 2. 
\end{cases}
$$

The default fusion module $F$ applies a token-wise linear projection, initialized with $W_X = I_d, W_z=0, \text{ and } b=0$ to ignore the latent:

$$
A^{(k)} := W_XX +W_ZZ^{(k-1)} + b
$$
* $d$ is the token dimension.

**Random Depth Detached (RDD) Post-Training**

They keep only the last iteration differentiable to save training time and GPU memory usage. The final endpoint is decoded by the prediction heads, $Y^{(k)} := H(Z^{(k)})$, and trained with a geometric reconstruction loss: $\mathcal{L}_k := \mathcal{L}_{rec}(Y^{(k)},Y^*)$

* $Y^*$ is the ground truth

In the Appendix, they define:

$$
\begin{aligned}
\mathcal{L}_{\text{rec}} &:= \lambda_{\text{point}}\mathcal{L}_{\text{point}} + \lambda_{\text{rel}}\mathcal{L}_{\text{relative}} + \lambda_{\text{ray}}\mathcal{L}_{\text{ray}} \\
&\quad + \lambda_{\text{trans}}\mathcal{L}_{\text{trans}} + \lambda_{\text{rot}}\mathcal{L}_{\text{rot}} + \lambda_{\text{normal}}\mathcal{L}_{\text{normal}}.
\end{aligned}
$$

* it's supposed to retain the geometric supervision of the backbone.
* the final endpoint is converted into camera poses, rays, camera-frame point maps, and world-frame point maps

**Adaptive Stopping**

To quantify the convergence of the trajectory, they look at the change in the latent state. If the change in two consecutive latents do not exceed a stopping threshold $\gamma$, or if the maximum number of iterations $K_{max}$ is reached, then it returns *stop*.

**Results**

Funny, it's exactly the conclusion from [[VGGT]] -- general purpose models are crushing everything at the moment. Without any SLAM-specific training, it ranks in the top two on all 9 SLAM benchmarks. Same for NVS. On TDX and long-context benchmarks it tops almost everything.