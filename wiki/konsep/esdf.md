---
title: "ESDF / SDF — (Euclidean) Signed Distance Field"
category: konsep
tags: [mapping, obstacle-avoidance, map-representation]
sources: 3
updated: 2026-06-26
---

# ESDF / SDF (Euclidean Signed Distance Field)

A map representation that stores, for each point in space, the **distance to the nearest obstacle** (signed: positive in free space, negative inside obstacles). The gradient of this field points away from obstacles → directly usable for obstacle avoidance in trajectory optimization.

## Uses

- Provides **gradients** to push trajectories away from obstacles during optimization (soft-constrained methods).
- Constant-time O(1) collision queries, unlike point clouds which are logarithmic in map size.
- Can be built quickly by fusing depth measurements.

## Limitations

- **Grid-based** → limited to a fixed resolution due to computation & memory cost (especially for large real-world data / high-dimensional C-space).
- **Truncated SDF (TSDF)** is a common variant.
- **Building the ESDF is the bottleneck** — per EWOK statistics, ESDF computation can take ~**70%** of total local-planning time. Worse, a local trajectory only touches a small subspace of the ESDF updating range, so most computed values are **redundant** (never used by the planner). This is exactly the inefficiency [[ego-planner]] targets.

## The ESDF Debate: Use It or Skip It?

There are two opposing camps in this wiki — notably both involving FAST Lab (Fei Gao):

- **Pro-ESDF:** [[fast-planner]] and [[neo-planner]] rely on a pre-built ESDF for obstacle-avoidance gradients. It gives clean, reusable distance gradients across the whole local volume.
- **ESDF-free:** [[ego-planner]] argues the field is wasteful and removes it — computing collision gradients **directly from obstacles** via {p, v} pairs (anchor point + repulsive direction), only when the trajectory actually hits an obstacle. Claims >1 order of magnitude lower computation time with comparable trajectory quality.
- **Different map entirely:** [[active-ntfields]] replaces SDF with an **arrival time field** ([[eikonal-equation]]) that directly yields a path via its gradient — whereas SDF needs a separate motion planner (SMP/TO) on top.

## Usage in the Papers

- [[fast-planner]] — B-spline optimization incorporates gradients from a Euclidean distance field (EDF) for clearance.
- [[neo-planner]] — the expert planner uses Octomap → ESDF generator → gradient-based solver; obstacle avoidance is part of the optimization cost function.
- [[ego-planner]] — **deliberately ESDF-free**; the central critique of ESDF in this wiki.
- [[active-ntfields]] — **compares** SDF against its approach: SDF is good for batch collision queries, but finding a path still needs a separate motion planner (SMP/TO). Active NTFields proposes the **arrival time field** as an alternative that directly yields a path via the [[eikonal-equation]].

## See Also
- [[eikonal-equation]] — arrival time field alternative
- [[ego-planner]] — the ESDF-free counterargument
- [[fast-planner]]
- [[neo-planner]]
- [[motion-planning]]
