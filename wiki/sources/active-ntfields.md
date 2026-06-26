---
title: "Active NTFields: Physics-Informed Neural Mapping and Motion Planning"
category: sources
tags: [learning-based, motion-planning, pinn, eikonal, mapping]
sources: 1
updated: 2026-06-26
---

# Physics-Informed Neural Mapping and Motion Planning in Unknown Environments (Active NTFields)

**Authors:** Yuchen Liu, Ruiqi Ni, Ahmed H. Qureshi
**Institution:** Purdue University (& NYU)
**Publication:** IEEE Transactions on Robotics (TRO), Vol. 41, 2025, pp. 2200+. DOI: 10.1109/TRO.2025.3548495
**Video:** https://youtu.be/qTPL5a6pRKk
**File:** `raw/Physics-Informed Neural Mapping and Motion.pdf`

## Summary

Introduces a new map feature called **arrival time fields** — a solution to the [[eikonal-equation]] (Eikonal equation). The gradients of this field directly guide the robot through the environment without needing computationally expensive motion-planning tools. The framework, **Active NTFields**, is physics-informed and actively explores unknown environments, mapping their arrival time field on-the-fly.

> **Note:** This paper is more general robotics (tested on a differential drive robot & a 6-DOF manipulator), not drone-specific. But the concepts of [[eikonal-equation]], [[pinn]], and motion planning are highly relevant to drone navigation.

## Problem Addressed

- Mapping & motion planning are interdependent but there's a gap: an effective map still needs expensive motion-planning tools.
- Prior neural Eikonal methods (NTFields, P-NTFields) require **known** environments + slow offline training → unsuitable for online mapping of unknown environments.
- Prior [[pinn]] approaches: complex loss landscape, requiring an expensive Laplacian term & curriculum learning.

## Key Contributions

1. **Arrival time fields** — a new map feature enabling fast motion planning and scaling to higher-dimensional C-space.
2. **Active exploration framework** — trains an NN on-the-fly from local perception to map the arrival time field of an unknown environment.
3. **Fast motion-planning method** — directly uses arrival time field gradients for pathfinding (no extra tools).
4. **Validation** in simulation & real world with a differential drive robot + 6-DOF manipulator.

## Technical Approach

- **Eikonal equation**: `1/S(q_g) = ||∇T(q_s, q_g)||` — relating the speed constraint to the arrival time T between start and goal.
- **New time field factorization** with no need for a Laplacian/curriculum learning → speeds up learning.
- Requires no expert data; the NN directly solves the Eikonal equation.
- Speed function is high in free space, low near obstacles.

## See Also
- [[eikonal-equation]] — mathematical foundation
- [[pinn]] — physics-informed neural network
- [[motion-planning]] — overview
- [[esdf]] — alternative map representation (compared against)
