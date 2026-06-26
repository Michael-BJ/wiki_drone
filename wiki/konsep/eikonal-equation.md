---
title: "Eikonal Equation & Arrival Time Fields"
category: konsep
tags: [motion-planning, pde, mapping]
sources: 1
updated: 2026-06-26
---

# Eikonal Equation & Arrival Time Fields

The **Eikonal equation** is a first-order nonlinear PDE that represents a robot moving from a start `q_s` to a goal `q_g` under a speed constraint `S(q)` defined over robot configurations:

```
1 / S(q_g) = || ∇_qg T(q_s, q_g) ||
```

- `T(q_s, q_g)` = the **arrival time** (shortest travel time) from start to goal.
- `S(q)` = speed function — high in free space, low near obstacles.
- The PDE's solution = the **shortest arrival time**; its gradient directly guides the shortest path (pathfinding) → no separate motion planner needed.

## How It's Solved

- **Traditional:** Fast Marching Method (FMM) via grid search in discretized space. Accurate but **does not scale** to high-dimensional C-space.
- **Neural:** NTFields, P-NTFields solve the Eikonal via a neural network ([[pinn]]) in continuous space → scales to high dimensions. But early versions require a known environment + slow offline training.

## Arrival Time Factorization

To avoid numerical issues when T rises steeply near obstacles:

```
T(q_s, q_g) = ||q_s − q_g|| / τ(q_s, q_g)
```

The NN predicts `τ`. [[active-ntfields]] introduces a **new time field factorization** that removes the need for a Laplacian term & curriculum learning (which made P-NTFields slow).

## Relevance to Drones

The arrival time field is a kind of **cost-to-go function** for navigation. An alternative to [[esdf]]: ESDF needs a separate planner to find a path, whereas an arrival time field directly yields a path from its gradient.

## See Also
- [[active-ntfields]] — primary source
- [[pinn]]
- [[esdf]] — alternative map representation
- [[motion-planning]]
