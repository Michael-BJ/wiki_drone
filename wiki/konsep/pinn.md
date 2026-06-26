---
title: "PINN — Physics-Informed Neural Network"
category: konsep
tags: [learning-based, pde, motion-planning]
sources: 1
updated: 2026-06-26
---

# PINN (Physics-Informed Neural Network)

A neural network trained to satisfy a physics equation (PDE) as part of its loss function, rather than just fitting labeled data. For motion planning, PINNs are used to directly solve the [[eikonal-equation]].

## Advantages for Motion Planning

- Finds path solutions in a **fraction of a second**.
- Requires **no expert trajectories** for training (unlike supervised neural motion planners that need data from traditional planners).
- Scales to **high-DOF** robots / high-dimensional C-space (unlike grid methods such as FMM).

## Evolution (in the context of [[active-ntfields]])

1. **NTFields** — the first PINN to directly solve the Eikonal without expert trajectories. Limited by a complex loss landscape.
2. **P-NTFields** — extends the Eikonal via a **Laplacian** term + progressive speed scheduling (curriculum learning) to guide learning. But these additions greatly increase training time → unsuitable for online mapping.
3. **Active NTFields** — a new Eikonal factorization + new architecture & loss function, **without Laplacian/curriculum** → fast learning & efficient mapping for unknown environments (online).

## Contrast with Other Learning-Based Methods

Compare with [[neo-planner]], which is also learning-based but **supervised** — it needs an expensive expert planner to produce training data. PINNs need no expert.

## See Also
- [[eikonal-equation]]
- [[active-ntfields]]
- [[neo-planner]] — supervised learning-based (contrast)
- [[motion-planning]]
