---
title: Switchable Constraints for Robust Pose Graph SLAM
draft: false
tags:
date: 2026-12-01
---


From 2012 (IROS), Sünderhauf and Protzel. This paper aims at making the SLAM back-end robust against wrong loop closures, instead of trusting the front-end to deliver only correct ones. Related to [[Loop Closure]].

>[!summary] Switchable Constraints
>Back-ends like g2o or iSAM2 are least-squares optimizers $\Rightarrow$ one wrong loop closure pulls with full quadratic force and can wreck the whole map (see [[Gaussian vs. Cauchy]]). The front-end ([[Visual Place Recognition|place recognition]]) is assumed to be perfect, which it never is.
>
>Their idea: make the **topology of the graph** part of the optimization. Every loop closure gets a **switch variable** $s_{ij}$ that can turn the constraint on or off, and the optimizer decides jointly on the poses *and* which constraints to trust.
>
>* Odometry constraints stay unchanged, only loop closures are switchable.
>* No new data association technique -- outliers are rejected *during* the optimization.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/switchable1.png" style="max-width: 100%; height: auto;">
</div>

>[!question] My thoughts
>* How does this compare to a robust kernel (Huber, Cauchy)?
>	* Up to two orders of magnitude lower RPE than the non-robust back-end, **even when that one uses a Huber kernel**.
>* Which constraints in my pipeline would be "switchable"?
>* ...

# Formulation

$$
X^*, S^* = \underset{X, S}{\text{argmin}}
\underbrace{\sum_i \left\lVert f(x_i, u_i) - x_{i+1} \right\rVert^2_{\Sigma_i}}_{\text{odometry}}
+ \underbrace{\sum_{ij} \left\lVert \Psi(s_{ij}) \cdot \left(f(x_i, u_{ij}) - x_j\right) \right\rVert^2_{\Lambda_{ij}}}_{\text{switchable loop closures}}
+ \underbrace{\sum_{ij} \left\lVert \gamma_{ij} - s_{ij} \right\rVert^2_{\Xi_{ij}}}_{\text{switch priors}}
$$

**Switch function** $\Psi: \mathbb{R} \rightarrow [0, 1]$

* Earlier work used a sigmoid, but it has a **plateau** (tiny gradient over a large range) where the optimizer gets stuck.
* Here: linear, $\Psi(s_{ij}) = s_{ij}$ with $0 \leq s_{ij} \leq 1$ $\Rightarrow$ better convergence.

**Two equivalent interpretations**

* *Topological*: the switch literally removes the edge from the graph.
* *Probabilistic*: the switch scales the information matrix, driving the covariance to infinity:

$$
\hat{\Lambda}_{ij}^{-1} = \Psi(s_{ij})^2 \cdot \Lambda_{ij}^{-1}
$$

**Switch prior**

* Without it, the cheapest solution is to switch everything off. The prior anchors each switch at its initial value $\gamma_{ij} = 1$ (accept all loop closures at first), with $s_{ij} \sim \mathcal{N}(\gamma_{ij}, \Xi_{ij})$.
* $\Xi_{ij}$ is the penalty for deactivating: small $\Xi_{ij}$ = hard to switch off. A front-end could set it per constraint to express its confidence.
* Cannot be derived mathematically, it is set empirically: $\Xi_{ij} = 1$ works for all datasets (good range $0.3 \leq \xi \leq 1.5$, independent of the number of outliers).

They add up to $1000$ **false loop closures** with four policies:

* **Random**: between two random poses (long, easy to spot).
* **Local**: between nearby poses -- nearby places look alike, so this is the realistic case.
* **Randomly grouped**: $20$ successive, *mutually consistent* wrong constraints -- e.g. driving through a corridor that looks like another corridor (perceptual aliasing).
* **Locally grouped**: the same, but between nearby places.

>[!note] Why the grouped policies matter
>A group of consistent wrong constraints supports itself, so it is much harder to reject than a single random one. This is the [[Visual Place Recognition|VPR]] failure mode from [[SUN3D|SUN3DSfM]]'s corridor.

* Non-local outliers take longer to converge than local ones. Gauss-Newton sometimes increases $\chi^2$ before converging $\Rightarrow$ the problem is non-convex.

