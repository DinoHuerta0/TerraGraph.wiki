# CI/CD

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Pull request to `main` | Lint, tests with coverage, JavaScript tests (`test-js`) and image build without pushing |
| `cd.yml` | Merge to `main` or tag `vX.Y.Z` | Lint, tests, build, push to Docker Hub and deployment |
| `infra-up.yml` | Manual | `terraform apply` and wait until `/health` responds through the domain |
| `infra-down.yml` | Manual, typing `destroy` to confirm | `terraform destroy` |
| `terraform.yml` | Called by `infra-up` and `infra-down` (`workflow_call`) | Credentials, variables, `init`, plan and apply of the saved plan |

`infra-up` and `infra-down` call the same reusable workflow (`terraform.yml`), so the credentials, the `TF_VAR_…` variables and the `init` live in one place. Both share a `concurrency` group: if they are started one after the other, the second waits for the first. `terraform apply` finishes before the app starts, because the `user_data` is still installing k3s and running the migrations; that is why `infra-up` has a second job that polls `/health` through the domain for up to 15 minutes and leaves the URL, the IP and the SSH command in the run summary.

## Deployment

The deployment (`deploy` job in `cd.yml`) only runs on merges to `main`:

1. It connects over SSH to the instance, using its DuckDNS name.
2. It runs `kubectl set image` with the `sha-<commit>` tag and `kubectl rollout status`.
3. If the rollout does not finish within 5 minutes, `kubectl rollout undo` goes back to the previous image and the job fails. Since the rolling update uses `maxUnavailable: 0`, the app never stops responding.
4. At the end it checks `/health` through the domain.

If the infrastructure is down (port 22 does not respond), the deployment is skipped with a warning and the image stays published for the next session. The server's host key changes every time the instance is recreated, so it is read with `ssh-keyscan` on every deployment. A `vX.Y.Z` tag publishes the image with its version but does not deploy it.

The deployment uses no AWS credentials; only the infrastructure workflows need them. Port 22 is open to the internet because GitHub runners have no fixed IP, so access is protected by the key and not by the firewall.

## Docker Hub

- **Repository:** `<user>/terragraph` (public).
- **Image:** multi-stage build on `python:3.12-slim`, run as an unprivileged user. It only installs `requirements.txt`. The same image runs the migrations in the `initContainer`.
- **Files:** `docker/Dockerfile` and `docker/Dockerfile.dockerignore`, next to `docker-compose.yml`. The image is built from the repository root with `docker build -f docker/Dockerfile -t terragraph .` and listens on port 8000.
- **Tags:**
  - `sha-<commit>`: one per merge to `main`, with the full commit SHA (the same value as `github.sha`). It is the one that gets deployed, so a specific version can be restored.
  - `latest`: the latest version of `main`.
  - `X.Y.Z`: versions released with a Git tag.
- **Publishing:** in a pull request the image is only built; `cd.yml` publishes it after running the lint and the tests, reusing the jobs of `ci.yml` (`workflow_call`) instead of copying them.

## Secrets and variables

| Secret | Use | Renewed |
|---|---|---|
| `DOCKERHUB_TOKEN` | Push the image (access token with *Read & Write* permission) | No |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Terraform (`infra-up` and `infra-down`) | Every session |
| `EC2_SSH_KEY` | Private key for the SSH deployment | No |
| `DATABASE_URL` | Connection to Neon | No |
| `SENTRY_DSN` | Send errors and performance data to Sentry from production | No |
| `DUCKDNS_TOKEN` | Update the domain name | No |

`DOCKERHUB_USERNAME`, `DUCKDNS_DOMAIN` and `TF_STATE_BUCKET` are stored as repository **variables**, not secrets: they are not sensitive and, as secrets, GitHub would mask them with `***` in the logs, including the image name, the domain and the bucket. `DOCKERHUB_USERNAME` also reaches Terraform (`TF_VAR_dockerhub_username`) to build the image name in the `Deployment`.

`DATABASE_URL` and `SENTRY_DSN` reach the instance as sensitive Terraform variables (`TF_VAR_…` in the workflows, `terraform.tfvars` locally) and end up in the `terragraph` `Secret` of the `terragraph` namespace. The public SSH key is stored in the repository (`terraform/keys/terragraph.pub`), so the same key works even when the instance is recreated.

### Rotating a secret

Secrets are kept in three places. When one is rotated, update all three:

| Where | Used by |
|---|---|
| `.env` | The app on a local machine |
| `terraform/terraform.tfvars` | `terraform` run from a local machine |
| GitHub secrets | The workflows |

Then recreate the infrastructure (or update the Kubernetes `Secret` and the DuckDNS boot script by hand), because the instance stores those values on its first boot.

## Monitoring

Sentry (free Developer plan) records the API's errors and performance, separated by environment (`SENTRY_ENVIRONMENT`) and version (`SENTRY_RELEASE`, the commit SHA set by the pipeline). Sentry is only enabled when `SENTRY_DSN` exists, so the tests and CI never send events.
