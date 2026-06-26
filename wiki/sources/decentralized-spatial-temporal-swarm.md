---
title: "Decentralized Spatial-Temporal Trajectory Planning for Multicopter Swarms"
category: sources
tags: [swarm, trajectory-optimization, minco, decentralized]
sources: 1
updated: 2026-06-26
---

# Decentralized Spatial-Temporal Trajectory Planning for Multicopter Swarms

**Authors:** Xin Zhou, Zhepei Wang, Xiangyong Wen, Jiangchao Zhu, Chao Xu, Fei Gao
**Institution:** FAST Lab, Zhejiang University
**Publication:** Technical Report, arXiv:2106.12481v2 (2021)
**File:** `raw/Decentralized Spatial-Temporal.pdf`

## Summary

This paper introduces **decentralized** spatial-temporal trajectory planning for multicopter swarms. Each agent plans its own local trajectory independently — doing its own sensing, planning, and controlling on a desktop CPU in real time. The approach brings the [[minco]] (MINCO) trajectory representation into multi-agent scenarios.

## Problem Addressed

- Decentralized swarms offer flexibility & robustness, but efficient spatial-temporal planning remains challenging.
- Joint spatial-temporal trajectory optimization is difficult even for a single agent.
- If only spatial deformation is performed, agents tend to circumnavigate (detour) to wait for others when passing through a narrow gap → inferior solutions.

## Key Contributions

1. **Decentralized & asynchronous planning framework** — decomposes the large swarm problem and makes the system robust to communication issues.
2. **Spatial-temporal trajectory optimization method** — extends the [[minco]] representation to multi-agent scenarios.
3. **Engineering practices** to bring a fully autonomous swarm to the real world (reciprocal drone detection, world frame alignment, networked trajectory broadcasting, on-demand time synchronization).

## Technical Approach

- Uses [[minco]], which supports spatial-temporal optimization with efficient gradient propagation.
- Penalty functions are designed to: avoid collisions, restrict dynamical infeasibility, and regularize trajectory duration.
- The planning problem is formulated as an **unconstrained optimization** solved by a custom solver in **milliseconds**.
- A decentralized asynchronous mechanism triggers each agent's local planning.

## Validation

Benchmark experiments + indoor/outdoor tests in unknown, obstacle-rich environments, including large-scale position exchange. Software to be released to the community.

## See Also
- [[minco]] — core trajectory representation
- [[trajectory-parameterization]] — comparison of parameterization methods
- [[multicopter-swarm]] — swarm use case
- [[neo-planner]] — also uses MINCO
