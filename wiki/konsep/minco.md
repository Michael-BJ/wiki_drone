---
title: "MINCO — Minimum Control Trajectory Representation"
category: konsep
tags: [trajectory-optimization, representation, spatial-temporal]
sources: 2
updated: 2026-06-26
---

# MINCO (Minimum Control)

**MINCO** (𝔗_MINCO) is a class of polynomial trajectory representations developed by Wang et al. [ref 24/3 in the papers], designed specifically for **spatial-temporal** trajectory optimization on integrator-chain systems.

## Core Features

- **Compactly represented** by waypoints `q` and time allocation `T`. The trajectory is defined directly by intermediate waypoints and per-segment times.
- **Decouples spatial shape from timing** — gives a direct interface to optimize shape and duration separately (decoupled temporal optimization). This is the key advantage over Bézier/B-spline.
- **Linear complexity** — conversion between the `(c, T)` and `(q, T)` representations via Banded PLU Factorization, O(M) time & space. Evaluation ~1µs per piece (minimum-jerk) on a desktop CPU.
- Allows **user-defined objective/penalty functions** with available gradients (efficient gradient propagation to MINCO parameters).

## Definition (brief)

An m-dimensional, M-piece polynomial trajectory, with degree N = 2s−1 (s = order of the integrator chain), minimizing control effort:

```
min ∫ p^(s)(t)ᵀ W p^(s)(t) dt
```

subject to initial/terminal conditions and passing through waypoints qᵢ at times tᵢ.

## Comparison with Other Methods

See the table in [[trajectory-parameterization]]. In short: MINCO has continuity "by nature", **decoupled** temporal optimization (vs coupled for polynomial/Bézier, intractable for B-spline), but **implementation difficulty: difficult**.

## Used By

- [[decentralized-spatial-temporal-swarm]] — extends MINCO to multi-agent swarm scenarios.
- [[neo-planner]] — uses MINCO as the representation predicted by a neural network.

## See Also
- [[trajectory-parameterization]]
- [[b-spline]] — alternative representation
- [[trajectory-optimization]]
