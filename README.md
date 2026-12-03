# MediMate

## Project Overview

MediMate is a pharmacy workflow app with a React frontend, a Node.js/Express API, and PostgreSQL. The repository includes Docker Compose for local and EC2 deployment, Kubernetes manifests and a Helm chart, plus Terraform modules for AWS networking and EC2.

**Stack:** React, Vite, Node.js, Express, PostgreSQL, Docker Compose, Kubernetes, Helm, Terraform, AWS EC2, GitHub Actions, NGINX.

## Architecture

The EC2 Compose deployment and Kubernetes/Helm workload are separate paths. GitHub Actions deploys the Compose stack to EC2; it does not deploy the Helm chart.

```mermaid
flowchart LR
  subgraph EC2["EC2 deployment via Docker Compose"]
    Browser["Browser"] --> Nginx["Frontend container<br/>NGINX"]
    Nginx -->|" /api "| Backend["Backend container<br/>Express"]
    Backend --> DB["PostgreSQL container"]
    DB --> Volume["postgres_data volume"]

    Push["Push to main"] --> Actions["GitHub Actions"]
    Actions -->|"SSH: fetch main, rebuild"| EC2Host["AWS EC2"]
    EC2Host --> Compose["Docker Compose"]
    Compose --> Nginx
    Compose --> Backend
    Compose --> DB
  end

  subgraph K8S["Kubernetes manifests / Helm"]
    Client["Client"] --> Ingress["NGINX Ingress"]
    Ingress -->|"/"| FrontendService["Frontend Service"]
    Ingress -->|"/api"| BackendService["Backend Service"]
    FrontendService --> FrontendDeployment["Frontend Deployment"]
    BackendService --> BackendDeployment["Backend Deployment"]
    BackendDeployment --> PostgresService["PostgreSQL headless Service"]
    PostgresService --> StatefulSet["PostgreSQL StatefulSet"]
    StatefulSet --> PVC["PVC<br/>1Gi claim template"]
  end
```

## How It Works

### Run locally with Docker Compose

From the repository root, build and start the frontend, backend, and PostgreSQL containers:

```bash
docker compose up --build -d
docker compose ps
```

Open the app at `http://localhost`. Stop the services with:

```bash
docker compose down
```

### Deploy to Kubernetes

Use the Helm chart from the repository root with a configured Kubernetes context:

```bash
helm upgrade --install medimate ./medimate-helm --namespace medimate --create-namespace
kubectl get pods,services,ingress,pvc --namespace medimate
```

The standalone manifests can be applied instead:

```bash
kubectl apply -f ./k8s/
```

### Provision AWS with Terraform

From the repository root, initialize and review the plan before applying. The AWS provider uses the `default` profile. Supply an existing SSH key pair at the paths passed below:

```bash
cd Terraform
terraform init
terraform validate
terraform plan -var="public_key_path=$HOME/.ssh/medimate_keypair.pub" -var="private_key_path=$HOME/.ssh/medimate_keypair"
terraform apply -var="public_key_path=$HOME/.ssh/medimate_keypair.pub" -var="private_key_path=$HOME/.ssh/medimate_keypair"
terraform output -raw medimate_server_ip
```

Terraform creates the VPC, subnet, routing, Security Group, EC2 instance, and key pair. The EC2 user-data script installs Docker, clones the repository, and starts the Compose stack.

## Challenges & Fixes

- **Out-of-memory crashes during Docker builds on `t2.micro` (1 GB RAM):** Building containers directly on a 1 GB RAM EC2 instance froze the server -> Configured a persistent 2 GB Linux swap file (`/swapfile`) on Ubuntu so Docker builds complete reliably without OOM kills.
- **Protecting SSL keys without breaking container builds:** Committing `frontend/ssl/cert.key` risked leaking private keys, while omitting the folder broke `docker compose up --build` -> Added `frontend/ssl/` to `.gitignore` and generated the OpenSSL certificate and key directly on the EC2 host.
- **Nginx config drift blocking CI/CD `git pull`:** Editing `frontend/nginx.conf` directly on EC2 caused merge conflicts when GitHub Actions pulled updates from `main` -> Synced all Nginx configuration changes through Git so automated deployments pull and rebuild cleanly.

## What I Learned

- Managing memory constraints on small cloud instances (`t2.micro`) using Linux swap space alongside multi-stage Docker builds.
- Keeping secrets and SSL private keys out of version control while still satisfying build-time file dependencies on the server.
- Structuring reusable Terraform modules (`networking` and `compute`) and automating EC2 container rebuilds via GitHub Actions on every push to `main`.