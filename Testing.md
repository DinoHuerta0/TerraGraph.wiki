# Testing

Tests run with pytest on every pull request. The pipeline fails if any test fails or if coverage drops below 80 %. The page's JavaScript (`HistoryStore`, blast radius, node details and theme) is tested separately with Node's built-in runner (`node --test`, `test-js` job), with no `package.json` or dependencies.

```bash
docker compose -f docker/docker-compose.yml up -d   # the integration tests need Postgres
python -m pytest -v --cov=app --cov-report=term-missing --cov-fail-under=80
node --test "tests/js/*.test.js"
```

| Module | Main cases |
|---|---|
| `/health` | Returns `200` with `{"status": "ok"}`; a route that does not exist returns `404` |
| `ResourceGraph` | Adding nodes and edges; dependencies and dependents; reversed graph; missing resource |
| `PlanParser` | Minimal plan; references between resources; explicit `depends_on`; nested modules; resources with `count`; invalid JSON; resource missing a required field; reference to a module or output that does not exist; references inside nested blocks (`ingress`, `ebs_block_device`) |
| `CycleDetector` | Graph without cycles; simple cycle; long cycle; self-reference; several cycles |
| `OrderPlanner` | Empty graph; linear chain; diamond graph; a resource waits for its slowest dependency; disconnected components; the creation order respects every dependency; the destruction order is the reverse; `CyclicGraphError` if there is a cycle or a self-reference |
| `BlastRadiusCalculator` | Leaf node (nothing affected); root node (everything affected); transitive dependencies; a cycle does not loop forever; missing resource; ranking of critical resources with ties and `top`; empty graph; negative `top` |
| `GraphExporter` | Valid JSON, DOT and Mermaid output; empty graph; resource without edges; addresses with quotes (`for_each`) |
| `GraphAnalyzer` | Full analysis of a plan; accepts text or a dict; with a cycle it reports it and leaves the order empty; invalid plan; blast radius and missing resource; export to JSON, DOT and Mermaid; unsupported format |
| `Analysis` | Saved with a UUID and a creation date; the plan comes back unchanged; unique IDs; name required; connection URL (local, `DATABASE_URL` and Neon format) |
| `AnalysisRepository` | Against real Postgres: save and get; `id` and date assigned; `None` if the id does not exist; the plan is stored as `jsonb` |
| `AnalysisService` | Save and get; the `id` is a UUID; plan larger than 2 MB rejected; missing analysis |
| Routers | `200`, `404`, `413` and `422` codes with FastAPI's `TestClient` |
| `HistoryStore` | Stored from newest to oldest; persists across instances; a repeated id is not duplicated; removing an entry; limit of 50; corrupted value in `localStorage`; `localStorage` blocked or full |
| `blast-radius.js` | URL with quoted addresses; message with 0, 1 and several affected resources; highlights the resource, the affected ones and the edges between them; dims the rest; resource with nothing affected; choosing another resource replaces the highlight; clearing the highlight. Uses Cytoscape in *headless* mode (no browser) |
| `node-details.js` | Resource data; direct dependencies and dependents, separated and sorted; root resource and resource without dependents; cycle; missing resource. Also with headless Cytoscape |
| `theme.js` | With no saved theme it uses the system one; the saved one wins; invalid value ignored; `localStorage` blocked or missing; toggling between light and dark |

- **Unit:** the graph core needs nothing external. The service is tested with an in-memory repository.
- **Integration:** the repository is tested against a Postgres container that GitHub Actions starts as a service. Each test runs inside a transaction that is rolled back, so the database stays clean.
- **Test data:** small JSON plans in `tests/fixtures/`.
- **End-to-end:** the deployed app was tested with real plans: five AWS plans (managed services), one Kubernetes (k3s) plan, and the plan of TerraGraph's own infrastructure.
