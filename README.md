# wiki_drone

An **LLM-maintained knowledge base** about drone (quadrotor) trajectory & motion planning.

Instead of re-reading raw papers on every question (the usual RAG approach), this wiki is a **persistent, compounding artifact**: an LLM agent reads each source once, extracts the key ideas, and integrates them into an interlinked set of markdown pages — updating concept pages, flagging contradictions, and keeping cross-references current. The knowledge is compiled once and then kept up to date.

Based on the [LLM Wiki](llm-wiki.md) pattern.

## How It Works

- **You** curate sources (drop papers into `raw/`), ask questions, and direct the analysis.
- **The LLM** writes and maintains everything in `wiki/` — summaries, concept pages, cross-references, the index, and the log.

To add a paper: drop it into `raw/` and tell the agent *"ingest the new paper"*. It detects which file is new (by diffing `raw/` against existing source pages), reads it, creates a summary page, and updates every related page. See the ingest workflow in [CLAUDE.md](CLAUDE.md).

## Structure

```
wiki_drone/
├── raw/            ← raw source papers (PDF) — gitignored (copyrighted)
├── wiki/           ← the wiki (LLM-generated)
│   ├── sources/    ← one summary page per paper
│   ├── konsep/     ← concepts (MINCO, B-spline, ESDF, Eikonal, PINN, ...)
│   ├── teknik/     ← techniques (motion planning, trajectory optimization)
│   ├── usecase/    ← use cases (autonomous flight, swarms)
│   ├── index.md    ← catalog of all pages
│   └── log.md      ← chronological activity log
├── CLAUDE.md       ← schema & instructions for the LLM agent
└── llm-wiki.md     ← the underlying pattern this project follows
```

> **Note:** `raw/` holds copyrighted research papers and is excluded from git (see `.gitignore`). Only the LLM-generated wiki is version-controlled. Start exploring from [wiki/index.md](wiki/index.md).

## Current Contents

5 sources ingested, covering drone trajectory/motion planning:

| Source | Lab | Year | Key idea |
|---|---|---|---|
| [Fast-Planner](wiki/sources/fast-planner.md) | HKUST | 2019 | Kinodynamic search + B-spline + time adjustment |
| [Decentralized Swarm](wiki/sources/decentralized-spatial-temporal-swarm.md) | FAST Lab, ZJU | 2021 | Multi-agent MINCO, asynchronous |
| [EGO-Planner](wiki/sources/ego-planner.md) | FAST Lab, ZJU | 2020 | ESDF-free gradient-based local planner |
| [NEO-Planner](wiki/sources/neo-planner.md) | Beihang | 2025 | Neural-network-initialized MINCO optimization |
| [Active NTFields](wiki/sources/active-ntfields.md) | Purdue | 2025 | Arrival time fields via PINN / Eikonal |

A cross-cutting theme that emerged: the **"ESDF debate"** — whether to use a Euclidean Signed Distance Field for obstacle gradients (Fast-Planner, NEO-Planner), skip it (EGO-Planner), or replace it with an arrival-time field (Active NTFields). See [wiki/konsep/esdf.md](wiki/konsep/esdf.md).

## Tooling

The wiki is plain markdown — browse it on GitHub, or open the folder in [Obsidian](https://obsidian.md) to follow `[[wikilinks]]` and use the graph view.
