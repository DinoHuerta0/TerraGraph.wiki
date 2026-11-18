# Architecture

The code is split into three layers: the **graph core**, pure logic with no external dependencies; the **application**, which adds the API and persistence; and the **front end**, which draws the graph and keeps the history in the browser.

## Class diagram: graph core


```mermaid
classDiagram

    class Resource {
        +str address
        +str type
        +str name
        +str provider
        +str action
    }

    class ResourceGraph {
        -dict nodes
        -dict edges
        +add_resource(resource)
        +add_dependency(source, target)
        +get(address) Resource
        +dependencies_of(address) list
        +dependents_of(address) list
        +addresses() list
        +reversed() ResourceGraph
        +size() int
    }

    class PlanParser {
        +parse(plan_json) ResourceGraph
        -extract_resources(module) list
        -extract_references(resource) list
        -normalize_address(reference) str
    }

    class CycleDetector {
        +has_cycle(graph) bool
        +find_cycles(graph) list
    }

    class OrderPlanner {
        +creation_order(graph) list
        +destroy_order(graph) list
        +parallel_levels(graph) list
    }

    class BlastRadiusCalculator {
        +affected_by(graph, address) list
        +impact_score(graph, address) float
        +most_critical(graph, top) list
    }

    class GraphExporter {
        +to_json(graph) dict
        +to_dot(graph) str
        +to_mermaid(graph) str
    }

    class GraphAnalyzer {
        +analyze(plan_json) AnalysisResult
        +blast_radius(plan_json, address) list
        +export(plan_json, format) str
    }

    class AnalysisResult {
        +dict graph
        +list creation_order
        +list parallel_levels
        +list cycles
    }

    ResourceGraph "1" o-- "*" Resource
    PlanParser ..> ResourceGraph : creates
    CycleDetector ..> ResourceGraph
    OrderPlanner ..> ResourceGraph
    OrderPlanner ..> CycleDetector : validates
    BlastRadiusCalculator ..> ResourceGraph
    GraphExporter ..> ResourceGraph
    GraphAnalyzer --> PlanParser
    GraphAnalyzer --> OrderPlanner
    GraphAnalyzer --> CycleDetector
    GraphAnalyzer --> BlastRadiusCalculator
    GraphAnalyzer --> GraphExporter
    GraphAnalyzer ..> AnalysisResult : creates
```

## Class diagram: application and front end


```mermaid
classDiagram

    class Analysis {
        +UUID id
        +str name
        +dict plan_json
        +int resource_count
        +datetime created_at
    }

    class AnalysisRepository {
        +save(analysis) Analysis
        +get(id) Analysis
    }

    class AnalysisDetail {
        +UUID id
        +str name
        +datetime created_at
        +int resource_count
        +AnalysisResult result
    }

    class AnalysisService {
        +create(name, plan_json) AnalysisDetail
        +get(id) AnalysisDetail
        +blast_radius(id, address) list
        +export(id, format) str
        -validate_size(plan_json)
        -load(id) Analysis
    }

    class GraphAnalyzer {
        +analyze(plan_json) AnalysisResult
        +blast_radius(plan_json, address) list
        +export(plan_json, format) str
    }

    class HealthRouter {
        +get_health()
    }

    class AnalysisRouter {
        +post_analysis(name, plan)
        +get_analysis(id)
        +get_blast_radius(id, address)
        +get_export(id, format)
    }

    class HistoryStore {
        <<JavaScript>>
        +add(id, name, created_at)
        +list() list
        +remove(id)
        +has(id) bool
    }

    AnalysisRouter --> AnalysisService
    AnalysisService --> AnalysisRepository
    AnalysisService --> GraphAnalyzer
    AnalysisService ..> AnalysisDetail : creates
    AnalysisRepository ..> Analysis
    HistoryStore ..> AnalysisRouter : looks up by id
```

## Responsibilities

| Component | Responsibility | Algorithm |
|---|---|---|
| `Resource` | Data of a plan resource (address, type, action) | — |
| `ResourceGraph` | Directed graph; an edge A → B means "A depends on B" | Adjacency lists |
| `PlanParser` | Turns the plan JSON into a `ResourceGraph` from the references and the `depends_on` | Module traversal |
| `CycleDetector` | Finds circular dependencies | Three-color DFS |
| `OrderPlanner` | Creation order, destruction order and parallel levels | Kahn's algorithm |
| `BlastRadiusCalculator` | Resources affected when one is destroyed, and a ranking of the most critical ones | BFS on the reversed graph |
| `GraphExporter` | Serializes the graph to JSON, DOT and Mermaid | — |
| `GraphAnalyzer` | Facade of the core: orchestrates the parser and the analyzers | — |
| `AnalysisResult` | Graph, creation order, parallel levels and cycles of a plan; if there are cycles, the order is empty | — |
| `Analysis` | Model stored in PostgreSQL | — |
| `AnalysisRepository` | Database access | — |
| `AnalysisService` | Validates the plan size, stores it and recomputes the analysis when it is requested | — |
| `AnalysisDetail` | Data of a saved analysis (id, name, date) together with its recomputed `AnalysisResult` | — |
| `HealthRouter`, `AnalysisRouter` | HTTP endpoints; turn service errors into `404`, `413` and `422` | — |
| `AnalysisCreate`, `AnalysisResponse` | API input and output format (Pydantic); FastAPI validates with them and generates `/docs` | — |
| `HistoryStore` | Stores in `localStorage` the analyses this person uploaded (id, name and date, up to 50, no duplicates); if `localStorage` is blocked, the history stays empty without breaking the page | — |
| `blast-radius.js` | When a node is clicked, requests its blast radius from the API, highlights the affected resources, dims the rest and shows how many there are; clicking the background clears it | — |
| `node-details.js` | When a node is clicked, shows its address, type, name, provider and action in the side panel, together with its direct dependencies and dependents; each relation links to that resource in the graph | — |
| `theme.js` | Light and dark mode with a button in the header; remembers the choice in `localStorage` and, if there is none, uses the system theme. It loads before the page is drawn so it does not flicker | — |

## Design decisions

- **The plan is stored, not the result.** The analysis is recomputed when it is requested, so an improvement in the algorithms also applies to analyses that were already saved.
- **No authentication.** Persistence lives on the server and "identity" lives on the client. Analyses cannot be listed or deleted through the API; whoever has the link can see it, and the UUID makes it impossible to guess.
- **2 MB limit per plan.** Since anyone can upload plans without an account, the limit keeps the database from filling up.
- **Self-contained web page.** The page in `app/static/` is plain HTML, CSS and JavaScript with no build step, served by FastAPI at `/` and `/static`, so it ships in the same image. Cytoscape.js 3.34.0 is stored in `app/static/vendor/` (with its MIT license) instead of being loaded from a CDN.
- **Graph layout.** Nodes are placed by the parallel levels from the API (`preset` layout), so every arrow points down; if there are cycles, the `cose` layout is used. Nodes are colored by action and the edges of a cycle are marked in red.
