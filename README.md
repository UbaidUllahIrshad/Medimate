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

- Frontend routes and API calls need different handling -> NGINX serves the built app with an SPA fallback and proxies `/api/` to the backend.
- Database data must persist beyond a container or pod restart -> Compose uses a named PostgreSQL volume; Kubernetes uses a StatefulSet with a PVC template.
- EC2 deployments need to pick up changes pushed to `main` -> GitHub Actions connects over SSH, updates the checkout, and runs `docker compose up -d --build`.

## What I Learned

- Compose services can communicate by service name, so the backend uses `postgres-db` as its database host.
- Kubernetes stateful storage is declared with a StatefulSet `volumeClaimTemplates`, while Compose persistence uses a named volume.
- An SSH-based GitHub Actions deployment can rebuild containers on EC2 without a separate image-publishing step.
