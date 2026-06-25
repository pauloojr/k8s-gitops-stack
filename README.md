# Kubernetes GitOps Stack with ArgoCD

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.33-blue)
![ArgoCD](https://img.shields.io/badge/ArgoCD-v3.4-green)
![GitOps](https://img.shields.io/badge/GitOps-Enabled-orange)
![Helm](https://img.shields.io/badge/Helm-v3-blueviolet)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

This project demonstrates a complete GitOps workflow using **ArgoCD** and **Kubernetes**.

The application is fully managed from a Git repository. Whenever manifests are updated and pushed to GitHub, ArgoCD automatically synchronizes the cluster, ensuring that the desired state matches the repository.

This project was built on a local Kubernetes cluster using **kind**, but the same workflow can be applied to any Kubernetes environment.

---

## Architecture

```
GitHub Repository
        │
        ▼
     ArgoCD
        │
        ▼
 Kubernetes Cluster
        │
        ▼
 Namespace
        │
        ▼
 Deployment
        │
        ▼
 ReplicaSet
        │
        ▼
      Pod
        │
        ▼
    Service
        │
        ▼
   NGINX Application
```

---

## Technologies

- Kubernetes
- ArgoCD
- Helm
- GitOps
- kind
- kubectl
- NGINX

---

## Project Structure

```
.
├── apps
│   └── nginx
│       ├── application.yaml
│       ├── configmap.yaml
│       ├── deployment.yaml
│       ├── namespace.yaml
│       └── service.yaml
│
├── argocd
│   ├── install.sh
│   └── values.yaml
│
├── screenshots
│   ├── argocd-dashboard.png
│   ├── argocd-topology.png
│   └── nginx-page.png
│
└── README.md
```

---

# Installing ArgoCD

```bash
./argocd/install.sh
```

---

# Deploy the Application

Create the ArgoCD Application:

```bash
kubectl apply -f apps/nginx/application.yaml
```

ArgoCD automatically synchronizes the application.

---

## Verify Resources

```bash
kubectl get applications -n argocd

kubectl get pods -n nginx-gitops

kubectl get svc -n nginx-gitops
```

---

## Access the Application

Use port-forward:

```bash
kubectl port-forward -n nginx-gitops svc/nginx 8081:80
```

Open:

```
http://localhost:8081
```

---

# GitOps Workflow

```
Developer
     │
     ▼
 Git Push
     │
     ▼
 GitHub Repository
     │
     ▼
 ArgoCD detects changes
     │
     ▼
 Synchronization
     │
     ▼
 Kubernetes Cluster
     │
     ▼
 Updated Application
```

---

# Screenshots

## ArgoCD Dashboard

Application synchronized successfully.

![ArgoCD Dashboard](screenshots/argocd-dashboard.png)

---

## Resource Topology

Visualization of the complete Kubernetes resource graph managed by ArgoCD.

- Namespace
- ConfigMap
- Service
- Deployment
- ReplicaSet
- Pod

![ArgoCD Topology](screenshots/argocd-topology.png)

---

## NGINX Application

Application deployed automatically through GitOps.

![NGINX Application](screenshots/nginx-page.png)

---

# Key Features

- GitOps workflow with ArgoCD
- Automatic synchronization
- Declarative Kubernetes manifests
- Namespace isolation
- ConfigMap management
- NGINX Deployment
- Kubernetes Service
- Easy reproducibility
- Helm-based installation

---

# Learning Outcomes

This project demonstrates practical experience with:

- GitOps principles
- Kubernetes resource management
- ArgoCD Application lifecycle
- Continuous Deployment
- Declarative Infrastructure
- Kubernetes networking
- Namespace isolation
- Helm package management

---

# Future Improvements

- Helm Chart for the application
- Ingress Controller
- TLS with cert-manager
- Prometheus monitoring
- Grafana dashboards
- Loki logging
- OpenTelemetry tracing
- Multi-environment GitOps
- Kustomize overlays
- CI/CD integration using GitHub Actions

---

## Author

**Paulo Pereira**

DevOps Engineer | Kubernetes | AWS | Azure | Terraform | GitOps | CI/CD