---
title: 3DU
draft: true
tags:
---
 
1. Does this implementation follow a Gaussian-distribution model or a mixture, or Cauchy? of the points/noise.

* at 3DU we use Gaussian by default, even though Cauchy and Huber exist. The weights are fixed budgets set in the code, not variances estimated from data.
* Outliers are cut, not down-weighted. Instead of a robust loss, the code throws suspect correspondences away before solving.
* drop pairs farther than $mean + 6 \cdot std$

so what I understand is: any wrong pair that survives the cutoffs pulls with full quadratic force. Need to compare the two.

---

2. Do we have a global optimization of a cost function, like a nonlinear least squares? or is it only the optimization inside each growing window?

Yes, there is a global cost function, and the growing window is not what gets optimised. The window only decides which planes get merged; the optimisation itself always runs over all frames of the floor at once.

What happens in each of the 8 rounds (the loop at `Register.cpp:401`):

1. Build correspondences for the whole floor at the current poses: closest-point pairs, per-frame planes, the merging of planes across frames, the parallel/perpendicular relationships, and the ARKit prior pairs.
   - The window (3 m of camera path, doubling each round: 3 → 6 → 12 m …) is used only here, in buildLevel1 and buildRelationships (`Register.cpp:441–442`). It limits which planes can be merged into one wall: only planes seen within that stretch of the path.
2. Assemble one global energy with every residual of every frame and plane: point pairs + plane hierarchy + Manhattan relationships + ARKit prior + a small damping term.
3. Solve one linear system for all unknowns together: 6 per frame, for every frame on the floor, plus 6 per plane (solveStep, around Register.cpp:715). That's a single sparse Cholesky solve of (JᵀJ + λ²I) x = −Jᵀf. If the factorisation fails, it retries with Levenberg–Marquardt damping, in `wsrefine` only.
4. Apply that step to every pose, re-align the gauge with the Manhattan step, and double the window.

So, is it nonlinear least squares? The energy is a nonlinear least-squares cost, and each round takes a Gauss–Newton step on it globally. But it is not solved to convergence:

- One Gauss–Newton step per round: after each step, all correspondences are rebuilt from scratch, so the cost function itself changes between steps.
- Exactly 8 rounds, with no convergence check.

It's closer to ICP-style alternation (associate, take one global step, repeat) than to a classic bundle adjustment that minimises one fixed cost function until it converges.

What this means for your hypotheses:

- Global solve, local links. Every frame is in the same solve, so information can propagate across the floor. But two parts of the floor are only connected if a correspondence links them. Point pairs need ≤ 0.2 m, plane merges need to fall within the window, and the ARKit prior only links frames within 12 frames of each other. A revisit that has drifted more than about 0.2 m never gets a link, so the global solve has nothing to correct with. That's hypothesis (b) again, in solver terms.

---

And so the cost function is minimized starting from some given initial estimate $x$ of the minimum? What numerical optimization is used? I understand we do not iterate to convergence -- would that help? Second Order methods, Gauss-Newton and Least Squares, what are the set of constraints and how are they introduced in the optimization?

1. Starting point and what is solved for

- Initial estimate: the raw ARKit poses, expressed relative to frame 0, X_i = C·L₀⁻¹·L_i·C with C = diag(1,−1,−1), then rotated by the Manhattan alignment. Every run starts from wherever ARKit put the cameras.
- Each step solves for a small correction, not for the poses themselves. Each round it linearises around the current poses and solves for an increment δ: 6 numbers per frame and 6 per plane. A point moves as p′ = c + (I + [r]×)(p − c) + t, with small rotation r about a rotation centre c, plus translation t.
- The poses are then updated with δ (R ← R_z R_y R_x R, t ← t + …), and the next round linearises around the new poses.

2. The numerical method

- Gauss–Newton: the residuals f are linearised (Jacobian J), and the step solves the normal equations

  (JᵀJ + λ²I) δ = −Jᵀf

  JᵀJ is the usual Gauss–Newton approximation of the Hessian. It drops the second-derivative terms of the residuals, so it's "second-order-like" without computing true second derivatives.
- λ² comes from the "inertia" term: a fixed penalty on the step size, which keeps the system solvable. It's like a constant Levenberg–Marquardt damping, without the adaptive λ of true LM.
- Linear algebra: first the per-frame plane unknowns are eliminated (Schur complement), then sparse Cholesky. If the matrix isn't positive definite, wsrefine retries with LM damping (λ = 1e-6 … 1); the old code would fail.
- No line search and no trust region: the full step is always taken, so nothing guarantees the cost goes down at each step.

3. Would iterating to convergence help?

Possibly, but it isn't a clear win:

- Two things are tied to the round counter. Each round rebuilds the correspondences and doubles the merge window (3 → 6 → 12 m …). More rounds therefore also change the coarse-to-fine schedule, not just add convergence steps.
- Converging on a fixed set of correspondences finds the true minimum of that cost. That helps when the correspondences are right; when some are wrong, it fits the wrong ones more tightly. That's hypothesis (c) again.
- You can test this without writing any code:
  - --iterations N: more rounds.
  - --freeze-after k: keep the correspondences fixed after round k and keep stepping. That's essentially "converge on a fixed cost".
  - --verbose: shows whether step_max / step_med are still shrinking at round 8. If they are, it hasn't converged.

  Run these on a few floors and score them with the ruler metric.

4. **The constraints**

There are no hard constraints: no equalities or inequalities, no Lagrange multipliers. Everything is a soft constraint, i.e. a squared residual with a weight, added to one cost:

E = E_cp + E_hier + E_struct + E_traj + λ²‖δ‖²

![[Pasted image 20261127150930.png]]

How they enter the optimisation:
- Each term's weight is a fixed budget, spread over its residuals: 1000 for point pairs, hierarchy and Manhattan; 6000 for the ARKit prior. A term's total pull therefore doesn't depend on how many residuals it has.
- Data selection is the only "hard" part, and it acts before the solve: the distance and angle gates (0.2 m, 0.25 rad, 0.3 m), the 6σ cut and the 5.4° relationship threshold. They decide which residuals exist at all; once inside, every residual is a plain squared penalty.
- The leftover freedom (moving or rotating the whole floor) isn't fixed by a constraint either. It's handled after each step by the Manhattan alignment, and at the end by pinning frame 0 to its raw pose.

So the full answer: soft-constrained nonlinear least squares, attacked with 8 damped Gauss–Newton steps, rebuilding the correspondences between steps, starting from the raw ARKit poses.

---

3. normally, the hessian would be J^T W J plus a sum of weighted second derivatives of the observations, where W is the weight matrix. How "approximate" is J^TJ to that?

Here W is already inside J, so the only approximation is dropping the second-order term. How much that matters depends on how big the residuals stay at the solution.

1. W is folded into J. The code multiplies each residual row by its weight w before assembling. The cp_norm_sq comment in Register.hpp calls Σw² the "stiffness". So the code's J is W^{1/2}J with W = diag(w²), and its JᵀJ is exactly your JᵀWJ. Weighting adds no approximation.

2. What's dropped is the second-order term:

H = JᵀWJ + Σᵢ wᵢ² rᵢ ∇²rᵢ

The Gauss-Newton approximation is extremely common in nonlinear least squares, and practically all current BA implementations use it.

---

4. 

Mostly yes: the point is to solve the system without ever forming the inverse. But using Cholesky in particular buys a few more things here.

1. Solve instead of invert. The step needs δ = −(JᵀJ + λ²I)⁻¹ Jᵀf, which is just the solution of one linear system A δ = b. Factor A = LLᵀ once, then solve two triangular systems (Ly = b, then Lᵀδ = y). Computing A⁻¹ explicitly would cost more and lose accuracy, and the step never needs it.
2. Built-in check. Cholesky fails exactly when the matrix isn't positive definite. wsrefine uses that failure as a trigger: it retries with Levenberg–Marquardt damping (λ = 1e-6 … 1) instead of crashing like the old code.

---

5.  if A = LL^T, that's the Cholesky decomposition -- which means we set D=1? This is standard for unconstrained optimization problems including BA. are there cases where A is symmetric but only positive semidefinite, and is that case approached through diagonally pivoted Cholesky decomp? What if A is symmetric but indefinite? is the Bunch-Kaufman method used -- I asume not since there's no lagrange multiplier method implemented?

You're right on the last point: no Bunch–Kaufman, and no pivoted Cholesky either. The solver avoids both cases by adding a small damping term so the system is always positive definite, then falls back to stronger damping if round-off still breaks the factorisation.

1. LLᵀ or LDLᵀ? The main path is LLᵀ: CHOLMOD supernodal Cholesky (Solve.cpp:510, and the multifrontal variant at Multifrontal.cpp:113). The per-plane 6×6 blocks eliminated by the Schur complement use Eigen's LLT (Solve.cpp:127–166). Only builds without CHOLMOD fall back to Eigen's SimplicialLDLT (Solve.cpp:590).

A small correction on "D = 1": LLᵀ isn't LDLᵀ with D = I. Same matrix, different bookkeeping: L_chol = L_unit · D^{1/2}. LLᵀ folds the pivots into L, while LDLᵀ keeps L unit-diagonal and the pivots in D, which avoids square roots. For a positive definite A, both exist, are unique, and are equally stable without pivoting.

2. Positive semi-definite cases: they exist, and are handled by damping, not pivoting. JᵀJ alone is only PSD here, for three reasons:
- Gauge freedom: moving or rotating the whole floor doesn't change the cost, which leaves 6 directions with zero curvature.
- Unobserved directions: a corridor with walls in only one direction leaves the motion along the corridor unconstrained.
- Frames with few or no features.

wsrefine adds inertia² · I to every 6×6 diagonal block (Solve.cpp:75, inertia = 100/(6·n_shapes), Register.cpp:689). That's Tikhonov regularisation: every eigenvalue of the system becomes ≥ inertia² > 0, so plain Cholesky works. The code comments say explicitly that during a step "the gauge is held only by inertia" (Register.cpp:758). The gauge is then fixed after the step by the Manhattan alignment, and at output by pinning frame 0.

The trade-off: rather than detecting rank deficiency (pivoted Cholesky, or QR with column pivoting), the damping quietly picks the minimum-norm step in the unconstrained directions. Those directions simply don't move, which is fine for the gauge. For a genuinely under-constrained corridor, it means the drift along the corridor is left untouched rather than flagged.

3. Indefinite: impossible in exact arithmetic, so no Bunch–Kaufman. JᵀJ + λ²I is a positive semi-definite matrix plus a positive definite one, hence positive definite. The Schur complement of a positive definite matrix is positive definite too. Indefinite systems would only arise in two situations, and neither applies:
- A full Newton Hessian: the dropped Σ w r ∇²r term can be indefinite.
- KKT systems from hard constraints with Lagrange multipliers: saddle-point matrices, where Bunch–Kaufman (LDLᵀ with 2×2 pivots) or similar is the standard tool. Here all constraints are soft penalties, so no such systems exist.

In practice, a failure (CHOLMOD_NOT_POSDEF) can only come from round-off on a badly conditioned matrix. Squaring the condition number in JᵀJ, combined with a tiny inertia on a large floor, makes that possible. wsrefine then retries with Levenberg–Marquardt damping (λ = 1e-6, 1e-4, 1e-2, 1). The old production binary had no fallback.

---

6. Is this implementation a second order adjustment or a first order adjustment method?

It's a second-order method in the usual BA classification (e.g. Triggs et al., Bundle Adjustment — A Modern Synthesis). There's one caveat about what it actually computes.

Why second-order. The two classes differ in what each step uses:
- First-order methods (gradient descent, plain stochastic gradient) use only the gradient g = JᵀWf and step along −g with some step size. They have no model of curvature, so they crawl along narrow valleys. Those are typical in BA, where unknowns are strongly coupled: frames, planes, gauge.
- Second-order methods build a local quadratic model of the cost, gradient plus curvature, and solve H δ = −g for the step. This applies to Newton, Gauss–Newton and Levenberg–Marquardt. wsrefine solves (JᵀWJ + λ²I) δ = −JᵀWf, which puts it in this class. It's a damped Gauss–Newton method.

The caveat. It computes only first derivatives, the Jacobian J. The curvature is the Gauss–Newton approximation JᵀWJ, without the Σ w r ∇²r term (the "how approximate" discussion above). So:
- it's not a true Newton method;
- it's often called a "second-order method using first-order information", or a Gauss–Newton (approximate-Newton) method;
- the curvature model is good when residuals are small, and poorer where wrong correspondences or non-90° corners leave large residuals.

What it lacks compared with a textbook second-order BA solver:
- Adaptive damping: λ² is fixed, not adapted like in Levenberg–Marquardt, apart from the fallback when the factorisation fails.
- Step control: no line search and no trust region, so every full step is accepted.
- Convergence: only 8 steps, with the correspondences rebuilt between them, so it never runs Gauss–Newton to convergence on one cost.

---

7. What can you tell me about the gauge freedom of this implementation?

The cost has the usual 6-dimensional gauge freedom (a rigid motion of the whole floor), with no scale freedom. The code handles it in three places, and the third, pinning frame 0, matters for how you compare results.

What the free directions are

- 3 rotations + 3 translations of the whole floor. Every term (point pairs, plane hierarchy, Manhattan relationships, ARKit relative-motion prior) depends only on relative geometry, so moving everything rigidly leaves the cost unchanged.
- No scale gauge: LiDAR depth is metric, so scale is fixed by the data.
- Tilt is part of the free rotation: there's no gravity term in the cost, even though ARKit's y axis is gravity-aligned. "Which way is down" is decided by the gauge choices below, not by the optimisation.
- Near-gauge directions also exist: weakly constrained motions, like sliding along a corridor that only has walls on two sides. These aren't true gauge freedoms, but they behave similarly in the solve.

How it's handled

1. Within a step: damping only. The inertia term λ²‖δ‖² makes the system solvable. In the free directions it simply picks the smallest step (the minimum-norm solution). The code comment says it directly: "the gauge is held only by inertia" (Register.cpp:758). The per-step diagnostic step_nonrigid_* removes the best rigid motion before reporting, so a global drift doesn't dominate the step size.
2. Between steps: re-gauging with manhattanAlign (Register.cpp:55, called twice after every step and at the start).
   - It recomputes a "Manhattan frame" from the features within 2.5 m of each camera, puts the most populated axis on +Y, puts the origin at their centroid, and snaps camera axes to world axes.
   - The code comment says this doesn't change the relative poses. It fixes the world frame in which the old code built its disk points, bounding boxes and octree.
3. At output: frame 0 is pinned. writeTrajectory applies G = L₀^input · P₀^refined⁻¹ to every pose (Trajectory.cpp:62). Frame 0 comes out exactly at its raw ARKit pose, and the whole result sits in the input's ARKit world frame.

What this means for you

- Comparing poses needs an alignment step, or gauge-free metrics. Because frame 0 is pinned, any difference between raw and refined shows up as growing with distance from frame 0, even if the error is spread evenly. That's why `wsrefine_compare` first does an optimal rigid alignment (Umeyama over camera centres) before measuring. Lengths, like your ruler metric, and relative errors between nearby frames are gauge-free and need no alignment.
- The gauge may not be purely cosmetic here. In theory the result shouldn't depend on the gauge. But per the code comment, the old method built its spatial structures in the Manhattan-aligned frame, and the legacy closest-point search reads one octree cell in an order tied to that frame. So which pairs are found can depend on the world frame, which would make the result slightly gauge-dependent. I haven't tested this. One way: rotate the input poses rigidly and check whether the refined relative poses change.
- Design option for your own BA: since ARKit's gravity direction is very accurate, the common choice in VIO/SLAM is to fix only 4 degrees of freedom (position + heading) and keep roll and pitch tied to gravity. The current cost has no gravity term, so nothing ties tilt between frames to gravity except the ARKit relative-motion prior.

---

8. so my reference frame is always the coordinate system set by the first frame?

Not quite. The output's reference frame is ARKit's world frame, the same coordinate system the raw poses and rulers live in. Frame 0 is only the anchor that holds the refined result in place within it. Three coordinate systems are involved:

 Input (raw poses): ARKit's world frame, set when the recording started: the origin is where the phone was at the start (so y = 0 is the starting height, as with the rulers), y points up along gravity, and the horizontal heading is whatever ARKit chose

During optimisation:  Internally, poses start relative to frame 0 (X_i = C·L₀⁻¹·L_i·C, so frame 0 is the origin at first). After every step, manhattanAlign moves everything into a Manhattan-aligned frame. These frames are internal only

Output (refined poses): Back in the input's ARKit world frame, via frame 0: the whole refined floor is moved rigidly so that frame 0 lands exactly on its raw pose

So the coordinate system is ARKit's, and frame 0's raw pose is what ties the refined floor to it. In practice that means two things:
- Frame 0 is never corrected. Its raw pose is taken as given, and everything else moves relative to it.
- Merged floors (several same-day recordings) share one ARKit world frame through relocalization, and only the very first frame of the first recording is pinned. The other recordings sit wherever relocalization plus refinement put them, relative to that.

This is why raw, mine, prod and the laser markers can all be overlaid without any transform: they're all in that same ARKit world frame

---

9. what camera model is assumed? pinhole i assume? I also believe the concept is monocular and not stereo?

Yes, a pinhole camera without lens distortion. And it's neither monocular-visual nor stereo: it's RGB-D, one colour camera plus LiDAR depth, and the refinement uses only the depth.

Camera model: pinhole

- Per-frame intrinsics are stored in meta.bin as a 3×3 pinhole matrix K, with no distortion coefficients. Frame 0 of a 2026 recording has fx = fy = 951.95, cx = 642.57, cy = 359.30 at 1280×720, and zero skew.
- wsrefine stage 1 states it explicitly ("Pinhole intrinsics at the depth resolution", FrameExtractor.hpp:9).
  - It inverts cameraIntrinsicsInversed and scales K down to the 256×144 depth image (depthIntrinsics, FloorFeatures.cpp:19).
  - Then it back-projects every depth pixel: x = (u − cx)/fx · d, y = (v − cy)/fy · d, z = d.
  - Remember the inherited bug: it uses the last frame's K for every frame, unless you pass --per-frame-intrinsics.
- Nothing in the refinement models distortion. ARKit reports its camera as a pinhole, and the depth map is already registered to the colour camera, so that's the model available. Any small residual lens distortion is simply ignored.
- video3d also knows a fisheye model (Kannala–Brandt, CameraModel.h), but only for another device (the Stonex X40GO scanner). Frames without a camera_model key are pinhole/ARKit, which covers all your data. wsrefine supports only pinhole.

Monocular, stereo, or RGB-D?

- There's one colour camera, so no stereo.
- But the refinement isn't monocular-visual either. It uses no image features and no reprojection errors. Stage 1 works purely on the depth map (colour is off by default, used only for display), and stage 2 aligns those 3D features. It's an RGB-D, geometry-only registration, which is why scale is fixed by the metric depth.
- The depth isn't raw LiDAR: it's ARKit's sceneDepth, where LiDAR is densified by a neural network using the colour image, and registered to the colour camera.
- ARKit's own tracking, the source of the raw poses, is monocular visual-inertial odometry (camera + IMU), helped by LiDAR on these devices. That happens on the phone; you only receive its output poses.