# Déploiement automatisé d'un microservice Python sur Kubernetes (CI/CD, Helm & Observabilité)

Ce projet met en œuvre une chaîne DevOps complète de bout en bout : développement d'une API Python instrumentée, conteneurisation sécurisée, intégration continue avec scan de vulnérabilités, déploiement orchestré sur Kubernetes via Helm et supervision temps réel avec Prometheus et Grafana.

## Architecture du projet

```text
[Code Python / Flask]
        │
        ▼ (git push)
[GitHub Actions CI] ──► Lint (Flake8) + Tests (Pytest)
        │
        ▼
[Docker Build] ──► Scan de sécurité (Trivy) ──► [Docker Hub Registry]
                                                        │
                                                        ▼ (helm upgrade --install)
                                        [Cluster Kubernetes (Kind)]
                                          ├── Namespace: k8s-app
                                          ├── Ingress NGINX (localhost:80)
                                          ├── Service (ClusterIP)
                                          ├── Deployment (3 réplicas + Probes)
                                          └── ConfigMap
                                                        │
                                                        ▼ (/metrics)
                                   [Prometheus (ServiceMonitor) ──► Grafana]
```

## Stack Technique
* **Application :** Python 3.12, Flask, Gunicorn, `prometheus-flask-exporter`
* **Conteneurisation :** Docker (image `python:3.12-slim`, cache multi-couches, utilisateur non-root `appuser`)
* **CI/CD :** GitHub Actions (Flake8, Pytest, Buildx, Trivy, Docker Hub)
* **Orchestration & Packaging :** Kubernetes (Kind), Ingress NGINX, Helm v3
* **Observabilité :** `kube-prometheus-stack` (Prometheus Operator, ServiceMonitor, Grafana)

## Reproduction en local

### 1. Prérequis
* Docker Desktop, `kind`, `kubectl`, `helm`

### 2. Créer le cluster Kubernetes et installer Ingress NGINX
```bash
kind create cluster --name k8s-app --config kind-config.yaml
kubectl apply -f https://githubusercontent.com
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
```

### 3. Déployer l'application avec Helm
```bash
helm upgrade --install k8s-app ./helm/k8s-app -n k8s-app --create-namespace
kubectl get pods -n k8s-app
curl http://localhost/health
```

### 4. Installer la supervision (Prometheus & Grafana)
```bash
helm repo add prometheus-community https://github.io
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

## Preuves de fonctionnement

### Déploiement Helm & Métriques applicatives
![Déploiement Helm](docs/helm-deployment.png)

### Supervision Prometheus (Targets UP)
![Prometheus Targets](docs/prometheus-targets.png)

### Dashboard Grafana (Trafic HTTP en temps réel)
![Dashboard Grafana](docs/grafana-dashboard.png)
