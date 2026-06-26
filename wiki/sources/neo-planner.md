---
title: "NEO-Planner: Learning to Initialize Trajectory Optimization"
category: sources
tags: [learning-based, trajectory-optimization, minco, neural-network, vision-based]
sources: 1
updated: 2026-06-26
---

# Learning to Initialize Trajectory Optimization for Vision-Based Autonomous Flight (NEO-Planner)

**Authors:** Yicheng Chen, Jinjie Li, Wenyuan Qin, Yongzhao Hua, Xiwang Dong, Qingdong Li
**Institution:** Beihang University; The University of Tokyo
**Publication:** arXiv:2309.10683v2 (8 Aug 2025)
**Code:** https://github.com/Amos-Chen98/neo-planner
**Video:** https://youtu.be/UoroRe-euDk
**File:** `raw/Learning to Initialize Trajectory Optimization for Vision-Based.pdf`

## Summary

NEO-Planner (**Neural-Enhanced Trajectory Planner**) integrates a **Neural Network Planner** into an optimization-based framework. The NN provides an informed initial trajectory (initial guess) for trajectory optimization, reducing computation cost while preserving explainability.

## Problem Addressed

- Trajectory optimization is **nonconvex** → prone to local optima.
- Computational efficiency depends heavily on the quality of the optimization's **initial values**.
- Classic path planners (A*, RRT) ignore drone dynamics, producing unrealistic initial guesses and being too slow for high-frequency replanning.
- Sampling many initial configurations raises cost linearly → impractical for MAVs with limited onboard compute.

## Key Contributions

1. **NEO-Planner** — integrates an NN Planner into an optimization-based framework; the NN generates trajectories directly from raw sensor observations (raw depth image + state).
2. **Robust Online Replanning Framework** — tolerant to planning latency for autonomous flight in unknown environments.
3. **Extensive validation** — simulation + real-world experiments.

## Technical Approach

- Trajectory is parameterized with [[minco]] — decoupling spatial shape (Q) from timing (t).
- The **NN-Planner** predicts spatial & temporal trajectory parameters directly from observations; trained supervised from an expensive **expert planner** (batch sampling, capturing multimodal trajectory solutions).
- **Spatial-Temporal Optimization** uses an L-BFGS solver; cost function: control effort, trajectory time, obstacle avoidance ([[esdf]]), dynamical feasibility.
- The expert planner uses Octomap → ESDF generator → gradient-based solver to create training data.

## Results

- Reduces optimization iterations by **20%** → **26%** decrease in computation time vs pure optimization-based methods.
- Trajectory quality comparable to baseline, generalizes well to unseen environments.

## See Also
- [[minco]] — trajectory representation
- [[esdf]] — obstacle avoidance
- [[trajectory-optimization]] — spatial-temporal optimization
- [[autonomous-flight-unknown-env]] — use case
- [[decentralized-spatial-temporal-swarm]] — also uses MINCO
