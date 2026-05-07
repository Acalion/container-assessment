# MuchTodo DevOps Assessment

## Overview

This project containerizes the MuchTodo Golang backend application and deploys it using Docker, Docker Compose, Kubernetes, and Kind.

The setup includes:

- Golang backend API
- MongoDB database
- Docker multi-stage builds
- Docker Compose local development environment
- Kubernetes deployments
- Persistent storage with PVC
- ConfigMaps and Secrets
- Health checks
- Ingress configuration
- Deployment automation scripts

---

# Tech Stack

- Golang
- MongoDB
- Docker
- Docker Compose
- Kubernetes
- Kind

---

# Project Structure

```text
container-assessment/
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── README.md
├── kubernetes/
│   ├── namespace.yaml
│   ├── mongodb/
│   ├── backend/
│   └── ingress.yaml
├── scripts/
├── evidence/
└── main.go
```

---

# Prerequisites

Install:

- Docker / Colima
- kubectl
- Kind
- Go

---

# Running Locally

## Install Dependencies

```bash
go mod tidy
```

## Run Application

```bash
go run .
```

## Test Health Endpoint

```bash
curl http://localhost:8080/health
```

Expected response:

```json
{ "status": "ok" }
```

---

# Docker Setup

## Build Docker Image

```bash
docker build -t muchtodo-backend:latest .
```

## Run Docker Compose

```bash
docker compose up --build -d
```

## Verify Containers

```bash
docker ps
```

## Test Application

```bash
curl http://localhost:8080/health
```

---

# Kubernetes Setup

## Create Kind Cluster

```bash
kind create cluster --name muchtodo-cluster
```

## Verify Cluster

```bash
kubectl get nodes
```

---

# Deploy Kubernetes Resources

## Create Namespace

```bash
kubectl apply -f kubernetes/namespace.yaml
```

## Deploy MongoDB

```bash
kubectl apply -f kubernetes/mongodb/
```

## Load Docker Image into Kind

```bash
kind load docker-image muchtodo-backend:latest --name muchtodo-cluster
```

## Deploy Backend

```bash
kubectl apply -f kubernetes/backend/
```

## Deploy Ingress

```bash
kubectl apply -f kubernetes/ingress.yaml
```

---

# Verify Deployment

## Check Pods

```bash
kubectl get pods -n muchtodo
```

## Check Services

```bash
kubectl get svc -n muchtodo
```

## Check Ingress

```bash
kubectl get ingress -n muchtodo
```

---

# Access Application

## Port Forward

```bash
kubectl port-forward service/backend-service 8080:80 -n muchtodo
```

## Test Endpoint

```bash
curl http://localhost:8080/health
```

Expected response:

```json
{ "status": "ok" }
```

---

# Automation Scripts

## Build Docker Image

```bash
./scripts/docker-build.sh
```

## Run Docker Compose

```bash
./scripts/docker-run.sh
```

## Deploy Kubernetes Resources

```bash
./scripts/k8s-deploy.sh
```

## Cleanup Kubernetes Resources

```bash
./scripts/k8s-cleanup.sh
```

---

# Evidence

The `evidence/` folder contains screenshots of:

- Docker builds
- Docker Compose
- Kubernetes deployments
- Running pods
- Services
- Ingress
- Application health checks

---

# Notes

For Apple Silicon Macs, MongoDB uses:

```yaml
image: mongo:6-jammy
```

to ensure architecture compatibility.
