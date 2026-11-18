# Work plan

## Calendar

The dates of each milestone are recorded in GitHub and adjusted to the pace of the class.

| Week | Milestone | Deliverable |
|---|---|---|
| 1 | M1 · Base | Repository, Wiki, board, project skeleton and minimal CI |
| 2 | M2 · Graph core | `ResourceGraph`, `PlanParser` and `CycleDetector` with tests |
| 3 | M3 · Analysis | `OrderPlanner`, `BlastRadiusCalculator`, exporter and `GraphAnalyzer` |
| 4 | M4 · Persistence and API | Postgres, migrations, repository, service and endpoints |
| 5 | M5 · Container | Dockerfile, Docker Hub and build in the pipeline |
| 6 | M6 · Infrastructure and deployment | Terraform, k3s, infrastructure workflows and continuous deployment |
| 7 | M7 · Visualization and wrap-up | Web page, local history, demo with the project's own plan and final documentation |

## GitHub Project board

- **Columns:** Backlog → To Do → In Progress → In Review → Done.
- **Fields:** Milestone, Priority (high, medium, low), Size (S, M, L), Label.
- **Labels:** `feature`, `test`, `ci-cd`, `infra`, `docs`, `bug`.
- **What goes on the board:** only issues, one card per unit of work. Pull requests are not added as cards; each one is linked to its issue under **Development** and is reached from there.
- **Automation:** every new issue is added to the board; when a PR linked with `Closes #<issue>` is opened, the issue's card moves to In Review, and when the issue is closed it moves to Done.
- **Flow per issue:**
  1. The issue is in **To Do** with a milestone, label and size.
  2. When the branch is created from the issue, the card moves to **In Progress**.
  3. When the PR is opened with `Closes #<issue>`, it moves to **In Review**.
  4. After the squash merge, the issue is closed and the card moves to **Done**.
- **Plan changes:** a discarded issue is closed as *Not planned* with a comment explaining why.

## Issues

| # | Issue | Label | Milestone | Size |
|---|---|---|---|---|
| 1 | Protect `main`; labels and issue and PR templates | `docs` | M1 | S |
| 2 | Publish the presentation in the Wiki | `docs` | M1 | S |
| 3 | FastAPI skeleton with `/health` and tests | `feature` | M1 | S |
| 4 | CI workflow with Ruff and pytest on pull requests | `ci-cd` | M1 | M |
| 5 | Implement `Resource` and `ResourceGraph` with tests | `feature` | M2 | M |
| 6 | Implement `PlanParser` for the JSON of `terraform show` | `feature` | M2 | L |
| 7 | Plan fixtures and `PlanParser` tests | `test` | M2 | M |
| 8 | Implement `CycleDetector` with tests | `feature` | M2 | M |
| 43 | Cover the missing branches of `PlanParser` in the tests | `test` | M2 | S |
| 9 | Implement `OrderPlanner` (order and parallel levels) with tests | `feature` | M3 | M |
| 10 | Implement `BlastRadiusCalculator` with tests | `feature` | M3 | M |
| 47 | Move `make_graph` and the test constants to a shared module | `test` | M3 | S |
| 11 | Implement `GraphExporter` (JSON, DOT, Mermaid) with tests | `feature` | M3 | S |
| 12 | Implement `GraphAnalyzer` as the core facade, with tests | `feature` | M3 | S |
| 13 | Docker Compose with local Postgres and the `Analysis` model | `feature` | M4 | M |
| 14 | Migrations with Alembic | `feature` | M4 | S |
| 15 | `AnalysisRepository` and integration tests with Postgres in CI | `test` | M4 | M |
| 16 | `AnalysisService`: save and get, UUID and 2 MB limit, with tests | `feature` | M4 | M |
| 17 | `AnalysisRouter`: analysis, blast radius and export endpoints | `feature` | M4 | M |
| 18 | API tests and 80 % coverage threshold | `test` | M4 | M |
| 19 | Create the database on Neon | `infra` | M4 | S |
| 58 | Error and performance monitoring with Sentry | `feature` | M4 | S |
| 20 | Multi-stage Dockerfile with an unprivileged user | `ci-cd` | M5 | S |
| 21 | Create the Docker Hub repository and the GitHub secrets | `ci-cd` | M5 | S |
| 22 | Build and push job with `latest`, `sha` and version tags | `ci-cd` | M5 | M |
| 23 | S3 bucket and remote backend for the Terraform state | `infra` | M6 | S |
| 24 | Terraform: VPC, subnet, gateway, routes and security group | `infra` | M6 | M |
| 25 | Terraform: EC2 with k3s via `user_data`, key pair and DuckDNS | `infra` | M6 | L |
| 26 | Manifests: Deployment with migrations, Service, Ingress, Secret and probes | `infra` | M6 | M |
| 27 | Manual `infra-up` and `infra-down` workflows | `ci-cd` | M6 | M |
| 28 | SSH deployment job with `kubectl set image` and rollout check | `ci-cd` | M6 | M |
| 29 | Web page: upload a plan and draw the graph with Cytoscape.js | `feature` | M7 | L |
| 30 | **My analyses** history in `localStorage` | `feature` | M7 | M |
| 31 | Highlight the blast radius when a node is selected | `feature` | M7 | M |
| 32 | Optional: HTTPS with Let's Encrypt in Traefik (*Not planned*) | `infra` | M7 | M |
| 33 | Demo: analyze the plan of the project's own infrastructure | `docs` | M7 | S |
| 34 | README, final Wiki and `v1.0.0` release | `docs` | M7 | S |

## Deliverables

- **Project presentation:** this Wiki, and the Spanish version in `docs/presentation.md` with its PDF.
- **Project plan:** GitHub Project board with the issues and the 7 milestones.

## Plan history

| Version | Date | Change |
|---|---|---|
| 1 | October 2026 | Original plan, with GitHub login and analyses per user |
| 2 | November 2026 | Authentication was removed; analyses are stored by link (UUID) with a 2 MB limit, and the history lives in the browser. The repository was reset to follow the plan from issue #1. The board only has issues; PRs are reached from their issue. Branch names are in English |
| 3 | November 2026 | The known limitations of the analysis were documented (`locals` and `count`/`for_each` instances). Issue #43 was added to test three `PlanParser` cases that had no tests: a resource missing a required field, a reference to a module or output that does not exist, and references inside nested blocks; `parser.py` reaches 100 % coverage |
| 4 | November 2026 | Issue #47 was added: the helper `make_graph` and the constants `A`–`E` were copied in `test_cycles.py`, `test_order.py` and `test_blast_radius.py`; they move to `tests/core/helpers.py` to keep them in one place. Only test code changes, not application code |
| 5 | November 2026 | Issue #58 was added: the app must have monitoring, a requirement that was not in the original plan. Sentry is used on its free plan (errors and tracing) and is integrated from M4 to record the project's evolution during development. Sentry is only enabled if `SENTRY_DSN` exists, so the tests and CI send no events |
| 6 | November 2026 | Issue #24: the security group rules are separate resources (`aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule`), as the AWS provider recommends, and the egress rule is declared because Terraform deletes the one AWS creates by default. The subnet is fixed in `us-east-1a` so the instance type of issue #25 is available |
| 7 | November 2026 | Issue #25: Terraform includes the `k8s/` manifests in the `user_data` instead of downloading them from GitHub; the `Secret` holds `DATABASE_URL` and `SENTRY_DSN`; DuckDNS is updated on every boot (cloud-init *per-boot* script); the instance uses mandatory IMDSv2 and a 20 GB gp3 disk, and depends explicitly on the route and the egress rule |
| 8 | November 2026 | Issue #26: the `k8s/` manifests are numbered so they apply in order; the `Deployment` image is built from the Terraform variable `dockerhub_username` instead of being written in the YAML; the `Secret` is still created by the `user_data` and is not stored in the repo |
| 9 | November 2026 | Issue #27: `infra-up` and `infra-down` call a reusable workflow (`terraform.yml`) so credentials and variables are not repeated; `infra-down` asks to type `destroy` to confirm; `infra-up` waits until `/health` responds through the domain. The repository variable `DUCKDNS_DOMAIN` was added |
| 10 | November 2026 | Issue #28: the deployment only runs on merges to `main` (tags publish the image without deploying it); if the rollout fails, `kubectl rollout undo` runs automatically; it is skipped with a warning if port 22 does not respond; the server's host key is read with `ssh-keyscan` because it changes every session; at the end `/health` is checked through the domain |
| 11 | November 2026 | Issue #29: the page is in `app/static/` (HTML, CSS and JavaScript with no build) and FastAPI serves it at `/` and `/static`, so it ships in the same image; an analysis opens with `/?id=<uuid>`; Cytoscape.js 3.34.0 is stored in `app/static/vendor/` (with its MIT license) instead of a CDN, so the image is self-contained, and nodes are placed by the API's parallel levels (`preset` layout) so every arrow points down; with cycles, `cose` is used. Neither needs extensions; nodes are colored by action and cycle edges are marked in red |
| 12 | November 2026 | Issue #30: `HistoryStore` is in `app/static/history.js` and is tested with `node --test` in a new CI job (`test-js`) that the build depends on. Only plans uploaded from that browser are stored, not those opened through a shared link; the history keeps up to 50 analyses. **Remove** deletes the entry only from the history, not from the server. If an analysis in the history returns `404`, it is removed and a notice is shown |
| 13 | November 2026 | Issue #31: the highlight is in `app/static/blast-radius.js` and is tested in the `test-js` job with the same Cytoscape copy from `vendor/` in *headless* mode, with no new dependencies. The chosen resource, the affected ones and the edges between them are highlighted; the rest drops to 15 % opacity. If another node is clicked before the response arrives, the previous one is ignored |
| 14 | November 2026 | Issue #32 (optional HTTPS with Let's Encrypt) was closed as *Not planned*; the app stays on HTTP |
| 15 | November 2026 | Issue #34: the Wiki is published in English across several pages (Home, Architecture, API, Infrastructure, CI/CD, Testing, Development and Work plan); `docs/presentation.md` and the PDF stay in Spanish. The README covers usage, the local environment, configuration and deployment, and documents the findings of the demo (#33): a plan holds the values of `sensitive` variables in plain text, secrets live in three places (`.env`, `terraform.tfvars` and GitHub), and **My analyses** is lost if the browser clears site data on close |
