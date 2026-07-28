# GitOps Application Deployment using ArgoCD on GKE

## Project Overview

This project demonstrates a **GitOps Continuous Deployment (CD)** pipeline using **ArgoCD** on **Google Kubernetes Engine (GKE)**.

Instead of manually deploying Kubernetes resources, ArgoCD continuously monitors a GitHub repository and automatically synchronizes the Kubernetes cluster whenever changes are committed.

---

# Architecture

![Architecture](Architecture.png)

---

# Project Workflow

```text
Developer
      │
      │ Git Push
      ▼
GitHub Repository
      │
      ▼
ArgoCD
      │
      ▼
Kubernetes Manifests
      │
      ▼
Google Kubernetes Engine (GKE)
      │
      ▼
Deployment
      │
      ▼
ReplicaSet
      │
      ▼
Pods
      │
      ▼
Service
      │
      ▼
Application
```

---

# Technologies Used

- Google Kubernetes Engine (GKE)
- Kubernetes
- ArgoCD
- GitHub
- Git
- Docker
- kubectl
- YAML

---

# Project Structure

```text
.
├── Deployment.yml
├── Architecture.png
├── Project_3.4_GitOps_ArgoCD_GKE_Step_by_Step_Guide.md
├── screenshots/
└── README.md
```

---

# Deployment Steps

## 1. Create GKE Cluster

Create a Google Kubernetes Engine cluster.

---

## 2. Install ArgoCD

Create the ArgoCD namespace.

```bash
kubectl create namespace argocd
```

Install ArgoCD.

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

---

## 3. Create Git Repository

Store Kubernetes YAML manifests in GitHub.

---

## 4. Configure ArgoCD

Create an ArgoCD Application that points to the GitHub repository.

---

## 5. Synchronize Application

ArgoCD automatically detects Git commits and synchronizes the cluster.

---

## 6. Verify Deployment

```bash
kubectl get deployment

kubectl get pods

kubectl get svc
```

---

# Expected Outcome

- ArgoCD successfully installed
- GitHub repository connected
- Kubernetes manifests synchronized
- Automatic deployment using GitOps
- Running application on GKE

---

# Screenshots

Screenshots are available inside the **screenshots** folder.

---

# Repository

This repository demonstrates a complete GitOps deployment pipeline using ArgoCD on Google Kubernetes Engine.

---

# Author

**Ravi Teja**

DevOps Engineer

AWS • Docker • Kubernetes • Terraform • GitHub Actions • ArgoCD