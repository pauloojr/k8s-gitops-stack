# Kubernetes GitOps Stack com ArgoCD

## Visão Geral

Este projeto demonstra a implementação de um fluxo GitOps utilizando Kubernetes e ArgoCD.

A aplicação NGINX é gerenciada de forma declarativa através de manifests armazenados em um repositório Git. O ArgoCD monitora continuamente o repositório e sincroniza automaticamente o estado desejado da aplicação com o cluster Kubernetes.

O ambiente foi criado utilizando um cluster local com Kind, mas a mesma arquitetura pode ser aplicada em ambientes de produção.

---

## Arquitetura

```
GitHub
   │
   ▼
 ArgoCD
   │
   ▼
 Kubernetes
   │
   ├── Namespace
   ├── ConfigMap
   ├── Deployment
   ├── ReplicaSet
   ├── Pod
   └── Service
```

---

## Tecnologias Utilizadas

- Kubernetes
- ArgoCD
- Helm
- GitOps
- Kind
- kubectl
- NGINX

---

## Estrutura do Projeto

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

## Pré-requisitos

- Docker
- Kind
- kubectl
- Helm

---

## Instalação do ArgoCD

```bash
./argocd/install.sh
```

---

## Deploy da Aplicação

```bash
kubectl apply -f apps/nginx/application.yaml
```

---

## Validação

Verifique a sincronização da aplicação:

```bash
kubectl get applications -n argocd
```

Verifique os recursos criados:

```bash
kubectl get all -n nginx-gitops
```

---

## Acessando a Aplicação

```bash
kubectl port-forward -n nginx-gitops svc/nginx 8081:80
```

Acesse:

```
http://localhost:8081
```

---

## Screenshots

### Dashboard do ArgoCD

A aplicação sincronizada automaticamente com o cluster Kubernetes.

![Dashboard](screenshots/argocd-dashboard.png)

---

### Topologia da Aplicação

Visualização completa dos recursos Kubernetes gerenciados pelo ArgoCD.

![Topology](screenshots/argocd-topology.png)

---

### Aplicação NGINX

Aplicação publicada automaticamente através do fluxo GitOps.

![NGINX](screenshots/nginx-page.png)

---

## Aprendizados

Durante este projeto foram praticados os seguintes conceitos:

- GitOps
- ArgoCD
- Kubernetes
- Deploy Declarativo
- ConfigMaps
- Namespaces
- Services
- Deployments
- Sincronização Automática
- Helm

---

## Próximos Passos

- Implementar Helm Chart da aplicação
- Configurar Ingress
- Habilitar HTTPS com cert-manager
- Integrar Prometheus e Grafana
- Adicionar pipeline CI/CD com GitHub Actions

---

## Autor

Paulo Pereira

Projeto desenvolvido para estudos práticos em Kubernetes, GitOps e ArgoCD.
