## Purpose
Short, actionable instructions for AI coding agents working on this repository so they can be productive immediately.

## Big picture
- **What:** A small FastAPI service (`src/main.py`) that exposes an agent API. The agent logic lives in `src/agent/agent_core.py`, which routes user queries to a small set of tools in `src/api/vnstock_tools.py`.
- **Design intent:** All external market-data I/O is isolated in `src/api/vnstock_tools.py` (single integration boundary) so the agent orchestration remains testable and side-effect-free.
- **Streamlit UI / alternative API:** The repo may include a `streamlit/` app (or `.streamlit/` config). The Streamlit app can expose a UI and sometimes exposes lightweight API endpoints; treat it as a separate runtime entrypoint for end-to-end demos or quick experimentation.

## Start here (read these files first)
- `src/main.py`  FastAPI entry point and response schema (look for the required `answer` field in responses).
- `src/agent/agent_core.py`  central orchestration: parse query  pick tool  synthesize JSON answer.
- `src/api/vnstock_tools.py`  wrappers for external APIs (company lookup, historical data, indicators).
- `src/config.py`  runtime configuration and where environment secrets are read.
- `prompts/`  canonical prompt templates (`prompt.json`, `prompt.txt`, `prompt.yaml`) used by tests and the agent.
- `.streamlit/` — (optional) Streamlit app folder; if present it contains the interactive UI and may host alternative API routes. Run with `streamlit run streamlit/<app_file>.py`.

## Project-specific conventions
- **Single integration boundary:** Always add or modify external API calls in `src/api/vnstock_tools.py`. Callers (agent_core) should receive structured data, not raw HTTP responses.
- **No I/O in agent_core:** `agent_core.py` should orchestrate and return structured outputs (JSON answer), avoid direct file, network, or env writes.
- **Prompts as first-class config:** Modify `prompts/prompt.yaml` when changing system/user prompt behavior  tests load these files directly.

## Common commands
- Start dev server: `uvicorn src.main:app --reload --port 8000`
- Run tests: `pytest -q`
- If adding formatting/linting: run `black` / `flake8` (not configured in repo root by default).
 - Run Streamlit UI: `streamlit run streamlit/<app_file>.py` (replace `<app_file>.py` with the app filename in the `streamlit/` folder).

## Testing and adding code
- When adding new tool logic, add a thin wrapper to `src/api/vnstock_tools.py` and a unit test under `tests/` that mocks network calls.
- Example calls you will see in tests or agent code:
  - `vnstock_tools.get_historical(ticker='SSI', start='2024-01-01', end='2024-06-30')`
  - `vnstock_tools.get_company(ticker='SSI')`
  - `vnstock_tools.compute_sma(series, window=14)`

## Secrets & config
- Environment variables and API keys: read from `src/config.py` (do not hardcode keys). Use `os.environ` in tests to inject values or patch functions that read `config`.
 
Secrets handling (important)
- Store secrets in environment variables or in files that are ignored by Git (example: `.streamlit/secrets.toml` or `./.env`).
- Keep the example files in the repo (e.g., `.streamlit/secrets.example`) and never commit the real secrets file.
- Add these patterns to `.gitignore`: `.env`, `.env.*`, `.streamlit/secrets.toml`, `secrets.toml` (a `.gitignore` is included in the repo root).

If you accidentally committed secrets:
- Remove them from the index and commit:
```powershell
git rm --cached .streamlit/secrets.toml
git commit -m "remove secrets from repo"
```
- For full history removal use a tool such as `git filter-repo` or `bfg-repo-cleaner` (requires rewriting history and force-pushing). Ask the maintainer if you need help with that.

## When making changes (guide for AI agents)
- Keep edits minimal and focused: touch `agent/` only for orchestration changes, `api/` for external integrations, and `tests/` to cover behavior.
- Add a wrapper in `vnstock_tools.py` when introducing new external calls so tests can easily monkeypatch them.
- Update `prompts/` files when system prompts or few-shot examples need revisions.

## Examples (quick snippets)
- Start server:
```powershell
uvicorn src.main:app --reload --port 8000
```
- Run tests:
```powershell
pytest -q
```

## Notes / Unknowns
- CI/linter configuration is not present in repo root  ask the maintainer if you need a specific GitHub Actions workflow or formatter settings.

If you'd like, I can make the prompts loader automatic in `agent_core.py`, add a small smoke test, or update `requirements.txt` with missing dev tools. What shall I do next?
