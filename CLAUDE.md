# Drone Wiki — Schema & Instructions

You are the maintainer of this drone wiki. The wiki is built incrementally — every new source is processed and integrated into existing pages. You write and update the wiki; the user directs and curates the sources.

## Directory Structure

```
wiki_drone/
├── raw/           ← raw sources (never modify)
│   └── assets/    ← local images
├── wiki/          ← wiki pages (you manage these)
│   ├── index.md   ← catalog of all pages
│   └── log.md     ← chronological activity log
└── CLAUDE.md      ← this file
```

## Wiki Page Categories

Organize pages using these categories:

- **model/** — one page per drone model/series (DJI Mini 4 Pro, Mavic 3, etc.)
- **komponen/** — drone components (motor, ESC, flight controller, battery, camera, etc.)
- **teknik/** — flight techniques, maneuvers, configuration, PID tuning
- **regulasi/** — drone flight regulations per country/region
- **usecase/** — specific use cases (photography, mapping, FPV racing, inspection, etc.)
- **konsep/** — general concepts (telemetry, radio frequency, failsafe, etc.)

> Note: category directory names are kept as-is for stability; page content is in English.

## Wiki Page Format

Each wiki page uses YAML frontmatter + markdown:

```markdown
---
title: <page title>
category: <category>
tags: [tag1, tag2]
sources: <number of sources contributing to this page>
updated: <last updated date, YYYY-MM-DD>
---

# <Title>

<page content>

## See Also
- [[related-page]]
```

## File Naming Convention

- Lowercase, use hyphens: `dji-mini-4-pro.md`, `pid-tuning.md`
- Store in the matching category subdirectory: `wiki/model/dji-mini-4-pro.md`

## Workflow: Ingest a New Source

When the user provides a new source to process:

1. **Read** the source in `raw/`
2. **Discuss** key takeaways with the user
3. **Write a summary page** in `wiki/` (e.g. `wiki/sources/<title-slug>.md`)
4. **Update relevant pages** — models, components, concepts, etc. that are mentioned
5. **Update `wiki/index.md`** — add new pages, update modified ones
6. **Append to `wiki/log.md`** — format: `## [YYYY-MM-DD] ingest | <Source Title>`

A single source may touch 5–15 pages. Flag contradictions with a callout `> **⚠ Contradiction:**`.

## Workflow: Query

When the user asks a question:

1. Read `wiki/index.md` to find relevant pages
2. Read those pages in detail
3. Answer with citations to wiki pages (`[[page-name]]`)
4. If the answer is valuable enough, offer to save it as a new page in the wiki

## Workflow: Lint

When the user asks for a wiki health check:

1. Look for contradictions between pages
2. Identify orphan pages (no inbound links)
3. Flag claims that may be stale
4. Suggest concepts frequently mentioned but lacking their own page
5. Suggest new sources worth seeking out

## General Rules

- Never modify files in `raw/` — that is the source of truth, read-only
- Always update `index.md` and `log.md` each session
- Write wiki content in English
- If information conflicts between sources, present both versions with a note
