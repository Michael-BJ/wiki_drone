---
title: "Kinodynamic Path Searching"
category: konsep
tags: [path-planning, motion-planning, search]
sources: 1
updated: 2026-06-26
---

# Kinodynamic Path Searching

A front-end path-search method that finds a safe initial trajectory that is **kinodynamically feasible** (respects the vehicle's dynamics), minimal with respect to time duration and control cost — within a discretized control space.

## Principle

Originates from **hybrid-state A\*** (originally for autonomous vehicles). Similar to standard A* with an open set 𝒫 and a closed set 𝒞, but:
- **Graph edges = motion primitives** that respect quadrotor dynamics, not straight lines.
- The quadrotor state is a double integrator: `ẋ = Ax + Bu`, with control `u = p⁽ⁿ⁾(t)` bounded by `[−u_max, u_max]`.
- `Expand()` applies a set of discretized controls for a duration τ; primitives ending in the same voxel are `Prune()`d except the one with the smallest cost.
- `CheckFeasible()` checks safety & dynamic feasibility.

## Cost & Heuristic

- Trajectory cost: `J(T) = ∫₀ᵀ ||u(t)||² dt + ρT` (control effort + time).
- The **heuristic** uses **Pontryagin's Minimum Principle** — computes a closed-form trajectory from the current state to the goal, then finds the optimal time T that minimizes the cost (admissible & informative).

## Analytic Expansion

Because the control is discretized, it is hard to reach the goal state exactly. When a node is popped, an analytic trajectory directly to the goal is attempted; if it passes the feasibility check, the search terminates early → effective in sparse environments.

## Optimality & Completeness

Not theoretically guaranteed optimal/complete, but practical performance is satisfactory. The sacrifice of optimality is acceptable & adjustable; it can be extended to variable-duration primitives + a multi-resolution voxel grid.

## Usage

The front-end of [[fast-planner]] — its initial path is then smoothed by [[b-spline]] optimization (since the path search ignores free-space distance information, the path can end up too close to obstacles).

## See Also
- [[fast-planner]]
- [[b-spline]] — back-end optimization
- [[motion-planning]]
