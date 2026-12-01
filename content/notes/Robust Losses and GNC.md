---
title: Robust Losses and Graduated Non-Convexity (GNC)
draft: false
tags:
date: 2026-12-01
---

[Barron paper](https://openaccess.thecvf.com/content_CVPR_2019/papers/Barron_A_General_and_Adaptive_Robust_Loss_Function_CVPR_2019_paper.pdf), [GNC paper](https://arxiv.org/abs/1909.08605)

Two papers that go hand-in-hand. Barron (CVPR 2019) gives **the loss**: from least squares to very robust. Yang et al. (RA-L 2020) give **the optimization strategy**: how to use that loss during the solve without getting stuck, and why it is the same idea as [[Switchable Constraints]].

>[!summary] In short
>* **Barron**: which loss, and one parameter $\alpha$ that controls robustness.
>* **GNC**: start from a convex loss, make it non-convex gradually, and decide per measurement how much to trust it.
>* **[[Switchable Constraints]]**: an earlier, hand-tuned, local special case of the same weights + penalty formulation.

>[!question] When to use GNC and when to use Switchable Constraints?
>
>This will mostly be an ablation, I think. Switchable Constraints apply to loop closures while GNC can be applied on any measurement.

# A General and Adaptive Robust Loss Function (Barron)

$$
\rho(x, \alpha, c) = \frac{|\alpha - 2|}{\alpha} \left( \left( \frac{(x/c)^2}{|\alpha - 2|} + 1 \right)^{\alpha/2} - 1 \right)
$$

* $c$ is the scale: the size of residual where the loss starts to "give up" on a point.
* $\alpha$ is the shape: it controls robustness.

| $\alpha$ | Loss |
|---|---|
| $2$ | L2 (least squares) |
| $1$ | Charbonnier / pseudo-Huber |
| $0$ | Cauchy |
| $-2$ | Geman-McClure |
| $-\infty$ | Welsch |

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/GNC1.png" style="max-width: 100%; height: auto;">
</div>

**Probabilistic view**: $\rho$ is the [[neg log likelihood]] of a distribution that is a normal for $\alpha = 2$ and a Cauchy for $\alpha = 0$ -- exactly the comparison from [[Gaussian vs. Cauchy]], now as one continuous family.

> **The property that matters for GNC**: the loss is **monotonic in $\alpha$**, $\frac{\partial \rho}{\partial \alpha} \geq 0$. Start at $\alpha = 2$ (convex), then lower $\alpha$ step by step $\Rightarrow$ more robust, more non-convex. That is graduated non-convexity with the shape as the knob.

* The **adaptive** part ($\alpha$ learned by gradient descent, per output dimension) targets neural network training (VAEs, monocular depth). Not what I need for a pose solver.

# Graduated Non-Convexity for Robust Spatial Perception (Yang et al.)

**Problem**: robust losses make the cost non-convex $\Rightarrow$ local solvers need a good initial guess, and global (certifiable) solvers only exist for least squares.

**Black-Rangarajan duality**: minimizing a robust loss $\rho$ is equivalent to

$$
\min_{x, \; w_i \in [0,1]} \sum_i w_i \, r_i^2 + \Phi_\rho(w_i)
$$

* every measurement gets a weight $w_i$ (1 = inlier, 0 = outlier).
* $\Phi_\rho$ (the **outlier process**) penalizes switching a measurement off. Its form follows from $\rho$.

**GNC**: replace $\rho$ by a surrogate $\rho_\mu$ that is convex for one value of $\mu$ and recovers $\rho$ in the limit. Then alternate:

1. **Variable update**: weighted least squares with $w_i$ fixed (any solver, global or local).
2. **Weight update**: minimize over $w_i$ with $x$ fixed -- **closed form**.
3. **Anneal** $\mu$, repeat.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/GNC2.png" style="max-width: 100%; height: auto;">
</div>

**Truncated Least Squares (TLS)**, the one that works best:

$$
\rho(r) = \begin{cases} r^2 & \text{if } r^2 \leq \bar{c}^2 \\ \bar{c}^2 & \text{otherwise} \end{cases}
\qquad
w_i = \begin{cases} 1 & \text{if } r_i^2 \leq \frac{\mu}{\mu+1}\bar{c}^2 \\ \frac{\bar{c}}{|r_i|}\sqrt{\mu(\mu+1)} - \mu & \text{in between} \\ 0 & \text{if } r_i^2 \geq \frac{\mu+1}{\mu}\bar{c}^2 \end{cases}
$$

* $\mu$ starts small (convex) and grows, $\mu \leftarrow 1.4\mu$, until the weighted residual sum converges.
* Weights end up **binary**: each measurement is in or out.
* $\bar{c}$ is the largest residual an inlier can have $\Rightarrow$ a threshold in metres or degrees I can reason about.

**Geman-McClure**: $w_i = \left(\frac{\mu\bar{c}^2}{r_i^2 + \mu\bar{c}^2}\right)^2$, with $\mu$ starting at $2r_{max}^2/\bar{c}^2$ and decreasing, $\mu \leftarrow \mu/1.4$, until $\mu < 1$.

**Results**: robust to $70$-$80\%$ outliers, better than RANSAC, faster than specialized global solvers. On [[ai for robotics 3|PGO]] (INTEL, CSAIL), GNC-TLS beats DCS and PCM and stays robust up to $90\%$ outliers on CSAIL.

# Comparison with Switchable Constraints

The switch prior of [[Switchable Constraints]] is a hand-designed $\Phi$. The GNC paper says it directly: robotics used this outlier process *"without acknowledging the connection with robust estimation, and with a heuristic design of the penalty terms"*.

* Switch $s_{ij}$ $\leftrightarrow$ weight: $\Psi(s)^2$ scales the information matrix, so $w = s^2$.
* Switch prior $\lVert \gamma - s \rVert^2_\Xi$ $\leftrightarrow$ $\Phi(w)$.
* DCS (dynamic covariance scaling) is the closed-form version of switchable constraints.

|                             | Switchable Constraints                                | GNC                                                             |
| --------------------------- | ----------------------------------------------------- | --------------------------------------------------------------- |
| Decision variable           | switch $s_{ij}$, optimized jointly with the poses     | weight $w_i$, closed-form update in a separate step             |
| Starting point              | all switches at $\gamma = 1$, a prior pulls them back | all weights at $1$, because the loss starts convex              |
| What controls the decisions | $\Xi$ (fixed, tuned to $1$) and the initial guess     | the schedule on $\mu$                                           |
| Loss                        | implicit, from the switch prior                       | explicit: GM or TLS                                             |
| Initial guess               | required (local method)                               | not required with a global solver, wider basin with a local one |
| Applied to                  | loop closures only                                    | any measurement                                                 |

>[!danger] What neither solves
>* They only **reject** wrong associations, they cannot create correct ones $\Rightarrow$ no help for a poor initialization ([[HBA]] has the same limit).
>* Groups of mutually consistent outliers (the corridor case from [[SUN3D|SUN3DSfM]] and [[Visual Place Recognition|VPR]]) remain hard. PCM targets exactly that.
>	* PCM: unlike Switchable Constraints and GNC, it rejects outliers **before** the optimisation rather than during it
>		* PCM would fit as a gate on loop-closure candidates from VPR, before they enter the refinement, since they don't need pose estimations

# Ties to my pipeline

* The pipeline already alternates "associate + one global solve". GNC would add a closed-form weight update per round and anneal $\mu$ over the rounds, the same way the window $\ell$ doubles.
* Candidates for weights:
	* closest-point pairs (replaces the hard cut),
	* plane merges (two parallel walls),
	* structural relationships (TLS on the angle would switch off a real $85^\circ$ corner instead of forcing $90^\circ$),
	* the ARKit trajectory prior (jumps). These factors persist across rounds, so a switchable-style decision fits best here.
