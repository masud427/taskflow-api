# TaskFlow API

A Python Flask application deployed on Kubernetes using Docker, GitHub Actions and ArgoCD.

## Project repositories

This project uses two separate repositories:

- **Application source code:** [taskflow-api](https://github.com/masud427/taskflow-api)
- **Kubernetes deployment configuration:** [taskflow-gitops](https://github.com/masud427/taskflow-gitops)

## Architecture

Developer → GitHub Actions → Docker Image → GitOps Repository → ArgoCD → Kubernetes

## Technologies

Python, Flask, Docker, GitHub Actions, Kubernetes, Minikube and ArgoCD.
