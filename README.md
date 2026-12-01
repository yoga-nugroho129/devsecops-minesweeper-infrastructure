# DevSecOps Minesweeper — Infrastructure Repository

[![Language: English](https://img.shields.io/badge/Language-English-blue.svg)](README.md)
[![Language: Bahasa Indonesia](https://img.shields.io/badge/Language-Bahasa%20Indonesia-red.svg)](README.id.md)

Infrastructure-as-Code (IaC), CI supporting services, Kubernetes manifests, GitOps desired state, and monitoring configuration for the **DevSecOps Minesweeper** portfolio project.

> **Application Repository:** [`yoga-nugroho129/devsecops-minesweeper-typescript`](https://github.com/yoga-nugroho129/devsecops-minesweeper-typescript)

---

## Table of Contents

- [Overview](#overview)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Repository Structure](#repository-structure)
- [1. Infrastructure Provisioning (Ansible)](#1-infrastructure-provisioning-ansible)
- [2. CI Supporting Services (Docker Compose)](#2-ci-supporting-services-docker-compose)
- [3. Kubernetes & GitOps (K3s + Argo CD)](#3-kubernetes--gitops-k3s--argo-cd)
- [4. Monitoring & Alerting (Prometheus + Grafana)](#4-monitoring--alerting-prometheus--grafana)
- [End-to-End GitOps Workflow](#end-to-end-gitops-workflow)
- [Architecture & Security Principles](#architecture--security-principles)

---

## Overview

The **DevSecOps Minesweeper** project uses a **two-repository architecture** to cleanly separate application concerns from infrastructure and deployment state:

1. **Application Repository (`devsecops-minesweeper-typescript`)**: Contains the TypeScript Minesweeper source code, Vitest unit tests, multi-stage Dockerfile, Nginx configuration, and Jenkins declarative pipeline (`Jenkinsfile`).
2. **Infrastructure Repository (`devsecops-minesweeper-infrastructure`)** *(this repository)*: Serves as the single source of truth for server provisioning (Ansible), CI supporting services (SonarQube & PostgreSQL), Kubernetes desired state (`kubernetes/minesweeper/`), and observability configuration (`monitoring/`).

---

## Infrastructure Architecture

The environment runs across **3 VPS nodes** (each provisioned with **2 vCPU**, **4 GB RAM**, **60 GB storage**, **Ubuntu 24.04.5 LTS**):

| Node / Alias | Internal IP | Role | Installed Components |
| :--- | :--- | :--- | :--- |
| `vps1-cicd` | — | CI/CD Server | Jenkins (native + Docker Agent Plugin), Docker Engine, SonarQube, PostgreSQL, Trivy |
| `vps2-control` | `10.3.8.25` | Kubernetes Control Plane | K3s Server, Argo CD, Monitoring Stack (`kube-prometheus-stack`) |
| `vps3-worker` | `10.3.18.187` | Kubernetes Worker | K3s Agent, Application Pods, Node Exporter |

```text
                    GitHub
             ┌────────┴─────────┐
             │                  │
       Application Repo    Infrastructure Repo (this repo)
             │                  ▲
             ▼                  │
        VPS 1: Jenkins ─────────┘ (updates image tag)
             │
             ├── Vitest + Coverage
             ├── SonarQube Analysis & Quality Gate
             ├── Docker Build (multi-stage)
             ├── Trivy Vulnerability Scan
             └── Push Image to Docker Hub
                                │
                                ▼
                     VPS 2: K3s + Argo CD
                      (Automatic Sync)
                                │
                     ┌──────────┴──────────┐
                     │                     │
              vps2-control            vps3-worker
              (K3s Server)            (K3s Agent)
                     │                     │
                     └──── Kubernetes ─────┘
                              │
                     Minesweeper (3 Replicas)
                              │
                 Prometheus + Grafana + Alertmanager
```

---

## Repository Structure

```text
devsecops-minesweeper-infrastructure/
├── ansible/
│   ├── inventory/
│   │   ├── group_vars/
│   │   │   └── production.yml       # Shared SSH user & privilege escalation settings
│   │   └── production.ini           # Host groups: cicd, kubernetes_control, kubernetes_worker
│   ├── playbooks/
│   │   ├── baseline.yml             # APT update/safe upgrade & essential packages (curl, git, ca-certificates)
│   │   ├── docker.yml               # Docker Engine, Buildx, and Compose plugin installation on vps1-cicd
│   │   ├── k3s-server.yml           # K3s control plane installation on vps2-control
│   │   └── k3s-agent.yml            # K3s worker installation & cluster join to 10.3.8.25:6443
│   ├── roles/
│   └── site.yml                     # Master playbook importing all provisioning playbooks
├── ci/
│   ├── .env.example                 # Environment variable template for PostgreSQL & SonarQube
│   ├── compose.yaml                 # Docker Compose stack for SonarQube + PostgreSQL
│   └── jenkins/
│       └── init.groovy.d/
├── kubernetes/
│   └── minesweeper/
│       ├── namespace.yaml           # Namespace: minesweeper
│       ├── deployment.yaml          # 3 replicas, probes, resource limits, Docker Hub image
│       ├── service.yaml             # ClusterIP Service on port 80
│       └── ingress.yaml             # Traefik Ingress for minesweeper.cycylearninglab.com
└── monitoring/
    ├── values-monitoring.yaml       # Helm values for kube-prometheus-stack
    └── prometheus-rule.yaml         # PrometheusRule alerting rules (infrastructure-alerts)
```

---

## 1. Infrastructure Provisioning (Ansible)

Ansible automates repeatable server setup across all three VPS nodes from `ansible/`.

### Inventory & Variables
- **`ansible/inventory/production.ini`**: Defines `[cicd]` (`vps1-cicd`), `[kubernetes_control]` (`vps2-control`), `[kubernetes_worker]` (`vps3-worker`), and `[production:children]`.
- **`ansible/inventory/group_vars/production.yml`**: Configures `ansible_user: ubuntu` and `ansible_become: true`.

### Playbooks
- **`site.yml`**: Orchestrates the full provisioning sequence by importing:
  1. `playbooks/baseline.yml` — Updates APT cache, runs safe upgrades, and installs `curl`, `git`, and `ca-certificates` on all hosts.
  2. `playbooks/docker.yml` — Installs Docker CE, CLI, `containerd.io`, `docker-buildx-plugin`, and `docker-compose-plugin` on `cicd`, and adds `ubuntu` to the `docker` group.
  3. `playbooks/k3s-server.yml` — Installs and enables the `k3s` server service on `kubernetes_control`.
  4. `playbooks/k3s-agent.yml` — Retrieves the node token from `kubernetes_control` and joins `kubernetes_worker` to `https://10.3.8.25:6443`.

### Usage
```bash
cd ansible
ansible-playbook -i inventory/production.ini site.yml
```

---

## 2. CI Supporting Services (Docker Compose)

The `ci/` directory defines the Docker Compose stack (`devsecops-ci`) running on `vps1-cicd` for static code analysis:

- **`postgres`** (`postgres:17.12-alpine`): Backing database for SonarQube with a `pg_isready` healthcheck and persistent volume (`postgres_data`).
- **`sonarqube`** (`sonarqube:26.11.0.134175-community`): Bound to `127.0.0.1:9000` with persistent volumes (`sonarqube_data`, `sonarqube_extensions`, `sonarqube_logs`) and tuned `ulimits` (`nofile: 131072`, `nproc: 8192`).

### Setup & Run
```bash
cd ci
cp .env.example .env
# Edit .env with secure credentials (never commit .env to Git)
docker compose up -d
```

---

## 3. Kubernetes & GitOps (K3s + Argo CD)

The `kubernetes/minesweeper/` directory holds the Kubernetes manifests watched by **Argo CD**.

### Manifests
- **`namespace.yaml`**: Creates the `minesweeper` namespace.
- **`deployment.yaml`**: Runs **3 replicas** of `docker.io/yoganugroho129/devsecops-minesweeper:<tag>` on container port `80` with:
  - Resource requests: `100m` CPU, `64Mi` memory
  - Resource limits: `500m` CPU, `128Mi` memory
  - HTTP `readinessProbe` and `livenessProbe` on `/`
- **`service.yaml`**: Exposes the pods internally via `ClusterIP` on port `80`.
- **`ingress.yaml`**: Routes external HTTP traffic via `traefik` IngressClass for host `minesweeper.cycylearninglab.com`.

### Argo CD Configuration
Argo CD monitors this repository as the source of truth:
- **Repository:** `https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure`
- **Branch:** `main`
- **Path:** `kubernetes/minesweeper`
- **Destination Namespace:** `minesweeper`
- **Sync Policy:** `automated` (`enabled: true`, `prune: true`, `selfHeal: true`)

---

## 4. Monitoring & Alerting (Prometheus + Grafana)

Observability is deployed via the **`kube-prometheus-stack`** Helm chart using resource-conscious settings tailored for 4 GB RAM nodes.

### Helm Values (`monitoring/values-monitoring.yaml`)
- **Prometheus**: `7d` retention, `5Gi` persistent volume (`local-path`), `200m`–`500m` CPU, `512Mi`–`1Gi` memory.
- **Grafana**: Enabled (`200m`–`500m` CPU, `256Mi`–`512Mi` memory).
- **Alertmanager**: Enabled (`100m`–`300m` CPU, `128Mi`–`256Mi` memory). *(External notification receivers such as email, Slack, or Telegram are not yet configured.)*
- **Exporters**: `kubeStateMetrics` and `nodeExporter` enabled.

The Grafana dashboard **`DevSecOps Infrastructure Monitoring`** tracks 8 core panels: Node CPU Usage (%), Node Memory Usage (%), Node Disk Usage (%), Pod CPU Usage (mCPU), Pod Memory Usage (MiB), Pod Status, Deployment Replicas, and Node Status.

### Alerting Rules (`monitoring/prometheus-rule.yaml`)
Deployed as `PrometheusRule` (`infrastructure-alerts` in namespace `monitoring`, label `release: monitoring`):

| Alert | Condition | Duration | Severity |
| :--- | :--- | :--- | :--- |
| `HighNodeMemory` | Node memory usage `> 85%` | `5m` | `warning` |
| `HighNodeDisk` | Root filesystem (`/`) usage `> 80%` | `5m` | `warning` |
| `PodNotReady` | Pod in `Running` phase with `Ready=false` | `5m` | `warning` |

---

## End-to-End GitOps Workflow

1. A developer pushes application changes to `devsecops-minesweeper-typescript`.
2. A GitHub Webhook triggers **Jenkins** on `vps1-cicd`.
3. Jenkins runs unit tests (Vitest), **SonarQube** static analysis + Quality Gate, multi-stage Docker build, **Trivy** vulnerability scan, and pushes the tagged image to Docker Hub.
4. Jenkins updates the image tag in `kubernetes/minesweeper/deployment.yaml` and pushes the commit to this repository.
5. **Argo CD** detects the commit on `main` and automatically syncs the updated Deployment to the **K3s** cluster.
6. **Prometheus** scrapes cluster/workload metrics and **Grafana** visualizes system health.

---

## Architecture & Security Principles

- **Separation of Concerns:** Jenkins never runs `kubectl apply` directly against the cluster; it only updates the image tag in this Git repository, leaving cluster reconciliation to Argo CD.
- **No Secrets in Git:** Credentials, tokens, SSH keys, and `.env` files must never be committed. Use `.env.example` as a template and manage pipeline secrets via Jenkins Credentials.
- **Resource Efficiency:** Manifests and monitoring values enforce explicit CPU/memory requests and limits to fit comfortably within the 2 vCPU / 4 GB RAM VPS footprint.
