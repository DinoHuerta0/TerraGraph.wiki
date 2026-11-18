# TerraGraph

**Graph-based analyzer for Terraform plans** — final project for the CI/CD course.

TerraGraph is a web service that receives a Terraform plan in JSON format (the output of `terraform show -json plan.tfplan`), builds the directed dependency graph between its resources, and answers three questions:

- **In what order are the resources created?** Topological order of the graph, grouped into levels that can be created in parallel.
- **What breaks if I destroy this resource?** Blast radius: every resource that depends, directly or transitively, on the chosen resource.
- **Does the plan have circular dependencies?** Cycles are detected and reported.

There are no user accounts. Each uploaded plan is stored in PostgreSQL with a random identifier (UUID) and is available through its own link. The web page remembers, in the browser, the analyses that person uploaded and lists them under **My analyses**, with no login.

Analyses are stored in PostgreSQL hosted on Neon, outside AWS. This way the AWS infrastructure can be destroyed at the end of every work session without losing data or spending credits.

As a demo, TerraGraph analyzes the Terraform plan of its own infrastructure.

## Pages

| Page | Contents |
|---|---|
| [[Architecture]] | Components, class diagrams, responsibilities and design decisions |
| [[API]] | Endpoints, errors and examples |
| [[Infrastructure]] | AWS resources, Terraform, Kubernetes manifests and the work session cycle |
| [[CI/CD|CI-CD]] | Workflows, deployment, Docker Hub images, secrets and variables |
| [[Testing]] | Unit, integration and JavaScript tests |
| [[Development]] | Local environment and branching strategy |
| [[Work plan|Work-plan]] | Milestones, project board, issues and plan history |

The [README](https://github.com/DinoHuerta0/TerraGraph#readme) has the quick start. The original presentation, in Spanish, is in [`docs/presentation.md`](https://github.com/DinoHuerta0/TerraGraph/blob/main/docs/presentation.md) and [`docs/presentation.pdf`](https://github.com/DinoHuerta0/TerraGraph/blob/main/docs/presentation.pdf).

## Scope

| Included | Out of scope |
|---|---|
| Parsing the JSON of `terraform show` | Running `terraform plan` or `apply` from the service |
| Creation and destruction order | Cost estimation |
| Parallel levels | Other IaC tools (CloudFormation, Pulumi) |
| Blast radius | User accounts and authentication |
| Cycle detection | Deleting saved analyses |
| Exporting the graph to JSON, DOT and Mermaid | Comparing two plans |
| Saving analyses and opening them by link | Syncing the history between browsers |
| Plan size limit (2 MB) | HTTPS (Let's Encrypt was left out) |
| **My analyses** history in the browser | |
| Web visualization of the graph | |

## Known limitations

TerraGraph only analyzes the plan JSON, not the `.tf` files. That JSON describes each configuration argument either as a constant value or as the list of objects it references, but it does not include everything in the source code:

- **`locals`:** the JSON does not include `locals` blocks. If a resource uses `local.subnet_id` and that local points to `aws_subnet.public.id`, the parser cannot follow the reference and the dependency does not appear in the graph. References to `local.*` are ignored without raising an error.
- **`count` and `for_each` instances:** the configuration does not distinguish instances. A reference to `aws_instance.app[0]` creates dependencies to every instance of `aws_instance.app`. This is a conservative choice: an extra edge is better than a missing one.
- **Recommendation:** for a complete graph, use `locals` only for fixed values (tags, names, CIDR ranges) and reference resources directly. The project's own infrastructure follows this rule because it is used as the demo.

Covering these cases would require parsing the `.tf` files with Terraform's HCL library, which is out of scope.

Other limitations found while testing the deployed app:

- **Secrets in plans.** A plan JSON includes the values of `sensitive` variables in plain text (database URLs, tokens). TerraGraph stores the whole plan and anyone with the link can open it, so secrets must be removed before uploading a plan.
- **My analyses is per browser.** It lives in `localStorage`, so it is lost if the browser clears site data when it closes, and it does not appear in another browser or in incognito mode. The analyses are still in the database and can be opened with their link.

Possible next steps: user accounts so each person can see their analyses from any device, deleting analyses, and HTTPS.
