# Index — Drone Wiki

Catalog of all wiki pages. Updated on every ingest or page change.

## Drone Models
<!-- one page per drone model/series -->

_(no pages yet)_

## Components
<!-- hardware components: motor, ESC, flight controller, battery, camera, etc. -->

_(no pages yet)_

## Flight Techniques
- [motion-planning](teknik/motion-planning.md) — drone motion-planning overview; orientation map for the whole wiki
- [trajectory-optimization](teknik/trajectory-optimization.md) — spatial-temporal trajectory optimization (formulation, costs, solvers)

## Regulations
<!-- drone flight regulations per country/region -->

_(no pages yet)_

## Use Cases
- [autonomous-flight-unknown-env](usecase/autonomous-flight-unknown-env.md) — autonomous flight & online replanning in unknown environments
- [multicopter-swarm](usecase/multicopter-swarm.md) — decentralized aerial swarms

## Concepts
- [minco](konsep/minco.md) — MINCO (minimum control) trajectory representation, decoupled temporal optimization
- [trajectory-parameterization](konsep/trajectory-parameterization.md) — comparison of Polynomial/Bézier/B-Spline/MINCO
- [b-spline](konsep/b-spline.md) — B-spline representation + convex hull property
- [kinodynamic-path-searching](konsep/kinodynamic-path-searching.md) — front-end path search respecting dynamics
- [esdf](konsep/esdf.md) — (Euclidean) Signed Distance Field for obstacle avoidance
- [eikonal-equation](konsep/eikonal-equation.md) — Eikonal equation & arrival time fields
- [pinn](konsep/pinn.md) — physics-informed neural network for motion planning

## Sources
- [decentralized-spatial-temporal-swarm](sources/decentralized-spatial-temporal-swarm.md) — Zhou et al., ZJU 2021 — decentralized swarm planning using MINCO
- [neo-planner](sources/neo-planner.md) — Chen et al., Beihang 2025 — NN init for MINCO optimization (vision-based)
- [active-ntfields](sources/active-ntfields.md) — Liu et al., Purdue/IEEE TRO 2025 — arrival time fields via PINN/Eikonal
- [fast-planner](sources/fast-planner.md) — Zhou et al., HKUST 2019 — kinodynamic search + B-spline + time adjustment
- [ego-planner](sources/ego-planner.md) — Zhou et al., ZJU 2020 — ESDF-free gradient-based local planner (B-spline + {p,v} pairs)

---
_Total pages: 14 (5 sources, 7 concepts, 2 techniques, 2 use cases) | Last updated: 2026-06-26_
