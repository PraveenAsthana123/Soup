# Technology stack

> Derived from package.json, Dockerfile, CI workflow and migrations on 2026-12-24. Versions are the declared ranges, not what was verified at runtime.

## Runtime

| Item | Value |
|---|---|
| Language | TypeScript/JavaScript |
| Framework | Next.js ? |
| Node | NOT DOCUMENTED |
| Container base | nvidia/cuda:12.1.0-runtime-ubuntu22.04 |
| Database | none detected |
| Schema | 0 tables in migrations |
| Local AI | Ollama (referenced in code) |
| Styling | native CSS |
| Default port | NOT DOCUMENTED |
| Last audit build | NOT RUN (no package.json) |

## Dependencies

| Package | Declared version | Role |
|---|---|---|

## CI steps found

1. `pip install ruff`
1. `ruff check src/soup_cli/ tests/`
1. `` blocks.`
1. `|`
1. `pip install mypy`
1. `|`
1. `pip install -e ".[mlx]" pytest`
1. `|`
1. `pytest -o addopts= -m smoke -k mlx_sft_smoke -q tests/test_smoke_train.py`
1. `echo "HF_HOME=$RUNNER_TEMP/hf-cache" >> "$GITHUB_ENV"`
1. `pip install -e ".[dev]"`
1. `|`

## Tables (from migrations)

none
