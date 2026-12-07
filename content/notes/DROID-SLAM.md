---
title: DROID-SLAM
draft: false
tags:
date: 2026-12-07
---

>[!quote] Failures come in many forms, such as lost feature tracks, divergence in the optimization algorithm, and accumulation of drift.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/droid2.png" style="max-width: 100%; height: auto;">
</div>

Apparently they argue that systems based on learned features (e.g. SP+LG), neural 3D representations and combining energy learned terms with classical optimization backends yield worse accuracy to their classical counterparts on common benchmarks. However, they are sometimes more robust.

* It was huge at that time. They beat previous methods by over 30\%. It was also very robust with very few failures on real-world datasets. It was trained only with monocular input. And it generalizes to stereo or RGB-D input without any retraining.

>[!summary] DROID-SLAM
>
>This strong performance and generalization is made possible by its "Differentiable Recurrent Optimization-Inspired Design" (DROID). 
>
>* end-to-end differentiable architecture that combines the strengths of both classical approaches and deep networks. 

It builds on **RAFT** (optical flow) with two changes:

* RAFT iteratively updates optical flow between **two** frames. DROID-SLAM iteratively updates **camera poses and depth** over an arbitrary number of frames $\Rightarrow$ global refinement, loop closures.
* Each update goes through a differentiable **Dense Bundle Adjustment (DBA)** layer, so geometry is enforced inside the network, not after it.

# Related Work

Visual SLAM is usually split in two:

* **Indirect**: detect keypoints, match descriptors, minimize **reprojection error** (ORB-SLAM). Easier optimization, but only uses corners and edges.
* **Direct**: use pixel intensities, minimize **photometric error** (DSO, LSD-SLAM). Uses more of the image, but a harder optimization (needs image pyramids) and sensitive to rolling shutter.

DROID-SLAM sits in between: it uses the **full image** like direct methods, but minimizes **reprojection error** like indirect ones.

Previous end-to-end deep systems (DeepV2D, BA-Net, DeepFactors) only worked on a few frames, or optimized a small **learned depth basis** instead of per-pixel depth. A learned basis is tied to its training data $\Rightarrow$ poor generalization. 

> DROID-SLAM optimizes **per-pixel depth** directly.

# Approach

**State**: for every frame $t$, a camera pose $G_t \in SE(3)$ and a dense **inverse depth** map $d_t \in \mathbb{R}^{H \times W}_+$. Each iteration $k$ updates them by retraction on $SE(3)$ and plain addition:

$$
G^{(k+1)} = \text{Exp}(\Delta\xi^{(k)}) \circ G^{(k)}, \qquad d^{(k+1)} = d^{(k)} + \Delta d^{(k)}
$$

The hope is that repeated updates converge to a fixed point $\{G^*, d^*\}$, the true reconstruction.

**Frame graph**: an edge $(i, j)$ means frames $i$ and $j$ see the same part of the scene. The graph is rebuilt after each update, and when the camera returns to a known place, long-range edges are added $\Rightarrow$ loop closure.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/droid1.png" style="max-width: 100%; height: auto;">
</div>

**1. Features and correlation** (from RAFT)

* A CNN extracts features at $1/8$ resolution. A second network extracts **context** features that are fed to the update operator.
* For every edge, compare every pixel of frame $i$ with every pixel of frame $j$ (dot product of the features $g_\theta$) $\Rightarrow$ a 4D **correlation volume**, pooled into a 4-level pyramid:

$$
C^{ij}_{u_1 v_1 u_2 v_2} = \left\langle g_\theta(I_i)_{u_1 v_1}, \; g_\theta(I_j)_{u_2 v_2} \right\rangle
$$
* During updates, the network only *looks up* the correlation around where each pixel is currently expected to land.

**2. Update operator** (the core)

A convolutional GRU that runs many times. In each iteration:

1. Use the current poses and depths to project every pixel of frame $i$ into frame $j$ $\Rightarrow$ where each pixel *should* land. Back-project with the inverse depth, move with the relative pose, project again:

$$
p_{ij} = \Pi_c\left(G_{ij} \circ \Pi_c^{-1}(p_i, d_i)\right), \qquad G_{ij} = G_j \circ G_i^{-1}
$$

2. Look up the correlation features around that location (visual similarity), plus the flow induced by camera motion and the leftover error from the last BA.
3. The GRU predicts two things per pixel:
	* a **flow revision** $r_{ij}$: "the pixel actually lands a bit over there", so the corrected target is $p^*_{ij} = p_{ij} + r_{ij}$,
	* a **confidence** weight $w_{ij}$: how much to trust that correction.
4. The DBA layer turns these corrected correspondences into pose and depth updates.

* Global context: the hidden state is also averaged over the whole image, so the network can recognize and reject wrong correspondences (e.g. large moving objects).

>[!info] Damping and depth upsampling
>
>the hidden states of all edges that start from the same frame $i$ are pooled. From this pooled feature the network predicts:
>
>* a per-pixel damping factor $\lambda$, made positive with softplus, $\lambda = \log(1 + e^{x})$. It is added to the depth block of the BA system (see below).
>* an $8 \times 8$ **upsampling mask**. Depth is estimated at $1/8$ resolution, and the mask tells how to bring it back to full resolution. This is RAFT's **convex upsampling**: every full-resolution pixel is a weighted average of its $3 \times 3$ coarse neighbours, with weights predicted by the network (softmax over the 9 neighbours, so they are positive and sum to 1):

$$
d_{\text{fine}}(p) = \sum_{n=1}^{9} m_n(p) \, d_{\text{coarse}}(n), \qquad m_n \geq 0, \quad \sum_n m_n = 1
$$

>[!example] Idea for my pipeline: depth upsampling
>Right now I upsample depth with **nearest-neighbour**.
>
>* **Nearest-neighbour**: no new values are invented (no "flying pixels" between foreground and background), but every coarse pixel becomes a block $\Rightarrow$ staircase edges, and the block's depth is wrong for the part of it that belongs to the other side of an edge.
>* **Bilinear**: smooth, but averages across depth discontinuities $\Rightarrow$ flying pixels at object borders.
>* **Convex upsampling**: still a weighted average of neighbours, so it never goes outside their range (like NN, no extrapolation). But the weights are *learned per pixel*, so near an edge it can put all the weight on neighbours from the same side $\Rightarrow$ sharp, correctly placed edges.
>
>Catch: the weights come from a trained network that sees the image. Without one, the established non-learned version of the same idea is **joint bilateral upsampling** (Kopf et al., 2007): weights from spatial distance *and* RGB similarity, so the colour edges in the full-resolution image guide where the depth edges go.

**3. Dense Bundle Adjustment (DBA) layer**

* Find the poses and depths that best explain the corrected correspondences, with each pixel weighted by its predicted confidence. One Gauss-Newton step on:

$$
E(G', d') = \sum_{(i,j) \in \mathcal{E}} \left\lVert p^*_{ij} - \Pi_c\left(G'_{ij} \circ \Pi_c^{-1}(p_i, d'_i)\right) \right\rVert^2_{\Sigma_{ij}}, \qquad \Sigma_{ij} = \text{diag}(w_{ij})
$$

* The confidences act as the weights of a weighted least squares (Mahalanobis distance). Same role as the weights in [[Robust Losses and GNC]], but **predicted** by the network instead of computed from the residual.
* Each residual involves only one depth value $\Rightarrow$ the depth block $C$ of the system is **diagonal** and can be eliminated cheaply with the **Schur complement**, leaving a small system in the poses ([[RPCN 15|BA]]):

$$
\begin{bmatrix} B & E \\ E^T & C \end{bmatrix}
\begin{bmatrix} \Delta\xi \\ \Delta d \end{bmatrix}
=
\begin{bmatrix} v \\ w \end{bmatrix}
\quad \Rightarrow \quad
\begin{aligned}
\Delta\xi &= \left[B - EC^{-1}E^T\right]^{-1}\left(v - EC^{-1}w\right) \\
\Delta d &= C^{-1}\left(w - E^T\Delta\xi\right)
\end{aligned}
$$

* $C^{-1}$ is just $1/C$ element-wise. The predicted damping $\lambda$ is added to $C$ (like Levenberg-Marquardt, but per pixel).
* The layer is differentiable, so training backpropagates **through** the bundle adjustment.

>[!note] Intuition
>The network never outputs poses directly. It only says "this pixel matches there, with this confidence". Classical geometry (BA) then decides the poses and depths. The learning handles matching, the math handles geometry.

**4. Training**

* Trained **only** on synthetic monocular video (TartanAir), 7-frame clips, 15 unrolled iterations. 1 week on 4 RTX 3090s.
* Clips are sampled so that the average flow between frames is between $8$ and $96$ px (not too easy, not too hard).
* Loss: flow error (average L2 between the flow induced by predicted vs. ground-truth poses and depths) + pose error, applied to every iteration with weight increasing by $\gamma = 0.9$:

$$
\mathcal{L}_{\text{pose}} = \sum_i \left\lVert \text{Log}_{SE(3)}\left(T_i^{-1} \cdot G_i\right) \right\rVert_2
$$
* Gauge freedom: the first two poses are fixed to ground truth (first one removes the 6-DoF gauge, second one the scale).

# SLAM System

Two threads, running in parallel:

* **Frontend**: takes new frames, selects keyframes (only if the optical flow is large enough), connects each new frame to its 3 closest keyframes (by mean flow), and runs local BA.
* **Backend**: global BA over **all** keyframes. Each iteration rebuilds the frame graph from the flow between every pair of keyframes, adding edges in order of increasing flow. This is how loop closures appear.

* Initialization: collect 12 keyframes, connect those within 3 timesteps, run 10 iterations.
* Non-keyframe poses are recovered at the end with motion-only BA.
* **RGB-D**: depth stays a variable (sensor depth is noisy and has holes). One extra term in $E$ pulls the estimated inverse depth towards the measured one, $\sum_i \lVert d_i - d_i^{\text{sensor}} \rVert^2$.

# Experiments

**Ablations** (TartanAir validation)

* Stereo and global BA both help, even though training was mono-only.
* Global pooling in the GRU helps.
* Training on flow and adding BA only at test time ("RAFT + BA") is unstable and fails often $\Rightarrow$ BA must be **inside** training.

# Limitations

* Memory and compute: real-time needs **2 GPUs** (frontend on one, backend on the other). Long videos (up to 5000 frames) need $24\text{GB}$.
* Real-time only with downsampled images (e.g. $320 \times 512$ on EuRoC, every other frame). On TartanAir it runs at $8$ fps.
