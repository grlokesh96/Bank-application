# Banking Platform

A microservices-based banking platform built with **Go** (backend services), **React/Vite** (frontend), **PostgreSQL**, **Redis**, and **Kafka**. The repository includes Kubernetes manifests for cluster deployment and Docker Compose files for local development.

## What's inside

- **30 Go microservices + API gateway** (`services/`) sharing a common platform kit (`pkg/`)
- **React frontend** (`frontend/`) served by nginx
- **gRPC** contracts in `proto/` (Buf)
- **Data stores / messaging (self-hosted):** PostgreSQL 16, Redis 7, Kafka (KRaft)
- **Kubernetes manifests** in `k8s/` (namespaces/config, infra, services, HPA, ingress, TLS, observability)
- **CI workflow** in `.github/workflows/devsecops.yaml` (build, scan, lint, image scan, push)

### Service map (high level)

| Area | Services |
|---|---|
| Identity / access | `auth-service`, `authz-service`, `customer-service`, `profile-service`, `kyc-service`, `document-service` |
| Core banking | `account-service`, `ledger-service`, `transaction-service`, `beneficiary-service`, `payment-service`, `wallet-service` |
| Products | `loan-service`, `emi-service`, `fixed-deposit-service`, `recurring-deposit-service`, `card-service`, `investment-service`, `currency-exchange-service` |
| Risk / async / ops | `audit-service`, `fraud-service`, `notification-service`, `statement-service`, `reports-service`, `analytics-service`, `search-service`, `email-service`, `sms-service`, `support-service`, `admin-service` |
| Edge | `api-gateway`, `frontend` |

## Repository layout

```text
.
├── services/                  # Go microservices (one module per service) + api-gateway
├── pkg/                       # Shared Go platform kit (config, logging, db, kafka, auth, etc.)
├── proto/                     # Protobuf/gRPC contracts
├── frontend/                  # React + Vite SPA (nginx in container)
├── build/service.Dockerfile   # Shared Dockerfile for Go services
├── docker-compose.yaml        # Local infra only (Postgres, Redis, Kafka, Kafka UI)
├── docker-compose.services.yaml # Full local stack (infra deps + all services + frontend)
├── k8s/                       # Plain Kubernetes manifests
│   ├── namespace.yaml
│   ├── secret.example.yaml
│   ├── infra.yaml
│   ├── services/              # Per-service manifests (+ 20-services.yaml monolith)
│   ├── hpa.yaml
│   ├── ingress.yaml
│   ├── tls-clusterissuer.yaml
│   └── observability.yaml
├── docs/aws/                  # AWS/EKS deployment notes
└── .github/workflows/         # CI workflow
```

## Prerequisites

### For Docker Compose
- Docker Engine 24+ and Docker Compose v2 (`docker compose`)

### For AWS EKS
- An AWS account with permissions to create EKS/VPC/IAM/ECR (or an existing EKS cluster)
- AWS CLI v2 (`aws`)
- `kubectl`
- `eksctl` (for the quick cluster-create path) and/or Terraform >= 1.10 (repo includes `terraform/`)
- Docker (to build/push images)
- Optional: Helm (for installing Traefik/cert-manager/metrics-server/observability stack)

---

## Deploy with Docker Compose

### 1) Clone the repository

```bash
git clone <your-repo-url>
cd Bank-application
```

### 2) Start the full stack (infra + all services + frontend)

This builds and starts PostgreSQL, Redis, Kafka, Kafka UI, all backend services, the API gateway, and the frontend:

```bash
docker compose -f docker-compose.yaml -f docker-compose.services.yaml up -d --build
```

> First run takes a while because it builds images for every service.

### 3) Verify

```bash
docker compose -f docker-compose.yaml -f docker-compose.services.yaml ps
```

Check a service health endpoint (example: auth-service on host port 8101):

```bash
curl http://localhost:8101/healthz
```

### 4) Access the app

| Component | URL |
|---|---|
| Frontend (SPA) | http://localhost:3000 |
| API Gateway | http://localhost:8080 |
| Kafka UI | http://localhost:8090 |
| PostgreSQL | `localhost:5432` (db: `banking`, user: `banking`) |
| Redis | `localhost:6379` |
| Kafka (host listener) | `localhost:9092` |

Backend services are also exposed on host ports `8101`-`8130` (see `docker-compose.services.yaml`).

### 5) Useful commands

```bash
# Tail logs for all services
docker compose -f docker-compose.yaml -f docker-compose.services.yaml logs -f

# Tail logs for one service
docker compose -f docker-compose.yaml -f docker-compose.services.yaml logs -f auth-service

# Rebuild/restart a single service
docker compose -f docker-compose.yaml -f docker-compose.services.yaml up -d --build auth-service

# Stop everything
docker compose -f docker-compose.yaml -f docker-compose.services.yaml down

# Stop and remove volumes (resets Postgres/Redis/Kafka data)
docker compose -f docker-compose.yaml -f docker-compose.services.yaml down -v
```

### Infra-only mode (optional)

If you want to run services locally with Go while using containerized dependencies:

```bash
docker compose up -d
```

This starts only Postgres, Redis, Kafka, and Kafka UI. The default local connection settings are in `.env.example`.

---

## Deploy on AWS EKS

The steps below deploy the platform to an existing (or newly created) EKS cluster using the plain Kubernetes manifests in `k8s/`.

### 1) Prerequisites and AWS login

```bash
aws --version
kubectl version --client
eksctl version        # optional, if using eksctl
aws configure         # or use your preferred AWS auth method
aws sts get-caller-identity
```

### 2) Create (or select) an EKS cluster

#### Option A — Create a cluster with eksctl (quick start)

```bash
eksctl create cluster \
  --name banking-platform \
  --region us-east-1 \
  --version 1.30 \
  --nodegroup-name banking-nodes \
  --node-type t3.xlarge \
  --nodes 3 --nodes-min 2 --nodes-max 5 \
  --managed
```

#### Option B — Provision with Terraform (repo-provided)

The repo includes Terraform under `terraform/environments/dev` (VPC, EKS, ECR, S3, Route53, IAM/IRSA). Review and set variables, then:

```bash
cd terraform/environments/dev
terraform init
terraform plan
terraform apply
```

> Review `docs/aws/01-terraform-infra.md` for remote-state bootstrap and environment-specific values before applying.

### 3) Configure kubectl for the cluster

For an eksctl-created cluster (or any existing EKS cluster):

```bash
aws eks update-kubeconfig --region us-east-1 --name banking-platform
kubectl cluster-info
kubectl get nodes
```

### 4) (Recommended) Install cluster add-ons

The manifests assume/support these components:

- **Ingress controller** (Traefik) — required for `k8s/ingress.yaml` (or use NodePort without an ingress controller)
- **cert-manager** — required only if you want TLS via `k8s/tls-clusterissuer.yaml`
- **metrics-server** — required for `k8s/hpa.yaml`
- **Prometheus Operator / Grafana** — required for `k8s/observability.yaml` (ServiceMonitors/dashboards)

Install the ones you need for your environment. If you skip an add-on, skip the corresponding manifest in step 7.

### 5) Build and push images to your container registry

The Kubernetes manifests reference images in the form:

```text
docker.io/<DOCKERHUB_USERNAME>/banking-platform:<service-name>-latest
```

Build and push images to your own registry/repository, then update the image references in the manifests (or update the deployment images after apply).

Example (Docker Hub):

```bash
export REGISTRY=docker.io/<DOCKERHUB_USERNAME>/banking-platform
docker login

# build + push a single service (run from repo root)
docker build -f build/service.Dockerfile --build-arg SERVICE=auth-service -t $REGISTRY:auth-service-latest .
docker push $REGISTRY:auth-service-latest

# frontend
docker build -t $REGISTRY:frontend-latest ./frontend
docker push $REGISTRY:frontend-latest
```

Repeat for the services you want to deploy (or script over `services/*-service` + `api-gateway`).

> The CI workflow (`.github/workflows/devsecops.yaml`) can also build/scan/push images to Docker Hub when `DOCKERHUB_USERNAME` and `DOCKERHUB_PASSWORD` secrets are configured.

### 6) Create the namespace and secrets

Apply namespaces and shared config:

```bash
kubectl apply -f k8s/namespace.yaml
```

Create the application secret (do **not** commit real secrets):

```bash
kubectl -n banking create secret generic banking-platform-secrets \
  --from-literal=POSTGRES_USER=banking \
  --from-literal=POSTGRES_PASSWORD='<strong-postgres-password>' \
  --from-literal=JWT_SECRET='<strong-jwt-signing-secret>' \
  --from-literal=JWT_ISSUER=banking-platform
```

`k8s/secret.example.yaml` is a template only.

### 7) Apply manifests

Apply in order:

```bash
# 1. In-cluster datastores (Postgres, Redis, Kafka)
kubectl apply -f k8s/infra.yaml

# 2. Application workloads (choose ONE of the following)
# Option A (recommended): apply per-service manifests
find k8s/services -maxdepth 1 -type f -name '*.yaml' ! -name '20-services.yaml' -print0 | xargs -0 -n1 kubectl apply -f

# Option B: apply the monolithic services manifest
# kubectl apply -f k8s/services/20-services.yaml

# 3. Autoscaling (requires metrics-server)
kubectl apply -f k8s/hpa.yaml

# 4. Ingress (requires an ingress controller; update host in k8s/ingress.yaml)
kubectl apply -f k8s/ingress.yaml

# 5. TLS issuer (requires cert-manager; update email in k8s/tls-clusterissuer.yaml)
kubectl apply -f k8s/tls-clusterissuer.yaml

# 6. Observability resources (requires Prometheus Operator / Grafana sidecar)
kubectl apply -f k8s/observability.yaml
```

**Before applying ingress/TLS:** update `k8s/ingress.yaml` with your domain/host and TLS settings. If you do not have a domain/ingress controller, skip `ingress.yaml` and `tls-clusterissuer.yaml` and use port-forwarding or NodePort access.

### 8) Verify the deployment

```bash
kubectl get pods -n banking
kubectl get svc -n banking
kubectl get ingress -n banking
kubectl get hpa -n banking
```

Wait for pods to become ready:

```bash
kubectl -n banking rollout status deployment/api-gateway-deployment
kubectl -n banking rollout status deployment/frontend-deployment
```

### 9) Access the application

#### With Ingress
Point your DNS to the ingress load balancer and open:

- `https://<your-domain>/` — frontend
- `https://<your-domain>/api` — API gateway

#### Without Ingress (port-forward)

```bash
kubectl -n banking port-forward svc/api-gateway 8080:8080
kubectl -n banking port-forward svc/frontend 3000:8080
```

Then open:

- Frontend: http://localhost:3000
- API Gateway: http://localhost:8080

## Operations / troubleshooting

```bash
# Inspect a pod
kubectl -n banking describe pod <pod-name>
kubectl -n banking logs <pod-name>

# Check events
kubectl -n banking get events --sort-by=.metadata.creationTimestamp

# Check service endpoints
kubectl -n banking get endpoints

# Restart a deployment
kubectl -n banking rollout restart deployment/auth-service-deployment
```

## Cleanup

### Docker Compose

```bash
docker compose -f docker-compose.yaml -f docker-compose.services.yaml down -v
```

### EKS manifests

```bash
kubectl delete -f k8s/observability.yaml --ignore-not-found
kubectl delete -f k8s/tls-clusterissuer.yaml --ignore-not-found
kubectl delete -f k8s/ingress.yaml --ignore-not-found
kubectl delete -f k8s/hpa.yaml --ignore-not-found
find k8s/services -maxdepth 1 -type f -name '*.yaml' ! -name '20-services.yaml' -print0 | xargs -0 -n1 kubectl delete --ignore-not-found -f
kubectl delete -f k8s/infra.yaml --ignore-not-found
kubectl -n banking delete secret banking-platform-secrets --ignore-not-found
kubectl delete -f k8s/namespace.yaml --ignore-not-found
```

If you created the cluster with eksctl:

```bash
eksctl delete cluster --name banking-platform --region us-east-1
```

## Notes

- The in-cluster `k8s/infra.yaml` runs single-replica PostgreSQL/Redis/Kafka for development/demo use. For production, use managed data services and update `k8s/namespace.yaml` ConfigMap values accordingly.
- Before using ingress/TLS, update `k8s/ingress.yaml` with your domain/host and update `k8s/tls-clusterissuer.yaml` with your email address.
- Do not commit real secrets. Use `k8s/secret.example.yaml` as a template only.
- For more AWS-specific phase notes, see `docs/aws/`.

## License

See [LICENSE](LICENSE).
