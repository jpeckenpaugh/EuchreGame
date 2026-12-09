<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# EuchreGame

A deterministic 24-card Euchre **engine** in Python, playable client-side through
Pyodide — plus an offline LLM teacher-data factory for building expert trajectories.

[![CI](https://github.com/jpeckenpaugh/EuchreGame/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/EuchreGame/actions/workflows/ci.yml)
[![Pages](https://github.com/jpeckenpaugh/EuchreGame/actions/workflows/deploy.yml/badge.svg)](https://euchre.livive.net/)

**▶ [Play in the browser](https://euchre.livive.net/)** — deal a hand, call trump,
step through tricks, flip between God View and masked seat views, and autoplay legal
moves against the real Python engine running in WebAssembly.

<p align="center">
  <a href="https://euchre.livive.net/">
    <img src="demos/latest/gallery/01-pyodide-ready-god-view.png" alt="EuchreGame browser sandbox: Pyodide engine ready, seeded match controls, God View, model asset settings, table summary, and event feed" width="100%">
  </a>
</p>
<p align="center"><sub>Pyodide-powered sandbox · <a href="https://euchre.livive.net/">Play live</a> · <a href="https://www.livive.net/p/EuchreGame/">Livive project page</a></sub></p>

## What it is

- **Deterministic Euchre engine.** Seeded 24-card deals with correct bowers, effective
  suit, upcard bidding, trick resolution, and score-to-10 match play.
- **Headless and agent-shaped.** `get_legal_moves`, `apply_move`, `to_dict`/`from_dict`,
  and `get_masked_state(viewer_seat=...)` expose clean state for policies and replay.
- **Browser sandbox, no build step.** Vanilla HTML/CSS/JS plus Pyodide runs the actual
  Python package client-side, with IndexedDB persistence and a step/autoplay table UI.
- **Optional local AI play.** Load a Gemma LiteRT asset through MediaPipe GenAI/WebGPU;
  on failure it falls back to random legal moves, and a benchmark page compares both.
- **Offline data factory.** Generate masked scenarios, collect Ollama teacher
  trajectories, validate legal moves, filter a gold dataset, and inspect runs in a
  FastAPI + SQLite dashboard.

## Quick start

Install, then run the engine test suite:

```sh
uv sync --frozen
uv run pytest -v
```

Serve the browser sandbox from the repository root and open
`http://127.0.0.1:4173/html/`:

```sh
python3 -m http.server 4173
```

Generate a small batch of masked teacher-data scenarios:

```sh
uv run python -m factory.gen_scenarios --max-scenarios 10
```

## Documentation

| Doc | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | engine goals and API shape, browser runtime, masked views, AI integration |
| [Data factory](docs/DATA_FACTORY.md) | teacher-trajectory specification, pipeline stages, hardware target |
| [Evaluation strategy](docs/EVALUATION_STRATEGY.md) | candidate scoring ideas for move legality and playing strength |
| [Local model setup](docs/LOCAL_MODEL_SETUP.md) | Gemma LiteRT asset layout, WebGPU loading, ignored model binaries |
| [Roadmap](docs/ROADMAP.md) | current foundation and remaining rule, API, and evaluation work |
| [Gemma smoke test](docs/TODO_01.md) | integration guide for replacing random moves with local model inference |
| [Sandbox notes](html/README.md) | browser surfaces, vendored runtimes, IndexedDB, local AI assets |

## Project layout

```
euchre_game/  deterministic engine: cards, bidding, tricks, scoring, serialization
html/         Pyodide browser sandbox and vendored Pyodide/MediaPipe runtimes
factory/      scenario generation, Ollama trajectories, validation, FastAPI dashboard
demos/        recorded demo and screenshot gallery
docs/         architecture, data factory, evaluation, model setup, roadmap
tests/        engine unit tests
docker/       containerized test and runtime setup
scripts/      model download, virtualenv setup, and smoke-test helpers
config/       default game and server settings
```

## License

This repository does not currently include a `LICENSE` file, so no reuse license is
granted by default. Add one before redistributing or incorporating the code elsewhere.

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/EuchreGame)](https://getaiatlas.com/projects/jpeckenpaugh/EuchreGame)
