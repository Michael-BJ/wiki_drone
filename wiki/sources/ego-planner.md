---
title: "EGO-Planner: An ESDF-free Gradient-based Local Planner for Quadrotors"
category: sources
tags: [trajectory-optimization, b-spline, esdf-free, local-planner]
sources: 1
updated: 2026-06-26
---

# EGO-Planner: An ESDF-free Gradient-based Local Planner for Quadrotors

**Authors:** Xin Zhou, Zhepei Wang, Hongkai Ye, Chao Xu, Fei Gao
**Institution:** FAST Lab, Zhejiang University
**Publication:** IEEE Robotics and Automation Letters (RA-L), arXiv:2008.08835v2 (Dec 2020)
**Code:** https://github.com/ZJU-FAST-Lab/ego-planner
**File:** `raw/EGO-Planner: An ESDF-free Gradient-based Local.pdf`

## Summary

EGO-Planner (**ESDF-free Gradient-based lOcal** planner) is a gradient-based local trajectory planner that does **not** require a pre-built [[esdf]]. Traditional gradient-based planners rely on an ESDF to evaluate gradient magnitude & direction, but building that field is the bottleneck. EGO instead formulates the collision term by comparing the colliding trajectory against a collision-free **guiding path**, storing obstacle information only when the trajectory hits new obstacles. It is built on top of the [[fast-planner]] B-spline framework.

## Problem Addressed

- Gradient-based planners depend on a pre-built ESDF, but **building the ESDF is the bottleneck** — per the EWOK statistics, ESDF computation takes ~**70%** of total local-planning processing time.
- Much of the computed ESDF is **redundant**: a local trajectory only covers a very limited subspace of the ESDF updating range, so most ESDF values contribute nothing to planning.
- This makes ESDF-based methods hard to deploy on resource-limited platforms.

> **⚠ Contradiction / contrast:** [[fast-planner]] and [[neo-planner]] both rely on ESDF for obstacle-avoidance gradients. EGO-Planner — from the **same lab and author (Fei Gao, FAST Lab)** as Fast-Planner and [[decentralized-spatial-temporal-swarm]] — argues ESDF is wasteful and removes it entirely. See the updated discussion in [[esdf]].

## Key Contributions

1. A novel & robust gradient-based local planning method that **evaluates and projects gradients directly from obstacles** instead of a pre-built ESDF.
2. A lightweight trajectory **refinement** algorithm using **anisotropic error penalization** — fits a new B-spline to a dynamically infeasible one, balancing feasibility & fitting accuracy (different penalties on axial vs radial directions).
3. Integration into a fully autonomous quadrotor system; open-source ROS package.

## Technical Approach

- Trajectory parameterized by a **uniform [[b-spline]]** Φ, leveraging the **convex hull property** (same basis as [[fast-planner]]).
- **{p, v} pairs**: for each colliding control point Qᵢ, an anchor point `p` is assigned on the obstacle surface with a repulsive direction vector `v`. Obstacle distance: `d_ij = (Qᵢ − p_ij)·v_ij`. The collision cost pushes control points away; during optimization the trajectory "rebounds" between nearby obstacles and terminates in a safe region.
- **Objective:** `min J = λ_s·J_s + λ_c·J_c + λ_d·J_d` (smoothness + collision + feasibility), an unconstrained nonlinear optimization.
  - `J_s` — smoothness: minimize squared 2nd/3rd-order derivatives of control points.
  - `J_c` — collision: piecewise twice-differentiable penalty from {p,v} pairs.
  - `J_d` — feasibility: restrict higher-order derivatives (velocity/accel/jerk) per dimension.
- **Solver:** quasi-Newton; **L-BFGS** found to outperform Barzilai-Borwein and truncated Newton (balances fast restart vs inverse-Hessian accuracy). The objective changes adaptively when new obstacles are found, requiring a solver that restarts fast.
- If the result violates dynamical limits (usually from unreasonable time allocation), **time is reallocated** and a refinement B-spline is fitted to the infeasible one.

## Significance

First gradient-based local planner to achieve planning **without an ESDF**. Generates trajectories with comparable smoothness & aggressiveness to state-of-the-art, but at **over an order of magnitude lower computation time** by omitting ESDF maintenance.

## See Also
- [[esdf]] — the map representation EGO-Planner eliminates (see critique there)
- [[fast-planner]] — the B-spline framework EGO builds on
- [[b-spline]] — trajectory representation
- [[trajectory-optimization]] — optimization formulation
- [[decentralized-spatial-temporal-swarm]] — same lab (FAST Lab)
- [[autonomous-flight-unknown-env]] — use case
