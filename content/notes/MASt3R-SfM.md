---
title: MASt3R-SfM
draft: false
tags:
date: 2026-12-07
---

This is a method I tried alongside ORB-SLAM3 and [[DROID-SLAM]] on my data. Initially it yielded bad results on a floor since only one mis-registered image ruined the whole trajectory. Any robust back-end would have to reject these gross outliers.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/mast3r1.png" style="max-width: 100%; height: auto;">
</div>

[paper](https://arxiv.org/abs/2409.19152), [code](https://github.com/naver/mast3r)

>[!summary] MASt3R-SfM
>Classical SfM (COLMAP) is a chain of minimal solvers + RANSAC that propagates errors and breaks with low overlap or little motion. MASt3R-SfM replaces the chain with a **frozen** 3D foundation model (MASt3R) and a simple global alignment.
>
>* Works on any image collection, ordered or not, from 1 to $1000+$ images.
>* The same encoder is reused for **image retrieval** $\Rightarrow$ complexity drops from $O(N^2)$ pairs to $O(N)$.

**MASt3R** (preliminaries): given two images, it outputs for each one a **pointmap** (a 3D point per pixel, in the first image's frame), local features and confidence maps. Intrinsics and depth can be read from the pointmap. Sparse matches come from a fast reciprocal nearest-neighbour search on the features.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/mast3r2.png" style="max-width: 100%; height: auto;">
</div>

# Method

**1. Scene graph (retrieval)**

* Running MASt3R on every pair is quadratic. Instead, pick a sparse set of likely-overlapping pairs.
* Retrieval uses MASt3R's **encoder** tokens as local features with **ASMK** (Aggregated Selective Match Kernels): whiten, quantize with a k-means codebook, aggregate and binarize the residuals. Training-free, no spatial verification. Output: a similarity matrix $S \in [0,1]^{N \times N}$.
* Graph: $N_a = 20$ keyframes chosen by farthest point sampling on $S$, densely connected. Every other image connects to its closest keyframe and its $k = 10$ nearest neighbours $\Rightarrow$ $O(N_a^2 + (k+1)N)$ edges, one connected component.

>[!note] Tie to [[Visual Place Recognition|VPR]]
>This is VPR used as a pair selector: global similarity decides which images are worth matching, before any geometry.

**2. Local reconstruction**

* Run MASt3R's decoder on every edge, both orders $(n,m)$ and $(m,n)$. Encoder features are cached from step 1.
* Each image gets several pointmap estimates (one per edge). They are averaged into a **canonical pointmap**, weighted by confidence:

$$
\tilde{X}^n_{i,j} = \frac{\sum_{e \in \mathcal{E}^n} C^{n,e}_{i,j} \, X^{n,e}_{i,j}}{\sum_{e \in \mathcal{E}^n} C^{n,e}_{i,j}}
$$

* From it: canonical depth $\tilde{Z}^n$ and focal length (centred principal point, no distortion).
* **Constrained pointmap**: the 3D points are not free, they are rebuilt from depth, intrinsics, pose and a per-camera scale $\sigma_n$, so they always obey the pinhole model:

$$
\chi^n_{i,j} = \frac{1}{\sigma_n} P_n^{-1} K_n^{-1} Z^n_{i,j} \, [i, j, 1]^T
$$

**3. Coarse alignment (3D)**

* Fix depth and intrinsics, find the scaled rigid transformation of every pointmap so that **matching 3D points** come together, weighted by match confidence $q_c$:

$$
\sigma^*, P^* = \arg\min_{\sigma, P} \sum_{(n,m) \in \mathcal{E}} \sum_{c \in \mathcal{M}^{n,m}} q_c \left\lVert \chi^n_c - \chi^m_c \right\rVert^{\lambda_1}
$$

* ==Compared to DUSt3R's global alignment: only sparse matches instead of dense pointmaps $\Rightarrow$ much less memory.==
	* Could be one direction for the edge devices further down the line!
* Optimized with **Adam** (gradient descent, not Gauss-Newton), 300 iterations. $\min_n \sigma_n = 1$ to avoid the trivial solution.

**4. Refinement (2D)**

* Now free depth, intrinsics, poses and scales, and minimize the **2D reprojection error** in both directions (like [[RPCN 15|BA]], again with Adam):

$$
\mathcal{L}_2 = \sum_{(n,m) \in \mathcal{E}} \sum_{c \in \mathcal{M}^{n,m}} q_c \left[ \rho\left(y^n_c - \pi_n(\chi^m_c)\right) + \rho\left(y^m_c - \pi_m(\chi^n_c)\right) \right], \qquad \rho(x) = \lVert x \rVert^{0.5}
$$

* $\rho$ with exponent $< 1$ is a robust loss on the **individual matches** (see [[Robust Losses and GNC]]).
* **Pseudo-tracks**: matches from different pairs rarely hit exactly the same pixel, so they would pull neighbouring 3D points apart. 
	* Fix: a grid of **anchor points** every $\delta = 8$ px. Each pixel's depth is tied to its anchor with a constant ratio from the canonical depth, $Z_{i,j} = o_{i,j} \dot{Z}_{u,v}$ $\Rightarrow$ nearby matches share one variable, and only $1/64$ of the depths are optimized.

# Results

* **Tanks&Temples** (subsampled to 25 / 50 / 100 / 200 views / full): nearly constant ATE at every scale. COLMAP, ACE-Zero, FlowMap and VGGSfM degrade with few views. COLMAP doesn't converge on some scenes, and **FlowMap and VGGSfM run out of memory on large sets even with 80 GB GPUs.**
* **FlowMap splits** (consecutive video frames): on par with FlowMap, slightly worse than [[DROID-SLAM]], which only works on video.
* **CO3Dv2 / RealEstate10K**: stays robust down to 3 views.
* **ETH3D** (unordered photos, up to 76 per scene): best by a large margin. ACE-Zero and FlowMap can't handle non-video input.

>[!danger] What explains my floor result
>* The method **always outputs a pose for every image** by design, there is no image rejection. One mis-registered image stays in.
>* The robust loss $\rho$ acts on individual matches. A **wrong pair** whose matches agree with each other (e.g. two similar-looking rooms) is consistent within itself, so the per-match loss doesn't remove it. That is the grouped-outlier case from [[Switchable Constraints]].

>[!question] My thoughts
>* I believe this works best for unordered sets. Not necessarily for what I'm trying to do.
