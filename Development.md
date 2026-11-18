# Development

## Local environment

Requirements: Python 3.12, Docker and Node.js (only for the JavaScript tests).

```bash
python -m venv .venv
source .venv/Scripts/activate        # Git Bash on Windows (Linux/macOS: source .venv/bin/activate)
pip install -r requirements-dev.txt

docker compose -f docker/docker-compose.yml up -d   # local Postgres
alembic upgrade head                                # migrations
uvicorn app.main:app --reload                       # app at http://localhost:8000

python -m pytest                                    # tests
ruff check . && ruff format --check .               # lint and format
```

- `requirements.txt` has what the app needs to run; `requirements-dev.txt` adds the development tools.
- Direct dependencies are pinned so the environment is reproducible.
- Tests run with `python -m pytest`, which adds the project root to the module search path.
- Without `DATABASE_URL`, the app uses the local Postgres from Docker Compose. To use Neon or turn on Sentry, copy `.env.example` to `.env` and load it with `set -a; source .env; set +a`. On Neon, use the direct connection (no `-pooler` in the host) with `sslmode=require`, and put the URL in single quotes in `.env`, because the `&` breaks `source` otherwise.

## Branching strategy

The project uses **GitHub Flow**: a single stable branch and short branches per issue.

```mermaid
gitGraph
    commit id: "init"
    branch feature/3-fastapi-skeleton
    commit id: "health + tests"
    checkout main
    merge feature/3-fastapi-skeleton
    branch ci-cd/4-ci-workflow
    commit id: "ruff + pytest"
    checkout main
    merge ci-cd/4-ci-workflow
    branch feature/5-resource-graph
    commit id: "graph"
    checkout main
    merge feature/5-resource-graph tag: "v0.1.0"
    branch infra/25-ec2-k3s
    commit id: "ec2 + k3s"
    checkout main
    merge infra/25-ec2-k3s tag: "v1.0.0"
```

| Rule | Details |
|---|---|
| Stable branch | `main`, always deployable and protected |
| Branch names | `<type>/<issue>-<description>`, with type `feature`, `fix`, `test`, `ci-cd`, `infra` or `docs` (for example `docs/2-wiki-presentation`) |
| Creating branches | From the issue (**Development → Create a branch**), so it stays linked |
| Integration | Only through pull requests; the lint and test checks are required |
| Merge | Squash merge, to keep one commit per issue |
| Commits | Conventional Commits (`feat:`, `fix:`, `test:`, `ci:`, `docs:`, `chore:`) |
| Versions | `vX.Y.Z` tags on `main` with semantic versioning |
| Closing issues | The PR includes `Closes #<issue>` |
| Cleanup | The branch is deleted after the merge; the record stays in the PR and the issue |
