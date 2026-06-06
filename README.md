# Kubernetes Demo

A simple Node.js Express application demonstrating containerization and Kubernetes deployment with health checks and resource management.

## Features

- Express.js REST API with health and readiness endpoints
- Docker containerization with optimized Alpine image
- Docker Compose for local development
- Kubernetes deployment with 3 replicas
- Health checks (readiness and liveness probes)
- Resource requests and limits configured
- Non-root container user for security

## Prerequisites

### Local Development
- Node.js 18+ or Docker
- Docker & Docker Compose

### Kubernetes Deployment
- Kubernetes cluster (1.20+)
- `kubectl` installed and configured
- Docker registry access (or push to Docker Hub)

## Installation

### Local Development (Node.js)

```bash
npm install
npm run dev
```

The app will start on `http://localhost:3000`

### Local Development (Docker Compose)

```bash
docker-compose up
```

Access the app at `http://localhost:3000`

## API Endpoints

- `GET /` — Main endpoint returning service info
  ```json
  {
    "message": "Hello from a container!",
    "service": "hello-node",
    "pod": "pod-name",
    "time": "2026-06-06T10:00:00.000Z"
  }
  ```

- `GET /healthz` — Liveness probe endpoint
- `GET /readyz` — Readiness probe endpoint

## Kubernetes Deployment

### Prerequisites
1. Update the Docker image in `k8s/deployment.yaml` if using a different registry:
   ```yaml
   image: yourusername/kubernetes-demo-api:latest
   ```

2. Ensure you have `kubectl` configured for your cluster

### Deploy

Run the automated deployment script:
```bash
npm run deploy
# or
sh deploy.sh
```

This will:
1. Build the Docker image
2. Push to Docker Hub (update `deploy.sh` for your registry)
3. Apply Kubernetes manifests
4. Display deployed pods and services

### Manual Deployment

```bash
# Build and push image
docker build -t yourusername/kubernetes-demo-api:latest .
docker push yourusername/kubernetes-demo-api:latest

# Apply manifests
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Verify
kubectl get pods
kubectl get services
```

## Configuration

### Environment Variables
- `PORT` — Server port (default: 3000)
- `NODE_ENV` — Set to `production` in k8s deployment
- `POD_NAME` — Auto-populated from Kubernetes metadata

### Kubernetes Resources
- **Replicas:** 3
- **CPU Request:** 100m | Limit: 500m
- **Memory Request:** 512Mi | Limit: 512Mi
- **Service Type:** NodePort (change to LoadBalancer for cloud)

## Project Structure

```
.
├── index.js                    # Express application
├── package.json               # Node.js dependencies
├── Dockerfile                 # Multi-stage Docker build
├── docker-compose.yaml        # Local development setup
├── deploy.sh                  # Kubernetes deployment script
├── k8s/
│   ├── deployment.yaml        # Kubernetes deployment manifest
│   └── service.yaml           # Kubernetes service manifest
└── .gitignore                # Git ignore rules
```

## Development

### Run in watch mode
```bash
npm run dev
```

### Build for production
```bash
npm start
```

## Troubleshooting

### Pods not starting
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### Service not accessible
```bash
# Check service
kubectl get svc kubernetes-demo-api-service

# For NodePort, get the node IP and port
kubectl get nodes -o wide
```

### Docker push fails
Ensure you're logged in and update the image name in `deploy.sh` and `k8s/deployment.yaml`

## License

ISC
