[![Livive](docs/assets/livive-banner.png)](https://www.livive.net/)

# 🃏 EuchreGame

Deterministic 24-card Python Euchre engine running client-side in WebAssembly (Pyodide) alongside an offline LLM teacher-data factory.

[![Play Now on GitHub Pages](https://img.shields.io/badge/▶_PLAY_SANDBOX-EuchreGame-10b981?style=for-the-badge)](https://euchre.livive.net/)

## Quick Start

```bash
uv sync --frozen
uv run pytest -v
```

### Run Browser Sandbox Locally

```bash
python3 -m http.server 4173
```

Open `http://127.0.0.1:4173/html/`.

### Training Data Factory

```bash
uv run python -m factory.cli --help
```

## Documentation

- [docs/](docs/) — Architecture, local model setup, and roadmap notes
- [config/default.toml](config/default.toml) — Default game and server settings
- [docker/](docker/) — Containerized test and runtime setup

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/EuchreGame)](https://getaiatlas.com/projects/jpeckenpaugh/EuchreGame)
