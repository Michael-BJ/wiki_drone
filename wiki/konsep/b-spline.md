---
title: "B-Spline for Quadrotor Trajectories"
category: konsep
tags: [trajectory-optimization, representation, b-spline]
sources: 3
updated: 2026-06-26
---

# B-Spline

A basis-spline trajectory representation popular for quadrotor planning thanks to its favorable properties.

## Key Properties

- **Convex hull property** — a B-spline curve lies entirely within the convex hull of its control points. This means constraints (collision, velocity, acceleration) can be enforced just by restricting the control points → efficient.
- **Continuity by nature** — an order-n B-spline is naturally order n−1 continuous, with no extra continuity constraints needed.
- **Locality** — changing one control point affects only a local part of the curve → great for local replanning.

## Drawbacks

- **Conservatism** — the convex hull property prevents aggressive trajectories near physical limits (velocity/acceleration limits), because what is bounded is the control points, not the actual curve.
- **Time adjustment is hard** — adjusting the time profile on a twisty curve is difficult when many agents must pass through the same area (the reason [[decentralized-spatial-temporal-swarm]] switched to [[minco]]).
- Time evaluation is easier for Bézier; B-splines are more nonlinear.

## Usage: Fast-Planner

[[fast-planner]] uses a **non-uniform B-spline** as its final representation:
- The B-spline optimization leverages the convex hull to incorporate gradients from [[esdf]] + dynamic constraints → converges quickly to a smooth, safe, feasible trajectory.
- It investigates the relationship between derivative control points and time allocation → **iterative time adjustment** for feasible motion without excessive conservatism.

## Usage: EGO-Planner

[[ego-planner]] also uses a **uniform B-spline** (built on the Fast-Planner framework), exploiting the same convex hull property to constrain derivatives — but pairs it with **ESDF-free** collision evaluation ({p, v} pairs) instead of distance-field gradients. Shows the B-spline representation is independent of how obstacle gradients are obtained.

## See Also
- [[trajectory-parameterization]] — comparison table
- [[minco]] — alternative with decoupled temporal optimization
- [[kinodynamic-path-searching]] — produces the initial path that B-spline optimizes
- [[fast-planner]]
- [[ego-planner]] — uniform B-spline, ESDF-free
