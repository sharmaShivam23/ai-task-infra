# ai-task-platform-infra

GitOps infrastructure repository for the **AI Task Platform**. All Kubernetes manifests live here. The application CI/CD pipeline automatically updates image tags in this repo on every push to `main`.

## Structure

```
k8s/
├── namespace.yaml          — ai-task-platform namespace
├── backend/
│   ├── deployment.yaml     — Node.js API (2 replicas)
│   └── service.yaml        — ClusterIP
├── worker/
│   ├── deployment.yaml     — Python worker (1 replica)
│   └── service.yaml        — Headless
├── frontend/
│   ├── deployment.yaml     — nginx static (2 replicas)
│   └── service.yaml        — LoadBalancer
├── mongo/
│   ├── statefulset.yaml    — MongoDB 7.0 (5Gi PVC)
│   └── service.yaml        — Headless
└── redis/
    ├── deployment.yaml     — Redis 7.2 with AOF
    └── service.yaml        — ClusterIP
```

## Deploy Manually

```bash
# Apply namespace first
kubectl apply -f k8s/namespace.yaml

# Apply secrets (create manually — never commit secrets!)
kubectl create secret generic app-secrets \
  --from-literal=MONGO_URI='mongodb://mongo:27017/ai-task-platform' \
  --from-literal=REDIS_URL='redis://redis:6379' \
  --from-literal=JWT_SECRET='your_jwt_secret_here' \
  -n ai-task-platform

kubectl create configmap app-config \
  --from-literal=CORS_ORIGINS='https://your-domain.com' \
  -n ai-task-platform

# Apply all manifests
kubectl apply -f k8s/ -R
```

## GitOps Flow

1. Developer pushes to `main` in `ai-task-platform`
2. GitHub Actions builds Docker images → pushes to Docker Hub with commit SHA tag
3. GitHub Actions checks out **this repo** and patches image tags in `k8s/***/deployment.yaml`
4. Commit is pushed back here automatically
5. ArgoCD / Flux detects the change → reconciles the cluster

## Required GitHub Secrets (in `ai-task-platform` repo)

| Secret | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `INFRA_REPO_TOKEN` | GitHub PAT (`repo` scope) to push into this repo |
| `VITE_API_URL` | Public backend URL baked into frontend image |
