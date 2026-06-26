---
title: "Motion Planning for Drones — Overview"
category: teknik
tags: [motion-planning, overview]
sources: 5
updated: 2026-06-26
---

# Motion Planning for Drones (Overview)

The module that produces safe & smooth motion for an autonomous drone. This page is an orientation map over all the sources and concepts in this wiki.

## Two Major Paradigms

### 1. Optimization-based
Formulates planning as a constrained optimization problem (smoothness, safety, dynamics). Accurate & high-quality, but **nonconvex** (prone to local optima) and dependent on a good **initial guess**.
- Hard-constrained (e.g. minimum-snap, QP) vs Soft-constrained (gradient-based, e.g. [[b-spline]]).
- See [[trajectory-optimization]].

### 2. Learning-based
A neural network models complex nonlinear mappings & infers quickly.
- **Supervised** — needs expert trajectories. Example: [[neo-planner]] (NN provides an initial guess for optimization).
- **Physics-informed** — no expert data, solves a PDE. Example: [[active-ntfields]] via [[pinn]] + [[eikonal-equation]].

## Typical Pipeline Components

```
Perception/Mapping  →  Front-end (path search)  →  Back-end (optimization)  →  Control
   [[esdf]]            [[kinodynamic-path-searching]]   [[trajectory-optimization]]
   arrival time field                                   [[b-spline]] / [[minco]]
```

## Source Map

| Source | Focus | Keywords |
|---|---|---|
| [[fast-planner]] | Single drone, fast flight | kinodynamic + B-spline + time adjustment |
| [[ego-planner]] | Single drone, lightweight local | ESDF-free, B-spline, {p,v} pairs |
| [[decentralized-spatial-temporal-swarm]] | Decentralized swarm | multi-agent MINCO, asynchronous |
| [[neo-planner]] | Vision-based, unknown environments | NN init + MINCO |
| [[active-ntfields]] | General mapping + planning | arrival time field, PINN, Eikonal |

## Recurring Themes

- **Real-time onboard** — all emphasize fast computation with limited resources.
- **Unknown environments** — online replanning during flight.
- **Trajectory representation** determines everything → see [[trajectory-parameterization]].
- **Initial guess** is critical for nonconvex optimization → motivation for [[neo-planner]].
- **How to get obstacle gradients** is itself contested → the [[esdf]] vs ESDF-free ([[ego-planner]]) vs arrival-time-field ([[active-ntfields]]) debate.

## See Also
- [[trajectory-optimization]]
- [[trajectory-parameterization]]
- [[autonomous-flight-unknown-env]]
- [[multicopter-swarm]]
