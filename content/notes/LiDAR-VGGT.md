---
title: LiDAR-VGGT
draft: false
tags:
date: 2026-12-11
---
 
[paper](https://arxiv.org/pdf/2511.01186)

first interaction with the term LIVO (Lidar-Inertial Visual-Odometry). 

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/lidarvggt1.png" style="max-width: 100%; height: auto;">
</div>

They open by reminding the fact that [[foundation models]] such as [[VGGT]] lack metric scale. This framework tightly couples VGGT through a two-state coarse-to-fine fusion pipeline

1. pre-fusion module with robust initialization refinement efficiently estimates VGGT poses and point clouds with coarse metric scale within each session
2. post-fusion module enhances cross-modal 3D similarity transformation, using bbox-based regularization to reduce scale distortions caused by inconsistent FOVs between LiDAR and camera sensors. `I believe here I don't suffer from this since my depth is in the FOV of the camera (RGB-D)`. %%True -- I can compare predicted and measured depth pixel by pixel; no registration needed%%

in the end it achieves dense colored point clouds and outperforms the other baselines. released as open-source.

> One caveat they mention and I agree with: LIVO pipelines apparently rely on precise extrinsic calibration + tight timestamp sync across sensors. This is not always the case in real-world.

>[!info] Note to self 
>look at `VGGT-Long` and `VGGT-SLAM` and how they adopt segments processing by dividing images into smaller sessions and aligning adjacent sessions to achieve large-scale mapping. My case can reach tens of thousand of frames.
>
>"Although this reduces memory requirements, such pairwise alignment only enforces relative scale between submaps without establishing a globally consistent metric scale"
>
>Apparently low-overlap scenarios make them fragile since they derive from pixel correspondences. A case to keep in mind (e.g. degenerate frames with only walls)
>

==The idea comes down to imposing metric scale on VGGT's reconstruction by leveraging LiDAR.==

In the coarse fusion stage they use the LIO poses to refine VGGT's poses. 
%%Here I could use the ARKit poses instead. I truly believe this could replace entirely their first stage, check!
Their odometry poses already have loop closure behind them. Check if ARKit's jumps affect the pose in any way -- since a jump corrupts that session's alignment.%%

%%Also, since my depth is densified, maybe I should not only look at depth with confidence >=2? That could be an ablation actually%%

>[!quote] On [[Feedforward Reconstruction]] pipelines:
>"While these methods enable incremental scene reconstruction, they lack loop-closure mechanisms to correct accumulated drift, and thus perform reliably only on short sequences."

%%so adding a BA on any method I choose to use will be definitely beneficial!
Loop closure is not BA; LiDAR-VGGT itself uses pose graph optimization, not BA
It;s worth testing, not guaranteed.%%

%%The paper says: "While these methods enable incremental scene reconstruction, they lack loop-closure mechanisms to correct accumulated drift, and thus perform reliably only on short sequences.". Maybe I could ground it somehow using ARKit's poses? Fruit for thought.%%

Clarification: LiDAR-VGGT doesn't change [[VGGT]] at all. 

VGGT runs unchanged on chunks ("sessions") of images; LiDAR never goes into the network. Everything happens after VGGT has run:

1. Each session gets **one** similarity transform (Umeyama on its poses vs. the LiDAR-odometry poses) into the LiDAR world frame.
2. That is refined by registering the session's points to the LiDAR map, with a penalty that keeps the scale from drifting.
3. A final pose graph links the sessions: VGGT's poses inside a session, ICP between sessions (GTSAM).

The global consistency comes from the **LiDAR side**: FAST-LIO2 plus RING++ loop closure and pose graph optimization.

%%
LiDAR-VGGT gives you a useful way to order the options. There are three levels of adapting a feedforward model:

1. **Use as-is, fuse afterwards:** LiDAR-VGGT, VGGT-Long, VGGT-SLAM.
2. **Feed extra inputs through fine-tuning:** MapAnything, Pow3R, and VGGT-Ω's auxiliary-input remark.
3. **Fine-tune on your own domain data:** your 1M scans.
%%
