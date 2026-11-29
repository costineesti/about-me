---
title: Gaussian vs. Cauchy
draft: false
tags:
date: 2026-11-27
---

From Triggs et al., 2000.

<div class="container" style="display: flex; justify-content: center; align-items: center;">
    <img src="../static/notes/triggs1.png" style="max-width: 100%; height: auto;">
</div>

Visually, a Cauchy distribution and a Gaussian look almost identical because both are bell-shaped, with the Cauchy just being slightly narrower at the peak and heavier in the tails. However, that small visual difference in the tails has massive consequences when you actually sample from them or use them for estimation. As shown on the right, Gaussian samples stay tightly clustered near zero, while Cauchy samples routinely produce extreme outliers.

>[!summary] The real takeaway for optimization
>In the bottom-left plot of the [[neg log likelihood|negative log-likelihood]] -- which is the loss function minimized in [[MLE|Maximum Likelihood]] and [[optimal estimation 3|MAP]] estimation. 
>
>* Because a Guassian's tails decay exponentially, its [[neg log likelihood]] is quadratic ($\propto x^2$), meaning large errors get penalized severely.
>* A Cauchy's tails decay polynomially, so its [[neg log likelihood]] grows only logarithmically ($\propto \log(1+x^2)$).
>
>In short, if your real-word observations contain outliers (heavy tails) and you blindly assume Gaussian noise, standard least-squares optimization will let a few extreme outliers completely wreck your estimate. Modeling the noise with a heavy-tailed distribution like the Cauchy naturally acts as a robust loss function that down-weights outliers.

* at 3DU we use Gaussian by default, even though Cauchy and Huber exist. The weights are fixed budgets set in the code, not variances estimated from data.
* Outliers are cut, not down-weighted. Instead of a robust loss, the code throws suspect correspondences away before solving.
* drop pairs farther than $mean + 6 \cdot std$

so what I understand is: any wrong pair that survives the cutoffs pulls with full quadratic force. Need to compare the two.