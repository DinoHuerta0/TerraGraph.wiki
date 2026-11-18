# Infrastructure

## Infrastructure diagram

```mermaid
flowchart LR
    user([User])
    gha([GitHub Actions])

    subgraph aws[AWS us-east-1]
        s3[(S3 bucket<br/>Terraform state)]
        subgraph vpc[VPC 10.0.0.0/16]
            igw[Internet Gateway<br/>public Route Table]
            subgraph subnet[Public subnet 10.0.1.0/24]
                sg[Security Group<br/>ports 80 and 22]
                ec2[EC2 t3.small · Ubuntu 24.04<br/>k3s installed by user_data]
            end
        end
    end

    subgraph ext[External services]
        dns[DuckDNS<br/>domain name]
        neon[(Neon<br/>PostgreSQL)]
        hub[(Docker Hub)]
    end

    user -- HTTP 80 --> igw --> sg --> ec2
    gha -- terraform apply / destroy --> s3
    gha -- deploy over SSH 22 --> igw
    ec2 -- updates its IP on boot --> dns
    ec2 -- SQL over TLS --> neon
    ec2 -- docker pull --> hub
```

Users reach the app through the DuckDNS name, which points to the instance's public IP. Terraform, run from GitHub Actions, creates and destroys everything inside the VPC.

## Terraform resources

| Resource | Type | Purpose |
|---|---|---|
| Network | `aws_vpc` | Isolated network for the project |
| Subnet | `aws_subnet` | Public subnet for the instance, fixed in `us-east-1a` |
| Internet access | `aws_internet_gateway` | Access to and from the internet |
| Routes | `aws_route_table`, `aws_route_table_association` | Default route to the gateway |
| Firewall | `aws_security_group`, `aws_vpc_security_group_ingress_rule`, `aws_vpc_security_group_egress_rule` | Inbound port 80 for the app and 22 for the deployment; all outbound traffic. Each rule is its own resource |
| Key | `aws_key_pair` | Public key for the pipeline's SSH access |
| Server | `aws_instance` | EC2 with k3s installed by `user_data` |
| State | `s3` backend | Stores the state so the pipeline can apply and destroy; locking uses a file in the same bucket (`use_lockfile`), with no DynamoDB |

The instance's `user_data` (`terraform/user_data.sh.tftpl`) installs k3s, registers the IP in DuckDNS, creates the Kubernetes `Secret` and applies the repository's manifests. Terraform reads the `.yaml` files in `k8s/` and includes them in the `user_data`, so the instance applies the same version that `terraform apply` ran with. The DuckDNS update runs again on every boot (a cloud-init *per-boot* script), in case the lab stops the instance and starts it again with another IP. The instance uses mandatory IMDSv2 and a 20 GB gp3 disk, and it is created after the internet route and the egress rule (`depends_on`), because without them the `user_data` could not download k3s. Since the `user_data` only runs on the first boot, `user_data_replace_on_change = true` replaces the instance when it changes.

## Resources outside Terraform

| Resource | Where | Lifetime |
|---|---|---|
| Terraform state bucket | AWS | Permanent; created only once |
| PostgreSQL database | Neon | Permanent |
| Subdomain | DuckDNS | Permanent |
| Image repository | Docker Hub | Permanent |

Everything that costs credits (VPC and EC2) is created and destroyed on each session. The permanent resources are free or have a minimal cost.

The state bucket is created only once with `terraform/bootstrap/create-state-bucket.sh` (AWS CLI), with versioning and public access blocked. It is named `terragraph-tfstate-<account ID>` because bucket names are unique across all of AWS. The name is not written in the code: it is passed with `terraform init -backend-config="bucket=…"` and, in the workflows, it comes from the repository variable `TF_STATE_BUCKET`. The bucket is kept outside Terraform on purpose: otherwise its state would live inside the resource it manages, and a `terraform destroy` would delete it along with the infrastructure.

## Work session cycle

1. Start the AWS lab and copy the temporary credentials to the GitHub secrets.
2. Run the **infra-up** workflow: `terraform apply` creates the network and the instance, and the app comes back with the data from the previous session.
3. Work as usual: each merge to `main` deploys the new version.
4. Run the **infra-down** workflow: `terraform destroy` removes everything that consumes credits.

Terraform can also run from a local machine. In that case it reads the variables from `terraform/terraform.tfvars` (a copy of `terraform.tfvars.example`, ignored by Git) instead of the GitHub secrets.

## Deployment diagram

```mermaid
flowchart TB
    dev([Developer])

    subgraph github[GitHub]
        repo[Repository]
        subgraph actions[GitHub Actions]
            lint[Lint<br/>Ruff]
            test[Tests<br/>pytest, coverage ≥ 80 %<br/>node --test]
            build[Image build<br/>Docker]
            deploy[Deploy<br/>kubectl over SSH]
        end
    end

    hub[(Docker Hub<br/>user/terragraph)]
    neon[(Neon<br/>PostgreSQL)]
    user([User])

    subgraph ec2[EC2 · k3s]
        ing[Traefik Ingress<br/>port 80]
        subgraph ns[Namespace terragraph]
            svc[Service ClusterIP]
            sec[Secret<br/>DATABASE_URL, SENTRY_DSN]
            subgraph dep[Deployment · 2 replicas]
                init[initContainer<br/>Alembic migrations]
                pod1[terragraph pod]
                pod2[terragraph pod]
            end
        end
    end

    dev -- push / PR --> repo
    repo --> lint --> test --> build
    build -- docker push --> hub
    build --> deploy
    deploy -- kubectl set image --> dep
    hub -- docker pull --> dep
    user -- HTTP --> ing --> svc
    svc --> pod1
    svc --> pod2
    sec -.-> dep
    dep -- SQL over TLS --> neon
```

The pods store nothing on disk: the analyses are in Neon and each person's history lives in their browser. That is why the two replicas are interchangeable and the rolling update loses no information.

## Kubernetes manifests

The manifests are in `k8s/`, numbered so that `kubectl apply -f k8s/` creates the namespace first:

| File | Resource | Details |
|---|---|---|
| `00-namespace.yaml` | `Namespace` | `terragraph` |
| `01-deployment.yaml` | `Deployment` | 2 replicas; rolling update with `maxSurge: 1` and `maxUnavailable: 0`; `initContainer` with `alembic upgrade head`; readiness and liveness probes on `/health`; unprivileged user `10001`; `DATABASE_URL` and `SENTRY_DSN` from the `Secret` |
| `02-service.yaml` | `Service` | `ClusterIP`, port 80 to port 8000 of the pods |
| `03-ingress.yaml` | `Ingress` | Traefik on port 80, with no `host`: it answers on the domain and on the IP |

The `Secret` is not in the repository: the `user_data` creates it from Terraform's sensitive variables, only on the first boot. After rotating `DATABASE_URL` or `SENTRY_DSN`, recreate the instance (or update the `Secret` by hand) so new pods use the new values. The image is not written in the manifests either: Terraform reads them as templates and sets `<user>/terragraph:latest` from the `dockerhub_username` variable; the deployment later changes it to `sha-<commit>`.
