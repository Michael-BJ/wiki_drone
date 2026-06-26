# Log — Drone Wiki

Chronological log of all wiki activity. Append-only — do not delete old entries.

Entry format: `## [YYYY-MM-DD] <type> | <description>`
Types: `ingest`, `query`, `lint`, `init`

---

## [2026-06-26] init | Drone wiki created

Base wiki structure created:
- Directories `raw/`, `raw/assets/`, `wiki/`
- File `CLAUDE.md` (schema)
- File `wiki/index.md` (catalog)
- File `wiki/log.md` (this log)

Wiki ready to receive its first source.

## [2026-06-26] ingest | 4 drone trajectory/motion planning papers

Ingested together (batch) from `raw/`:
- Decentralized Spatial-Temporal Trajectory Planning for Multicopter Swarms (ZJU, 2021)
- Learning to Initialize Trajectory Optimization / NEO-Planner (Beihang, 2025)
- Physics-Informed Neural Mapping and Motion Planning / Active NTFields (Purdue, IEEE TRO 2025)
- Robust and Efficient Quadrotor Trajectory Generation / Fast-Planner (HKUST, 2019)

Pages created (13 total):
- sources/: decentralized-spatial-temporal-swarm, neo-planner, active-ntfields, fast-planner
- konsep/: minco, trajectory-parameterization, b-spline, kinodynamic-path-searching, esdf, eikonal-equation, pinn
- teknik/: trajectory-optimization, motion-planning
- usecase/: autonomous-flight-unknown-env, multicopter-swarm

Note: summaries built from the first 3 pages of each paper (abstract, intro, contributions, methodology). Detailed experiments/results sections not yet fully read — can be deepened when a specific query arises. Active NTFields is general (ground robots & manipulators), included because the Eikonal/PINN concepts are relevant to drone navigation.

## [2026-06-26] edit | Translated entire wiki to English

Rewrote all 13 pages, index.md, log.md, and CLAUDE.md from Indonesian to English. Updated the CLAUDE.md language rule to "Write wiki content in English". Category directory names (konsep/, teknik/, usecase/, model/, komponen/, regulasi/) kept as-is for path stability; only content is in English.

## [2026-06-26] ingest | EGO-Planner: An ESDF-free Gradient-based Local Planner for Quadrotors

Source: Zhou, Wang, Ye, Xu, Gao (FAST Lab, ZJU), RA-L 2020. File: `raw/EGO-Planner: An ESDF-free Gradient-based Local.pdf`

New page: sources/ego-planner.md

Pages updated (cross-references + the ESDF debate):
- konsep/esdf.md — added "The ESDF Debate" section + ~70% bottleneck note (sources 2→3)
- konsep/b-spline.md — added EGO-Planner usage (sources 2→3)
- sources/fast-planner.md — added "Follow-up Work" pointing to EGO-Planner
- teknik/trajectory-optimization.md — added EGO row + obstacle-gradient note (sources 3→4)
- teknik/motion-planning.md — added EGO to source map + obstacle-gradient debate (sources 4→5)
- usecase/autonomous-flight-unknown-env.md — added EGO entry (sources 3→4)
- index.md — added EGO-Planner under Sources (total 13→14)

Key finding: EGO-Planner directly critiques ESDF (used by fast-planner & neo-planner) — building ESDF is ~70% of local-planning time and mostly redundant. Notable: same lab/author (Fei Gao, FAST Lab) as fast-planner and the swarm paper. Flagged as a contradiction/contrast in ego-planner.md and esdf.md.
