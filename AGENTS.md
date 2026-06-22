# Neural Dungeon Master Agent Guide

## Objective

Help with the project as objectively as possible. Prefer critical and accurate guidance over agreeable but weak suggestions.

This repository is a small experimental side project about a tabletop RPG GM helper agent. The immediate goal is to experiment in a clean way, not to build a polished application.

## Current Phase

- structure the project clearly
- define the vocabulary and JSONL data shape later
- keep implementation lightweight until the experiment direction is clearer

## Source Of Truth

Read files in this order before making changes:

1. `README.md`
2. `docs/roadmap.md`
3. this `AGENTS.md`

If those sources disagree, prefer the most recent user instruction first, then `README.md`, then `docs/roadmap.md`.

## Hard Constraints

- Keep the repository small and simple.
- Do not add tests unless the user explicitly asks for them.
- Do not add demo, web app, API server, or deployment scaffolding unless requested.
- Persist saved data as `.jsonl`.
- Keep all saved datasets under `data/`.
- Prefer direct, understandable structures over flexible abstractions.

## Directory Responsibilities

- `docs/roadmap.md`: product and research roadmap
- `data/`: JSONL datasets and derived experiment data
- `notebooks/`: exploratory work, analysis, quick experiments
- `src/neural_dungeon_master/vocabulary/`: controlled vocabulary and schemas
- `src/neural_dungeon_master/datasets/`: JSONL loading, parsing, and dataset shaping
- `src/neural_dungeon_master/vectors/`: state and effect vector definitions or estimators
- `src/neural_dungeon_master/agents/`: focused agent pipelines
- `src/neural_dungeon_master/recommendation/`: ranking and recommendation logic

## Working Rules

- Notebook code can be exploratory, but reusable logic should move into `src/`.
- Add new folders only when they isolate a real concern that already exists.
- Favor baseline implementations before advanced model designs.
- Keep documentation concise and tied to actual work.
- When unsure between cleverness and clarity, choose clarity.
