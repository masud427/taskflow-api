# TaskFlow – Automated CI/CD & GitOps Deployment with Kubernetes

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-REST_API-black?logo=flask)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?logo=argo)

## Project Overview

TaskFlow is a Flask-based REST API deployed using an automated CI/CD and GitOps workflow.

The project demonstrates how to automate application testing, Docker image building, image publishing, Kubernetes configuration updates and application deployment.

GitHub Actions handles CI/CD automation, GitHub Container Registry (GHCR) stores Docker images, and ArgoCD continuously monitors the GitOps repository and synchronizes the desired state with Kubernetes.

The application runs on a local Kubernetes cluster using Minikube.

## Architecture

```mermaid
flowchart TD
    A["Developer"] -->|"Push application code"| B["GitHub: taskflow-api"]
    B --> C["GitHub Actions"]
    C --> D["Python dependency installation and syntax check"]
    D --> E["Docker image build"]
    E --> F["GitHub Container Registry (GHCR)"]
    E --> G["Update image SHA"]
    G --> H["GitHub: taskflow-gitops"]
    H --> I["ArgoCD"]
    I -->|"Automatic synchronization"| J["Kubernetes / Minikube"]
    F -->|"Pull new image"| J
    J --> K["TaskFlow Flask API"]
    K --> L["API response"]
```

### Deployment Workflow

1. Developer pushes new application code to the `taskflow-api` repository.
2. GitHub Actions starts the CI/CD workflow.
3. Python dependencies are installed and Python syntax is checked.
4. Docker builds the application image.
5. The image is published to GHCR with `latest` and commit SHA tags.
6. GitHub Actions checks out the separate `taskflow-gitops` repository.
7. The Kubernetes Deployment manifest is automatically updated with the new image SHA.
8. ArgoCD detects the Git change and synchronizes Kubernetes.
9. Kubernetes pulls the new image and deploys the updated application.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.12 | Application development |
| Flask | REST API |
| Docker | Containerization |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Docker image storage |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| ArgoCD | GitOps continuous delivery |
| WSL Ubuntu | Development environment |

## Repository Structure

This project uses two separate GitHub repositories.

### 1. Application Repository

**Repository:** [taskflow-api](https://github.com/masud427/taskflow-api)

```text
taskflow-api/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .gitignore
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── README.md
```

### 2. GitOps Repository

**Repository:** [taskflow-gitops](https://github.com/masud427/taskflow-gitops)

```text
taskflow-gitops/
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── taskflow-application.yaml
│
└── README.md
```

## CI/CD Pipeline

### Continuous Integration

GitHub Actions automatically performs the following checks:

- Checks out the application source code.
- Sets up Python 3.12.
- Installs project dependencies.
- Checks Python syntax.
- Builds the Docker image.

### Continuous Delivery

After a successful push to the main branch:

- Authenticates with GHCR using GitHub's built-in token.
- Builds and publishes the Docker image.
- Generates image tags using the Git commit SHA.
- Checks out the GitOps repository using a GitHub Personal Access Token stored as a repository secret.
- Updates the Kubernetes Deployment manifest.
- Commits and pushes the updated manifest.

### GitOps with ArgoCD

ArgoCD monitors the GitOps repository.

The application is configured with automated synchronization and self-healing.

When the desired configuration changes in Git, ArgoCD reconciles the Kubernetes cluster with that configuration.

## Kubernetes Deployment

The application is deployed in the `taskflow` namespace.

| Configuration | Value |
|---|---|
| Namespace | taskflow |
| Deployment | taskflow |
| Service | taskflow-service |
| Replicas | 3 |
| Container port | 5000 |
| Service type | ClusterIP |
| Image registry | GHCR |
| Image tagging | Git commit SHA |

## Running the Project Locally

### Prerequisites

- Windows 11 or Linux
- WSL2 with Ubuntu (for Windows users)
- Docker Desktop
- Git
- kubectl
- Minikube

### 1. Clone the application repository

```bash
git clone https://github.com/masud427/taskflow-api.git
cd taskflow-api
```

### 2. Build the Docker image

```bash
docker build -t taskflow-api:test .
```

### 3. Start Minikube

```bash
minikube start
```

### 4. Check the Kubernetes cluster

```bash
kubectl get nodes
```

### 5. Install ArgoCD

Follow the official installation instructions:

https://argo-cd.readthedocs.io/en/stable/getting_started/

### 6. Deploy the ArgoCD Application

Clone the GitOps repository:

```bash
git clone https://github.com/masud427/taskflow-gitops.git
cd taskflow-gitops
```

Apply the ArgoCD Application manifest:

```bash
kubectl apply -f taskflow-application.yaml
```

### 7. Verify deployment

```bash
kubectl get application taskflow -n argocd
kubectl get pods -n taskflow
kubectl get deployment -n taskflow
kubectl get services -n taskflow
```

### 8. Access the API

Forward the Kubernetes Service port:

```bash
kubectl port-forward svc/taskflow-service 5000:5000 -n taskflow
```

In another terminal:

```bash
curl http://localhost:5000/
```

Expected response:

```json
{
  "message": "Welcome to TaskFlow API - Version 2"
}
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/tasks` | Retrieve all tasks |
| POST | `/tasks` | Create a task |
| PUT | `/tasks/<task_id>` | Update task status |
| DELETE | `/tasks/<task_id>` | Delete a task |

Example request to create a task:

```bash
curl -X POST http://localhost:5000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Kubernetes"}'
```

## GitOps Configuration

The GitOps repository contains the Kubernetes Deployment and Service manifests.

The Deployment uses an immutable image tag based on the Git commit SHA.

This makes it easier to identify which application version is deployed and supports controlled rollbacks.

ArgoCD is configured with:

- Automatic synchronization
- Self-healing
- Git-based desired state management

## Testing and Validation

The complete automated workflow was tested by changing the Flask application's welcome message and pushing the updated code.

The following results were verified:

- GitHub Actions workflow completed successfully.
- Docker image was published to GHCR.
- GitOps Deployment manifest was updated with the new SHA.
- ArgoCD reported `Synced` and `Healthy`.
- Kubernetes Deployment reached 3/3 available replicas.
- The API returned the updated Version 2 welcome message.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Kubernetes connection refused | Start Minikube using `minikube start` |
| ArgoCD UI unavailable | Restart the port-forward command |
| Service not found | Check the correct Service name with `kubectl get svc -n taskflow` |
| Image pull problems | Verify GHCR image visibility and image tag |
| GitOps update fails | Check the `GITOPS_TOKEN` repository secret and permissions |
| ArgoCD not synchronizing | Inspect application status and sync events |

## Future Improvements

Potential improvements include:

- Prometheus and Grafana monitoring
- Kubernetes resource requests and limits
- Liveness and readiness probes
- Kubernetes Secrets and ConfigMaps
- Automated rollback testing
- Production deployment on a cloud Kubernetes service
- Automated security and vulnerability scanning

## Key Learning Outcomes

Through this project, I gained practical experience with:

- Building and containerizing a Flask application.
- Creating CI/CD pipelines with GitHub Actions.
- Publishing Docker images to GHCR.
- Automating Kubernetes manifest updates.
- Implementing GitOps using ArgoCD.
- Deploying and managing applications on Kubernetes.
- Understanding declarative configuration and self-healing.

## Author

**Masud**

GitHub: [@masud427](https://github.com/masud427)

**Project repositories:**

- [TaskFlow Application](https://github.com/masud427/taskflow-api)
- [TaskFlow GitOps](https://github.com/masud427/taskflow-gitops)

