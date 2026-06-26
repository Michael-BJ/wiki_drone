---
title: "Autonomous Flight in Unknown Environments"
category: usecase
tags: [autonomous-flight, replanning, vision-based]
sources: 4
updated: 2026-06-26
---

# Autonomous Flight in Unknown Environments

A use case where a drone flies with no prior map knowledge — it must do sensing, mapping, planning, and replanning **online & in real time** while moving.

## Typical Challenges

- **High-frequency replanning** — trajectories must be regenerated quickly to avoid emergent threats; classic planners (A*, RRT) are too slow.
- **Limited onboard compute** — MAVs have small resources.
- **Latency tolerance** — the system must stay safe even when planning takes time (e.g. the robust online replanning framework in [[neo-planner]]).
- **Perception from raw sensors** — depth image / point cloud → a map ([[esdf]] / arrival time field).

## Approaches in the Sources

- **[[fast-planner]]** — fast flight in unknown environments; aggressive replanning with kinodynamic search + B-spline; tested indoors with external feedback.
- **[[ego-planner]]** — lightweight local replanning; ESDF-free, so replanning is >1 order of magnitude faster — well suited to resource-limited onboard platforms.
- **[[neo-planner]]** — vision-based, an NN-Planner generates trajectories directly from depth images; robust online replanning tolerant to latency.
- **[[active-ntfields]]** — actively explores unknown environments, mapping the arrival time field on-the-fly (more general, not drone-specific).

## See Also
- [[motion-planning]]
- [[fast-planner]]
- [[neo-planner]]
- [[multicopter-swarm]] — multi-agent variant
