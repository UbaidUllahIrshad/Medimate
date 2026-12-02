# MediMate

MediMate is a full-stack pharmacy and prescription workflow application built with a React frontend, a Node.js/Express backend, and PostgreSQL. The repository includes local Docker Compose orchestration, Kubernetes manifests, a Helm chart, Terraform modules for AWS infrastructure, and a GitHub Actions workflow for deploying the Compose application to an EC2 host.

## Verified infrastructure highlights

- **Docker Compose:** `docker-compose.yml` runs separate frontend, backend, and PostgreSQL services. PostgreSQL data is stored in the `postgres_data` named volume.
- **Kubernetes:** `k8s/` contains frontend and backend Deployments and Services, a ConfigMap, a Secret, an Ingress, a Namespace, and a PostgreSQL StatefulSet with a `volumeClaimTemplates` PVC.
- **Helm:** `medimate-helm/` packages templates for the application and database workload. Settings are parameterized through `values.yaml`; the repository currently has one values file, not separate environment profiles.
- **Terraform:** `Terraform/modules/compute/` provisions an EC2 instance and key pair. `Terraform/modules/networking/` provisions a VPC, subnet, routing, and a custom Security Group.
- **EC2 deployment:** `.github/workflows/deploy.yaml` runs on pushes to `main`, connects to EC2 using GitHub Actions secrets, updates the checkout, and starts the Compose stack on the host.

## Architecture

The EC2 workflow and Kubernetes/Helm workload are separate deployment paths in this repository. The CI/CD workflow does not deploy the Kubernetes chart.

```mermaid
flowchart LR
  subgraph CICD["EC2 Compose deployment"]
    GH["GitHub push to main"] --> GHA["GitHub Actions"]
    GHA -->|"SSH using repository secrets"| EC2["AWS EC2"]
    EC2 -->|"fetch main; docker compose up --build"| COMPOSE["Docker Compose"]
    COMPOSE --> FE["Frontend container"]
    COMPOSE --> BE["Backend container"]
    COMPOSE --> PG["PostgreSQL container + named volume"]
  end

  subgraph K8S["Kubernetes manifests / Helm workload"]
    ING["Ingress"] -->|" / "| FES["Frontend Service"]
    ING -->|"/api"| BES["Backend Service"]
    FES --> FED["Frontend Deployment"]
    BES --> BED["Backend Deployment"]
    BED --> PGS["PostgreSQL headless Service"]
    PGS --> SS["PostgreSQL StatefulSet"]
    SS --> PVC["PVC from volumeClaimTemplates"]
  end
```

## Tech stack

### Cloud and DevOps

- AWS EC2, VPC, subnet, Internet Gateway, route table, and Security Group
- Terraform root configuration and `compute` / `networking` modules
- Docker, Docker Compose, and Dockerfiles
- Kubernetes manifests and Helm chart
- GitHub Actions with SSH-based EC2 deployment

### Application

- React 19 and Vite
- Node.js 20 and Express
- PostgreSQL (Compose uses PostgreSQL 16; Kubernetes/Helm use PostgreSQL 15)
- Nginx serving the built frontend and proxying `/api` requests

## Run with Docker Compose

Run these commands from the repository root in PowerShell. Docker Desktop (or a compatible Docker Engine with Compose) must be running.

```powershell
docker compose -f .\docker-compose.yml up --build -d
docker compose -f .\docker-compose.yml ps
docker compose -f .\docker-compose.yml logs -f
```

Stop the services without deleting the PostgreSQL data volume:

```powershell
docker compose -f .\docker-compose.yml down
```

The Compose file publishes the frontend on port `80`, the backend on port `5000`, and PostgreSQL on port `5432`.

## Deploy with Helm

Use a configured Kubernetes context with Helm installed. The chart templates are in `.\medimate-helm`; the command creates the `medimate` namespace if needed.

```powershell
helm upgrade --install medimate .\medimate-helm --namespace medimate --create-namespace
kubectl get pods,services,ingress,pvc --namespace medimate
```

To customize chart settings, create an environment-specific values file and pass it with `-f`; the repository currently supplies only `medimate-helm\values.yaml`.

## Provision AWS infrastructure with Terraform

Run from the repository root in PowerShell. Terraform must be installed, AWS credentials must be available through the configured `default` AWS profile, and the SSH key pair must exist at the paths supplied below. Review the plan before applying.

```powershell
Set-Location .\Terraform
terraform init
terraform validate
terraform plan -var="public_key_path=$($HOME)\.ssh\medimate_keypair.pub" -var="private_key_path=$($HOME)\.ssh\medimate_keypair"
terraform apply -var="public_key_path=$($HOME)\.ssh\medimate_keypair.pub" -var="private_key_path=$($HOME)\.ssh\medimate_keypair"
terraform output -raw medimate_server_ip
```

The root configuration uses defaults from `variables.tf` for the region and network ranges. The public/private key paths can be overridden as shown. The EC2 user-data script in `user_data.tpl` installs Docker and starts the Compose application. Although `user_data_path` is declared and passed to the compute module, that module currently reads `user_data.tpl` directly.

## Configuration reference

Examples below are placeholders or non-secret defaults intended to show configuration shape. Do not use the placeholders as production credentials. The repository currently contains credential values in Compose, Helm, Kubernetes Secret, and EC2 user-data configuration; replace them with securely managed values before deployment.

### Application and container configuration

| Name | Used by | Example / source |
|---|---|---|
| `PORT` | Backend server | `5000` in Compose; the Kubernetes and Helm backend templates configure `3000` |
| `DB_HOST` | Backend PostgreSQL connection | `postgres-db` in Compose; Kubernetes/Helm use their database Service names |
| `DB_PORT` | Backend PostgreSQL connection | `5432` |
| `DB_NAME` | Backend PostgreSQL connection | `medimate` (example) |
| `DB_USER` | Backend PostgreSQL connection | `medimate_user` (example) |
| `DB_PASSWORD` | Backend PostgreSQL connection | `<replace-with-managed-secret>` |
| `JWT_SECRET` | Backend token signing configuration | `<replace-with-long-random-secret>` |
| `FRONTEND_URL` | Backend CORS allow-origin configuration | `http://localhost:5173` is the code fallback; set the deployed frontend origin as appropriate |
| `BACKEND_HOST` | Frontend Nginx API proxy | `pern-backend:5000` is the frontend Dockerfile default; Helm templates set a release-specific backend Service address |
| `POSTGRES_USER` | PostgreSQL container | `medimate_user` (example) |
| `POSTGRES_PASSWORD` | PostgreSQL container | `<replace-with-managed-secret>` |
| `POSTGRES_DB` | PostgreSQL container | `medimate` (example) |

Compose sets database and backend values in `docker-compose.yml`; backend defaults are defined in `backend/src/config/db.js` and `backend/src/index.js`. Kubernetes and Helm source database name and credentials through their ConfigMap and Secret resources.

### Deployment and infrastructure inputs

| Name | Used by | Configuration source |
|---|---|---|
| `EC2_HOST` | GitHub Actions SSH deployment | Add as a GitHub Actions repository secret |
| `EC2_SSH_KEY` | GitHub Actions SSH deployment | Add the private key as a GitHub Actions repository secret |
| `aws_region` | Terraform AWS provider | `Terraform/variables.tf` (default: `us-east-1`) |
| `vpc_cidr`, `subnet_cidr` | Terraform networking module | `Terraform/variables.tf` |
| `public_key_path`, `private_key_path` | Terraform EC2 key pair and SSH configuration | `Terraform/variables.tf`; override with paths to your own key pair |
| `host_os`, `user_data_path` | Terraform SSH configuration and user-data inputs | `Terraform/variables.tf`; the compute module currently hardcodes the user-data file path |

The GitHub Actions workflow expects the EC2 host and SSH key secrets. Terraform's AWS provider uses the `default` profile in `Terraform/providers.tf`.
