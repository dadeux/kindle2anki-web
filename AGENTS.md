# AGENTS.md

<!-- Keep this file short. It is loaded every session. Delete any line the agent could infer from the code. -->

## Project
<One or two sentences: what the app does and who uses it.>

Stack: Python <version>, Flask, LiteLLM (multi-provider LLM access), <database>, <frontend approach>.
Deployed on an AlmaLinux VPS behind Nginx (<gunicorn/uwsgi/systemd service name>).

## Commands
<!-- Replace with the exact commands that work in this repo. -->
- Install: `pip install -r requirements.txt`
- Run dev server: `flask --app <module> run --debug`
- Test: `pytest -x -q`
- Lint/format: `ruff check . && ruff format .`

## Layout
<!-- Only list what is non-obvious. -->
- `app/` : Flask application package (<blueprints, models, services>)
- `app/llm/` : all LLM calls go through here (LiteLLM wrapper)
- `tests/` : pytest suite
- `docs/` : longer design notes (read on demand, not every session)

## Conventions
- Follow existing style; run the formatter before committing.
- Type hints on new functions.
- Never call a provider SDK directly; use the LiteLLM wrapper in `app/llm/`.
- Model names, API keys, and provider settings come from environment/config, never hard-coded.
- Keep route handlers thin; put logic in service modules.

## Boundaries
- Never commit secrets or `.env` files.
- Do not modify files in `<migrations/, deploy/, vendored code>` unless the task says so.
- Do not add new dependencies without saying so and explaining why.
- Do not touch the production config or deployment scripts.

## Workflow
- Work on one task at a time and stop when it is done; do not start adjacent work.
- Commit with a clear message per logical change.
- Run the tests before declaring a task finished, and report what you ran and the result.
- If the task is ambiguous or conflicts with this file, ask before guessing.
- For the current revamp, read `REVAMP.md` and work only on the change you were assigned.
