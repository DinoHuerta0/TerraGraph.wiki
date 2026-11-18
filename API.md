# API

FastAPI generates the interactive documentation (OpenAPI) at `/docs`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check for Kubernetes |
| `POST` | `/api/analyses` | Receives `{"name", "plan"}`, stores the plan and returns `201` with its `id` and its analysis |
| `GET` | `/api/analyses/{id}` | Graph, creation order, parallel levels and cycles |
| `GET` | `/api/analyses/{id}/blast-radius?address=…` | Resources affected by a resource |
| `GET` | `/api/analyses/{id}/export?format=…` | Graph as `json`, `dot` or `mermaid`, as text |
| `GET` | `/` | Web page with the graph visualization and **My analyses** |

## Errors

| Code | When |
|---|---|
| `404` | The analysis or the resource does not exist |
| `413` | The plan is larger than 2 MB |
| `422` | The plan is invalid or a parameter is missing |

The body is always `{"detail": "…"}`.

## Examples

Generate a plan from any Terraform project:

```bash
terraform plan -out=plan.tfplan          # or: terraform plan -destroy -out=plan.tfplan
terraform show -json plan.tfplan > plan.json
```

> **Warning:** the plan JSON includes the values of `sensitive` variables in plain text. Remove them before uploading the plan.

Create an analysis. The body wraps the plan with a name:

```bash
jq -n --slurpfile plan plan.json '{name: "my-plan", plan: $plan[0]}' \
  | curl -s -X POST http://localhost:8000/api/analyses \
      -H "Content-Type: application/json" -d @-
```

Blast radius of a resource. The `address` is a Terraform resource address, as it appears in `graph.nodes` or `creation_order` (for example `aws_vpc.main`), not an API path. Use `--data-urlencode`, because addresses with `count` or `for_each` contain brackets and quotes:

```bash
curl -s -G http://localhost:8000/api/analyses/<id>/blast-radius \
  --data-urlencode 'address=aws_instance.app[0]'
```

Export the graph to Mermaid:

```bash
curl -s "http://localhost:8000/api/analyses/<id>/export?format=mermaid"
```

## Web page

- `/?id=<uuid>` opens an analysis directly, so the link can be shared or bookmarked.
- **My analyses** lists the plans uploaded from that browser (not the ones opened through a shared link). **Remove** deletes the entry only from the history, not from the server. If an analysis in the history returns `404`, it is removed automatically and a notice is shown.
