---
title: "Trajectory Parameterization for Aerial Robots"
category: konsep
tags: [trajectory-optimization, representation, comparison]
sources: 2
updated: 2026-06-26
---

# Trajectory Parameterization

How a trajectory is represented strongly determines planning efficiency & feasibility. Below are the common methods discussed in the drone-planning literature (especially [[decentralized-spatial-temporal-swarm]]).

## Method Comparison

| Method | Continuity | Safety | Dynamical Feasibility | Temporal Optimization | Implementation |
|---|---|---|---|---|---|
| **Polynomial** | Extra overhead | — | By Discretization | Coupled | Easy |
| **Bézier Curve** | Overhead | Analytical (conservative) | By Discretization | Coupled | Medium |
| **B-Spline** | By Nature | Analytical (conservative) | By Nature | Intractable | Medium |
| **[[minco]]** | By Nature | By Discretization | By Discretization | Decoupled | Difficult |

## Notes per Method

- **Polynomial** — widely used by traditional works; coefficients as decision variables + explicit continuity constraints. Adding waypoints requires careful configuration; optimizing the time profile requires dense matrix inversion (expensive at scale-up).
- **Bézier & B-Spline** — share the **convex hull property**: the curve lies entirely within the convex hull of its control points → easy to add constraints by restricting control points to feasible regions. But this property brings **conservatism** (prevents aggressive trajectories near physical limits). See [[b-spline]].
- **MINCO** — handles a wide variety of constraints while retaining spatial & temporal optimality; less conservative due to discretization, but requires a sophisticated implementation. See [[minco]].

## Relevance

The choice of parameterization is a fundamental design decision:
- [[fast-planner]] chooses **B-spline** (leveraging the convex hull).
- [[decentralized-spatial-temporal-swarm]] & [[neo-planner]] choose **MINCO** (decoupled temporal optimization).

## See Also
- [[minco]]
- [[b-spline]]
- [[trajectory-optimization]]
