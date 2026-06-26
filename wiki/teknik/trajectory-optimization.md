---
title: "Spatial-Temporal Trajectory Optimization"
category: teknik
tags: [trajectory-optimization, optimization]
sources: 4
updated: 2026-06-26
---

# Spatial-Temporal Trajectory Optimization

The core of modern drone planning: generating a trajectory that is **smooth, safe, dynamically feasible, and time-optimal**. "Spatial-temporal" means optimizing both the **path shape (spatial)** and the **time profile (temporal)** at once.

## Why Temporal Matters

If only the spatial shape is optimized (without temporal), trajectories tend to detour/meander to "wait out" time, producing longer paths & inferior solutions — especially when passing through narrow gaps or coordinating a swarm. See the illustration in [[decentralized-spatial-temporal-swarm]].

## General Formulation

Typically converted into an **unconstrained optimization** by summing weighted penalty functions:

```
min  K = Σ ω_x K_x
```

with typical cost components:
- **Control effort (e)** — integral of squared control input (smoothness).
- **Trajectory time (t)** — total duration.
- **Obstacle avoidance (o)** — clearance-violation penalty, often via [[esdf]].
- **Dynamical feasibility (d)** — velocity/acceleration limit violations.

Solved with a gradient-descent solver (e.g. **L-BFGS** for fast convergence).

## Challenges

- **Nonconvex** → prone to local optima; heavily dependent on the quality of the **initial guess**.
- High-dimensional variables → computationally expensive (critical for onboard MAV compute).

## Approaches in the Papers

| Paper | Representation | Front-end / Init | Solver |
|---|---|---|---|
| [[fast-planner]] | [[b-spline]] | [[kinodynamic-path-searching]] | gradient + time adjustment |
| [[ego-planner]] | [[b-spline]] | guiding path (ESDF-free) | L-BFGS (quasi-Newton) |
| [[decentralized-spatial-temporal-swarm]] | [[minco]] | — | custom solver (milliseconds) |
| [[neo-planner]] | [[minco]] | NN-Planner (initial guess) | L-BFGS |
| [[active-ntfields]] | arrival time field | — (directly from gradient) | [[pinn]] |

> Note on obstacle gradients: most methods get the **obstacle avoidance (o)** gradient from an [[esdf]]. [[ego-planner]] is the exception — it computes that gradient **directly from obstacles** ({p, v} pairs), avoiding the ESDF entirely. See the ESDF debate in [[esdf]].

## See Also
- [[minco]]
- [[b-spline]]
- [[motion-planning]]
- [[trajectory-parameterization]]
