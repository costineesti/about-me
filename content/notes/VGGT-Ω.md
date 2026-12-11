---
title: VGGT-Ω
draft: false
tags:
date: 2026-12-10
---
 
Successor of [[VGGT]], from 2026. The backbone of [[LoopMap]]. [Source](https://youtu.be/Li-JmbpFrhQ?si=UxWKAHP7xmO0dRfA)

It's a feed-forward model which takes as input either raw images or a video sequence and outputs 3D point clouds together with the estimated camera poses.

It challenges the industry standard for 3D mapping. 

<div style="display: flex; justify-content: space-around;"> <div> <img src="../static/notes/vggtomega1.png" alt="flow 1" width="350" height="300"> </div> <div> <img src="../static/notes/vggtomega8.png" alt="flow 2" width="350" height="300"> </div> </div>

The bottleneck is memory. That's why Language Models have models with hundreds of billions of parameters while the original [[VGGT]] I remember is somewhere around 1 billion. To match Language Models in parameters, they employ Scene-Token Attention, Pixel Shuffle Operators and Single Head.. something.

>[!danger] VGGT-$\Omega$ is 10b in parameters!
>
><div class="container" style="display: flex; justify-content: center; align-items: center;"> <img src="../static/notes/vggtomega7.png" style="max-width: 100%; height: auto;"> </div>

>[!summary] Scene Token Attention
>Instead of allowing each token to communicate freely, they now have to communicate by first routing the information through centralalized register nodes.
>
>* It reduced the total floating point operations to only $6\%$ of the entire model's. Insane.
>
><div style="display: flex; justify-content: space-around;"> <div> <img src="../static/notes/vggtomega2.png" alt="flow 1" width="350" height="300"> </div> <div> <img src="../static/notes/vggtomega3.png" alt="flow 2" width="350" height="300"> </div> </div>

In Global Attention, every token of an image corresponds to each of the rest. Mathematically, the memory required to compute these connections scale quadratically to the image resolution (reason why in these architectures you want to use a lower resolution).

Another innovation is messing with the decoding heads (Dense Prediction Transformers -- DPT). They rely on High-Resolution Convolutional Layers. They require a lot of VRAM to store intermediate representations during training. 

> They get replaced by Lightweight [[ml 5|MLP's]] paired with pixel shuffle operators.

>[!info] Pixel Shuffle Operators
>It's an upsampling technique. It reshapes channel dimensions by unfolding directly into a spatial grid. It allows the model to increase resolution without executing heavy mathematical convolutions.
>
><div style="display: flex; justify-content: space-around;"> <div> <img src="../static/notes/vggtomega4.png" alt="flow 1" width="350" height="300"> </div> <div> <img src="../static/notes/vggtomega5.png" alt="flow 2" width="350" height="300"> </div> </div>

The prior backbone [[VGGT]] predicted point clouds, depth, camera poses, tracks, etc. This version is focused only on depth and camera poses. Apparently it cuts VRAM usage by 70\% compared to the prior version.

To gather data for this model, they had a pipeline which kept only 800k out of 40M videos from the internet (garbage in, garbage out idea). Combined with existing datasets, they used around 4M highly precise environments.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/vggtomega6.png" style="max-width: 50%; height: auto;">
</div>

* They signal that extra inputs such as cameras, depths and scale hurt when added during pre-training, but help when added only during fine-tuning -- my situation exactly.
* strong motion blur, and unstable predictions on noisy indoor data such as ScanNet++