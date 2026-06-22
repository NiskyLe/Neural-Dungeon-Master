# Neural Dungeon Master

Neural Dungeon Master is a small experimental Python project for studying GM helper agents for tabletop role-playing games.

The current repository is intentionally minimal. It is set up for structured experimentation, not for demos or production delivery.

## Current Focus

- define a controlled vocabulary for game situations and GM actions
- store experiment data as JSONL under `data/`
- explore vector estimation, effect prediction, and action recommendation
- keep reusable code isolated from exploratory notebook work

## Project Map

- `AGENTS.md`: working rules and structure guidance for future agents
- `docs/roadmap.md`: detailed roadmap and milestones
- `data/`: persisted JSONL data when datasets are created
- `notebooks/`: exploratory analysis and experiments
- `src/neural_dungeon_master/`: reusable Python package code

## Setup

```bash
pip install -e .
```

## Status

The repository currently contains structure and documentation only. Implementation work starts from the roadmap in `docs/roadmap.md`.
