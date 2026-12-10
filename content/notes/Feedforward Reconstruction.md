---
title: Feedforward Reconstruction Backbone
draft: false
tags:
date: 2026-12-10
---
 
Heard of this concept in LoopMap. Apparently it's been around for some time and they make waves. Long story short, general purpose [[foundation models]].

>[!summary] Feedforward Reconstruction
>Modern transformer-based feedforward reconstruction models infer scene geometry directly from a collection of images. 
>
>They comprise three components:
>
>1. an image/token encoder $E$
>2. an $L$-layer multi-view transformer aggregator $G$
>3. and task-specific prediction heads $H$
>
>Their forward pass is defined as:
>
>$$
>X := E(I) \quad Z:=G(X) \quad Y:=H(Z)
>$$

The encoder maps every image in $I$ to a set of visual tokens with optional positional encodings or register tokens, producing the encoded representation $X$. The aggregator exchanges information within and across views, yielding a globally contextualized representation $Z$. Finally, the heads decode the geometry, such as cameras, depth, point maps. For compactness, $H$ includes access to any intermediate aggregator activations used by the original heads.

> A conventional feedforward model executes this pipeline once.

Related: [[LoopMap]], DUSt3R, [[VGGT]], [[VGGT-Ω]] [[MASt3R-SfM]], [[Depth Anything|Depth Anything 3]], MapAnything

* DUSt3R was the first big step in this direction.
	* Apparently it can compute the transformation from one image to another even though there's no overlap. It's incredible how much these models generalize. It works only on pairs of images, not on sequences like [[VGGT]].
* one thing to understand is that the reference is the first image. Everything is compared to that (basically that's the initialization).