# Stride

A door-to-door London journey planner timed at your own walking speed. Tell it where you're going and how fast you walk, and it shows which trains you can actually catch, using live TfL arrivals.

| Search | Journeys |
|---|---|
| <img src="docs/screenshots/search.jpg" width="360" alt="Place type-ahead suggesting King's Cross station"> | <img src="docs/screenshots/journeys.jpg" width="360" alt="Journey options from King's Cross to Oxford Circus, with a Risky badge on a tight connection"> |

## What's in the repo

| Part | What |
|---|---|
| [`packages/tfl-sdk`](packages/tfl-sdk) | Typed Python client for the TfL Unified API |
| [`packages/tfl-walk`](packages/tfl-walk) | Walk-or-wait planning on top of the SDK |
| [`apps/api`](apps) | FastAPI layer over `tfl-walk` |
| [`apps/web`](apps) | Phone-first web app (Vite + React + TypeScript) |
| [`examples/cli.py`](examples/cli.py) | Command-line demo |

## Run it

Needs [uv](https://docs.astral.sh/uv/), Node and [just](https://just.systems).

```bash
just install   # Python and frontend dependencies
just dev       # API on :8000, web on :5173
```

Open http://localhost:5173. Optional keys: `TFL_APP_KEY` (higher rate limit) and `GOOGLE_MAPS_API_KEY` (place search beyond stations). See [apps/README.md](apps/README.md) for endpoints and settings.

## Develop

- `just test` runs the Python and frontend tests.
- `just lint` runs ruff, mypy and tsc.
- `just` lists every recipe.

> Unofficial. Not affiliated with or endorsed by Transport for London.
