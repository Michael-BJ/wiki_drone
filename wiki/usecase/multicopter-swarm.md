---
title: "Multicopter Swarm (Aerial Swarm)"
category: usecase
tags: [swarm, multi-agent, decentralized]
sources: 1
updated: 2026-06-26
---

# Multicopter Swarm (Aerial Swarm)

Multiple drones flying together in a coordinated manner. Aerial swarm robotics offers flexibility (adaptability, scalability, maintainability) and robustness (reliability, survivability, fault-tolerance) compared to single-agent systems.

## Typical Challenges

- The **planning algorithm** is the key module that determines the efficiency & feasibility of formation flight.
- It must not only **deform the shape** of trajectories to avoid collisions, but also **adjust the time profile** (spatial-temporal) — otherwise agents meander to wait for others at narrow gaps.
- **Communication** — the system must be robust to inter-agent communication dependency.
- **Time synchronization** & world frame alignment across drones.

## Strategies

- **Decentralized** — each agent plans locally on its own (independent sensing/planning/control). More scalable & robust than centralized.
- **Asynchronous** — local planning is triggered per agent without waiting for full synchronization.
- Other alternatives: Velocity Obstacle (VO), distributed MPC, SCP — each with its own continuity/synchronization limitations.

## Primary Source

- **[[decentralized-spatial-temporal-swarm]]** — a decentralized & asynchronous framework, multi-agent [[minco]] spatial-temporal optimization, plus real-world engineering practices (reciprocal drone detection, networked trajectory broadcasting, on-demand time synchronization). Runs in real time on a desktop CPU.

## See Also
- [[decentralized-spatial-temporal-swarm]]
- [[minco]]
- [[trajectory-optimization]]
- [[autonomous-flight-unknown-env]]
