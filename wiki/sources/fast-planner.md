---
title: "Fast-Planner: Robust and Efficient Quadrotor Trajectory Generation"
category: sources
tags: [trajectory-optimization, b-spline, kinodynamic, motion-planning]
sources: 1
updated: 2026-06-26
---

# Robust and Efficient Quadrotor Trajectory Generation for Fast Autonomous Flight (Fast-Planner)

**Authors:** Boyu Zhou, Fei Gao, Luqi Wang, Chuhao Liu, Shaojie Shen
**Institution:** HKUST (Hong Kong University of Science and Technology)
**Publication:** IEEE Robotics and Automation Letters (RA-L), arXiv:1907.01531v2 (2019)
**Code:** https://github.com/HKUST-Aerial-Robotics/Fast-Planner
**Video:** https://www.youtube.com/watch?v=GIYGAjOeeI8
**File:** `raw/Robust and Efficient Quadrotor Trajectory.pdf`

## Summary

A complete and robust motion-planning system for fast quadrotor flight in complex 3D environments. A three-stage pipeline: (1) [[kinodynamic-path-searching]] for a safe, kinodynamically feasible, minimum-time initial path; (2) [[b-spline]] optimization for smoothness & clearance using gradients from [[esdf]] and dynamic constraints; (3) **iterative time adjustment** to guarantee a dynamically feasible yet non-conservative trajectory.

## Problem Addressed

Two critical unsolved issues in quadrotor trajectory generation:
1. With limited onboard compute, it is hard to guarantee a safe & kinodynamically feasible trajectory with a high success rate.
2. Kinodynamic feasibility constraints are often applied **too conservatively** → less aggressive trajectories, even though many applications need high speed.

## Key Contributions

1. A robust & efficient systematic method: kinodynamic search + B-spline optimization + time adjustment, built bottom-up for safety, dynamic feasibility, and aggressiveness.
2. An optimization formulation that leverages the **convex hull property** of B-splines to incorporate gradients & dynamic constraints efficiently.
3. Investigation of the relationship between control points of derivatives and non-uniform B-spline time allocation → a **time adjustment method** for feasible & non-conservative motion.
4. Simulation + real-world evaluation; code released as a ROS package.

## Technical Approach

- **Kinodynamic path searching**: hybrid-state A* search, with graph edges being motion primitives that respect quadrotor dynamics (not straight lines). Uses Pontryagin's minimum principle for the heuristic. Cost: `J(T) = ∫||u(t)||² dt + ρT` (time + control cost).
- **B-spline optimization**: the convex hull property of uniform B-splines is used to incorporate gradients from [[esdf]] + dynamic constraints; converges quickly to a smooth, safe, feasible trajectory.
- **Iterative time adjustment**: stretches infeasible velocity/acceleration profiles without constraining feasible ones conservatively.

## Follow-up Work

[[ego-planner]] (same FAST Lab) builds directly on this B-spline framework but **removes the ESDF dependency** that Fast-Planner relies on — arguing ESDF construction is the computational bottleneck. See the ESDF debate in [[esdf]].

## See Also
- [[kinodynamic-path-searching]] — front-end path search
- [[b-spline]] — trajectory representation
- [[esdf]] — obstacle-avoidance gradients
- [[ego-planner]] — ESDF-free successor
- [[trajectory-parameterization]] — method comparison
- [[autonomous-flight-unknown-env]] — use case
