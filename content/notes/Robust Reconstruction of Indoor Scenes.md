---
title: Robust Reconstruction of Indoor Scenes
draft: false
tags:
date: 2026-12-07
---

Paper from 2015. The idea is to combine geometric registration of scene fragments with robust global optimization. 

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/robust_rec1.png" style="max-width: 50%; height: auto;">
</div>

Their pipeline is geometric: pairs of local scene fragments are registered and a global model is constructed based on these pairwise alignments 

>[!summary] Pairwise Alignment (Image Registration)
>It's where you take two different images and try to warp one on the other based on the detected keypoints and extract translation + rotation.
>
>What I described is mostly feature-based rigid pairwise alignment. It can also be used to detect similarity and it can also be done via intensity-based methods (e.g. comparing pixel brightness directly without keypoints)

Multiple methods fail at pairwise alignment due to outliers (Lu and Milios, Huber and Hebert). They employ a line process formulation which retains a least-squares form and can be optimized by standard solvers.

>[!info] They describe an experimental procedure for quantitative evaluation of reconstruction quality on real-world scenes in the absence of ground-truth data!

One problem with RGB-D reconstruction systems is that they detect loop closures by matching individual RGB-D images using either visual features (SIFT, SURF keypoints) or through dense image registration. This approach is liable to miss loop closures that are not certified by matching images. Their setting is different since real-time performance is not a requirement.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/robust_rec2.png" style="max-width: 50%; height: auto;">
</div>

They use an objective which identifies outliers by directly optimizing for surface alignment. 

# Overview

**1. Fragment construction**

* Split the RGB-D video into $k$-frame segments ($k = 50$).
* Estimate the trajectory inside each segment with RGB-D odometry and fuse the depth images into a mesh (TSDF, Curless and Levoy).
* A fragment integrates out sensor noise, gives more reliable normals, and covers more of the scene than a single image without suffering much drift. Fragments are analogous to *submaps* in robotic mapping.
* $P_i$ is the vertex set of fragment $i$, $R_i$ the odometry transformation aligning $P_i$ to $P_{i+1}$.

**2. Geometric registration**

* Odometry alone drifts, so non-consecutive fragments that overlap end up misaligned.
* Run geometric registration on **every pair** $(P_i, P_j)$. If it aligns them with enough overlap $\Rightarrow$ candidate loop closure with transformation $T_{ij}$.

**3. Robust optimization**

* Most candidates are false positives. A dense surface alignment objective + a **line process** over the loop closures jointly estimates the poses and the validity of each loop closure.

**4. Final model**

* Refine the surviving odometry and loop closure transformations with [[ICP]].
* [[ai for robotics 3|Pose graph optimization]] (g2o) for the final fragment poses $\{T_i\}$.
* Optional non-rigid refinement (SLAC), then volumetric integration into one mesh.

# Geometric Registration

They first benchmark existing surface registration algorithms on the augmented ICL-NUIM dataset (synthetic, with realistic trajectories and noise).

* A fragment pair is a ground-truth loop closure if the overlap covers $> 30\%$ of the smaller fragment.
* A proposed $T_{ij}$ is a true positive if it brings the ground-truth correspondences $K^*_{ij}$ into alignment:

$$
\frac{1}{|K^*_{ij}|} \sum_{(p^*, q^*) \in K^*_{ij}} \lVert T_{ij} p^* - q^* \rVert^2 < \tau^2, \qquad \tau = 0.2\text{m}
$$

* This avoids weighting rotation vs. translation errors arbitrarily.
* The oldest method (Rusu et al., FPFH) beats the more recent ones. They use their modified version.
* Even the best has precision **below 20%**: surface geometry sampled at limited range, resolution and FOV, plus noise $\Rightarrow$ aliasing. Many false alignments look plausible when inspected on their own.

>[!note] Their argument
>Instead of building a pairwise registration with near-perfect precision, accept the low precision and fix it with a **global** analysis of the scene.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/robust_rec3.png" style="max-width: 100%; height: auto;">
</div>

# Robust Optimization

Pose graph with vertices $\{P_i\}$ and edges $\{R_i\} \cup \{T_{ij}\}$:

$$
E(\mathbf{T}) = \sum_i f(T_i, T_{i+1}, R_i) + \sum_{i,j} f(T_i, T_j, T_{ij})
$$

Most $T_{ij}$ are wrong and corrupt the result. So they add a **line process** $L = \{l_{ij}\}$, $l_{ij} \in [0, 1]$, the validity of each loop closure, optimized jointly with the poses:

$$
E(\mathbf{T}, \mathbf{L}) = \sum_i f(T_i, T_{i+1}, R_i) + \sum_{i,j} l_{ij} \, f(T_i, T_j, T_{ij}) + \mu \sum_{i,j} \Psi(l_{ij}), \qquad \Psi(l_{ij}) = \left(\sqrt{l_{ij}} - 1\right)^2
$$

* The prior $\Psi$ pushes $l_{ij} \rightarrow 1$ (keep as many loop closures as possible).
* If a loop closure distorts the configuration and causes a disproportionate increase in the alignment terms, it is smoothly disabled, $l_{ij} \rightarrow 0$.

**Alignment term: how wrong is a loop closure?**

To judge a loop closure, they don't compare poses. They compare **surfaces**: apply the proposed transformation, overlay the two fragments, and measure how far apart the overlapping points end up.

* Only points that are already close after alignment count as matches ($< 5\text{cm}$, roughly the sensor noise).
* Correct loop closure $\Rightarrow$ the surfaces sit on top of each other, small error.
* Wrong loop closure $\Rightarrow$ walls and furniture don't line up, large error.

>[!example] Example
>Two fragments of the same office desk. A wrong loop closure shifts one by $30\text{cm}$: the desk surface appears twice, and every matched point contributes $30\text{cm}$ of error. A correct one leaves only a few millimetres of noise.

**The trick that keeps it cheap**: summing over thousands of points at every iteration would be slow. Because the points of a fragment never change, they pre-compute that sum **once** per loop closure. During optimization, each loop closure then costs as much as a normal pose graph edge, but still "knows" the full surface geometry.

**When is a loop closure switched off?** When its surface error grows larger than the reward for keeping it. That reward scales with the number of matched points and the same $20\text{cm}$ tolerance as in the benchmark. A loop closure that misaligns the surfaces by more than about $20\text{cm}$ on average costs more than it is worth, so it gets disabled.

* Optimized with g2o. Loop closures with $l_{ij} < 0.25$ are pruned, the rest go to the final model.

| | Recall before | Precision before | Recall after | Precision after |
|---|---|---|---|---|
| Average | 59.2 | 19.6 | 57.8 | **97.7** |

* Precision $\times 5$, recall drops only $1.4\%$.

**Comparison with [[Switchable Constraints]]** (loop closure precision, %):

| | Original | SC | EM (Lee et al.) | Ours |
|---|---|---|---|---|
| Average | 19.6 | 35.7 | 28.4 | **97.7** |

* The basic formulation (line process on a pose graph) is the same as switchable constraints. The difference is the **dense surface alignment** term: SC and EM only use the relative pose of each edge.

>[!note] Connection to [[Robust Losses and GNC]]
>$\Psi(l) = (\sqrt{l} - 1)^2$ has the same form as the GNC Geman-McClure outlier process, $\Phi = \mu\bar{c}^2(\sqrt{w} - 1)^2$. So this line process is a Geman-McClure robust loss (Black-Rangarajan duality) with a fixed scale and no annealing.

# Evaluation

**Datasets**

* **Augmented ICL-NUIM**: synthetic living room and office, 4 sequences, ground-truth surfaces.
* **[[SUN3D]]**: 8 scenes that Xiao et al. reconstructed with manual assistance (object-level correspondences).

**Synthetic scenes**: mean distance to the ground-truth surface (m).

| | Kintinuous | DVO SLAM | SUN3D SfM | Ours | GT trajectory |
|---|---|---|---|---|---|
| Average | 0.16 | 0.12 | 0.10 | **0.05** | 0.04 |

* Error halved w.r.t. [[SUN3D|SUN3DSfM]], close to fusing along the ground-truth trajectory.
* Trajectory RMSE reduced by $\times 2.2$.
* **Ablation: replacing the geometric loop closure detection with image-based (DVO SLAM, all frame pairs), or the robust optimization with SC or EM, degrades accuracy significantly.**

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/robust_rec4.png" style="max-width: 100%; height: auto;">
</div>

# Limitations

* If the video contains no loop closures, odometry drift accumulates and distorts the model.
* Catastrophic odometry failure inside a fragment (missing or misshapen fragments) is not modeled. Uncertainty is only at the inter-fragment level.
* They suggest real-time operator feedback to close loops and integrating inertial data.
