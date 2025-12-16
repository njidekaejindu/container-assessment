\# MuchTodo Container Assessment



This project containerizes the \*\*MuchTodo\*\* backend application (Golang API + MongoDB) and deploys it locally using both \*\*Docker Compose\*\* and \*\*Kubernetes with Kind\*\*.



---



\## 1. Project Structure



```text

container-assessment/

├── app/                      # Go backend code (listens on port 3000, exposes /health)

├── Dockerfile                # Multi-stage Go build, non-root user, healthcheck

├── docker-compose.yml        # Local dev stack: backend + MongoDB

├── .dockerignore             # Ignore build artifacts, git, node\_modules, etc.

├── kind-cluster.yaml         # Kind cluster config with NodePort/Ingress port mappings

├── kubernetes/

│   ├── namespace.yaml

│   ├── mongodb/

│   │   ├── mongodb-secret.yaml

│   │   ├── mongodb-configmap.yaml

│   │   ├── mongodb-pvc.yaml

│   │   ├── mongodb-deployment.yaml

│   │   └── mongodb-service.yaml

│   ├── backend/

│   │   ├── backend-secret.yaml

│   │   ├── backend-configmap.yaml

│   │   ├── backend-deployment.yaml

│   │   └── backend-service.yaml

│   └── ingress.yaml

├── scripts/

│   ├── docker-build.sh       # Build backend Docker image

│   ├── docker-run.sh         # Start docker compose stack

│   ├── k8s-deploy.sh         # Build, load image into kind, apply k8s manifests

│   └── k8s-cleanup.sh        # Delete k8s resources (and optionally cluster)

└── evidence/                 # Screenshots for assessment



