# DevSecOps Minesweeper — Repository Infrastruktur

[![Language: English](https://img.shields.io/badge/Language-English-blue.svg)](README.md)
[![Language: Bahasa Indonesia](https://img.shields.io/badge/Language-Bahasa%20Indonesia-red.svg)](README.id.md)

Konfigurasi Infrastructure as Code (IaC), layanan pendukung CI, Kubernetes manifests, desired state GitOps, serta konfigurasi monitoring untuk project portfolio **DevSecOps Minesweeper**.

> **Repository Aplikasi:** [`yoga-nugroho129/devsecops-minesweeper-typescript`](https://github.com/yoga-nugroho129/devsecops-minesweeper-typescript)

---

## Daftar Isi

- [Ringkasan](#ringkasan)
- [Arsitektur Infrastruktur](#arsitektur-infrastruktur)
- [Struktur Repository](#struktur-repository)
- [1. Provisioning Infrastruktur (Ansible)](#1-provisioning-infrastruktur-ansible)
- [2. Layanan Pendukung CI (Docker Compose)](#2-layanan-pendukung-ci-docker-compose)
- [3. Kubernetes & GitOps (K3s + Argo CD)](#3-kubernetes--gitops-k3s--argo-cd)
- [4. Monitoring & Alerting (Prometheus + Grafana)](#4-monitoring--alerting-prometheus--grafana)
- [Alur Kerja GitOps End-to-End](#alur-kerja-gitops-end-to-end)
- [Prinsip Arsitektur & Keamanan](#prinsip-arsitektur--keamanan)

---

## Ringkasan

Project **DevSecOps Minesweeper** menggunakan **arsitektur dua repository** yang terpisah dan independen untuk memisahkan source code aplikasi dari konfigurasi infrastruktur serta desired state deployment:

1. **Application Repository (`devsecops-minesweeper-typescript`)**: Menyimpan source code aplikasi Minesweeper berbasis TypeScript, unit test Vitest, multi-stage Dockerfile, konfigurasi Nginx, dan pipeline Jenkins (`Jenkinsfile`).
2. **Infrastructure Repository (`devsecops-minesweeper-infrastructure`)** *(repository ini)*: Menjadi sumber kebenaran utama (*single source of truth*) untuk provisioning server (Ansible), layanan pendukung CI (SonarQube & PostgreSQL), desired state Kubernetes (`kubernetes/minesweeper/`), dan konfigurasi observability (`monitoring/`).

---

## Arsitektur Infrastruktur

Infrastruktur berjalan di atas **3 node VPS** (masing-masing berspesifikasi **2 vCPU**, **4 GB RAM**, **60 GB storage**, **Ubuntu 24.04.5 LTS**):

| Node / Alias | IP Internal | Peran | Komponen Terpasang |
| :--- | :--- | :--- | :--- |
| `vps1-cicd` | — | CI/CD Server | Jenkins (native + Docker Agent Plugin), Docker Engine, SonarQube, PostgreSQL, Trivy |
| `vps2-control` | `10.3.8.25` | Kubernetes Control Plane | K3s Server, Argo CD, Monitoring Stack (`kube-prometheus-stack`) |
| `vps3-worker` | `10.3.18.187` | Kubernetes Worker | K3s Agent, Pod Aplikasi, Node Exporter |

```text
                    GitHub
             ┌────────┴─────────┐
             │                  │
       Application Repo    Infrastructure Repo (repo ini)
             │                  ▲
             ▼                  │
        VPS 1: Jenkins ─────────┘ (memperbarui image tag)
             │
             ├── Vitest + Coverage
             ├── SonarQube Analysis & Quality Gate
             ├── Docker Build (multi-stage)
             ├── Trivy Vulnerability Scan
             └── Push Image ke Docker Hub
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

## Struktur Repository

```text
devsecops-minesweeper-infrastructure/
├── ansible/
│   ├── inventory/
│   │   ├── group_vars/
│   │   │   └── production.yml       # Konfigurasi SSH user & privilege escalation bersama
│   │   └── production.ini           # Grup host: cicd, kubernetes_control, kubernetes_worker
│   ├── playbooks/
│   │   ├── baseline.yml             # Update/safe upgrade APT & paket esensial (curl, git, ca-certificates)
│   │   ├── docker.yml               # Instalasi Docker Engine, Buildx, & Compose plugin di vps1-cicd
│   │   ├── k3s-server.yml           # Instalasi K3s control plane di vps2-control
│   │   └── k3s-agent.yml            # Instalasi K3s worker & join cluster ke 10.3.8.25:6443
│   ├── roles/
│   └── site.yml                     # Playbook utama yang mengimpor seluruh playbook provisioning
├── ci/
│   ├── .env.example                 # Template environment variable untuk PostgreSQL & SonarQube
│   ├── compose.yaml                 # Stack Docker Compose untuk SonarQube + PostgreSQL
│   └── jenkins/
│       └── init.groovy.d/
├── kubernetes/
│   └── minesweeper/
│       ├── namespace.yaml           # Namespace: minesweeper
│       ├── deployment.yaml          # 3 replicas, probes, resource limits, image Docker Hub
│       ├── service.yaml             # Service ClusterIP di port 80
│       └── ingress.yaml             # Traefik Ingress untuk minesweeper.cycylearninglab.com
└── monitoring/
    ├── values-monitoring.yaml       # Helm values untuk kube-prometheus-stack
    └── prometheus-rule.yaml         # PrometheusRule alerting rules (infrastructure-alerts)
```

---

## 1. Provisioning Infrastruktur (Ansible)

Ansible digunakan untuk mengotomatisasi setup awal ketiga VPS secara konsisten dan dapat diulang dari direktori `ansible/`.

### Inventory & Variabel
- **`ansible/inventory/production.ini`**: Mendefinisikan grup `[cicd]` (`vps1-cicd`), `[kubernetes_control]` (`vps2-control`), `[kubernetes_worker]` (`vps3-worker`), dan `[production:children]`.
- **`ansible/inventory/group_vars/production.yml`**: Mengatur `ansible_user: ubuntu` dan `ansible_become: true`.

### Playbooks
- **`site.yml`**: Mengorkestrasi urutan provisioning penuh dengan mengimpor:
  1. `playbooks/baseline.yml` — Memperbarui APT cache, menjalankan safe upgrade, serta menginstal `curl`, `git`, dan `ca-certificates` di seluruh host.
  2. `playbooks/docker.yml` — Menginstal Docker CE, CLI, `containerd.io`, `docker-buildx-plugin`, dan `docker-compose-plugin` pada host `cicd`, serta menambahkan user `ubuntu` ke grup `docker`.
  3. `playbooks/k3s-server.yml` — Menginstal dan mengaktifkan layanan `k3s` server pada `kubernetes_control`.
  4. `playbooks/k3s-agent.yml` — Mengambil node token dari `kubernetes_control` dan menggabungkan `kubernetes_worker` ke `https://10.3.8.25:6443`.

### Cara Menjalankan
```bash
cd ansible
ansible-playbook -i inventory/production.ini site.yml
```

---

## 2. Layanan Pendukung CI (Docker Compose)

Direktori `ci/` mendefinisikan stack Docker Compose (`devsecops-ci`) yang berjalan di `vps1-cicd` untuk kebutuhan static code analysis:

- **`postgres`** (`postgres:17.12-alpine`): Database untuk SonarQube dengan healthcheck `pg_isready` serta volume persisten (`postgres_data`).
- **`sonarqube`** (`sonarqube:26.11.0.134175-community`): Di-bind ke `127.0.0.1:9000` dengan volume persisten (`sonarqube_data`, `sonarqube_extensions`, `sonarqube_logs`) dan konfigurasi `ulimits` (`nofile: 131072`, `nproc: 8192`).

### Setup & Menjalankan
```bash
cd ci
cp .env.example .env
# Ubah isi .env dengan credential yang aman (jangan pernah commit .env ke Git)
docker compose up -d
```

---

## 3. Kubernetes & GitOps (K3s + Argo CD)

Direktori `kubernetes/minesweeper/` berisi Kubernetes manifests yang dipantau secara otomatis oleh **Argo CD**.

### Manifests
- **`namespace.yaml`**: Membuat namespace `minesweeper`.
- **`deployment.yaml`**: Menjalankan **3 replicas** dari image `docker.io/yoganugroho129/devsecops-minesweeper:<tag>` pada container port `80` dengan:
  - Resource requests: `100m` CPU, `64Mi` memory
  - Resource limits: `500m` CPU, `128Mi` memory
  - HTTP `readinessProbe` dan `livenessProbe` pada path `/`
- **`service.yaml`**: Mengekspos Pod secara internal menggunakan `ClusterIP` di port `80`.
- **`ingress.yaml`**: Mengatur routing trafik HTTP eksternal melalui IngressClass `traefik` untuk host `minesweeper.cycylearninglab.com`.

### Konfigurasi Argo CD
Argo CD memantau repository ini sebagai sumber desired state:
- **Repository:** `https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure`
- **Branch:** `main`
- **Path:** `kubernetes/minesweeper`
- **Destination Namespace:** `minesweeper`
- **Sync Policy:** `automated` (`enabled: true`, `prune: true`, `selfHeal: true`)

---

## 4. Monitoring & Alerting (Prometheus + Grafana)

Observability dipasang menggunakan Helm chart **`kube-prometheus-stack`** dengan pembatasan resource yang disesuaikan untuk VPS berkapasitas 4 GB RAM.

### Helm Values (`monitoring/values-monitoring.yaml`)
- **Prometheus**: Retensi `7d`, persistent volume `5Gi` (`local-path`), `200m`–`500m` CPU, `512Mi`–`1Gi` memory.
- **Grafana**: Aktif (`200m`–`500m` CPU, `256Mi`–`512Mi` memory).
- **Alertmanager**: Aktif (`100m`–`300m` CPU, `128Mi`–`256Mi` memory). *(Integrasi penerima notifikasi eksternal seperti email, Slack, atau Telegram belum dikonfigurasi.)*
- **Exporters**: `kubeStateMetrics` dan `nodeExporter` aktif.

Dashboard Grafana **`DevSecOps Infrastructure Monitoring`** menampilkan 8 panel utama: Node CPU Usage (%), Node Memory Usage (%), Node Disk Usage (%), Pod CPU Usage (mCPU), Pod Memory Usage (MiB), Pod Status, Deployment Replicas, dan Node Status.

### Alerting Rules (`monitoring/prometheus-rule.yaml`)
Dideploy sebagai `PrometheusRule` (`infrastructure-alerts` di namespace `monitoring`, label `release: monitoring`):

| Alert | Kondisi | Durasi | Severity |
| :--- | :--- | :--- | :--- |
| `HighNodeMemory` | Penggunaan memory node `> 85%` | `5m` | `warning` |
| `HighNodeDisk` | Penggunaan disk root (`/`) `> 80%` | `5m` | `warning` |
| `PodNotReady` | Pod berstatus `Running` tetapi `Ready=false` | `5m` | `warning` |

---

## Alur Kerja GitOps End-to-End

1. Developer melakukan push perubahan source code ke `devsecops-minesweeper-typescript`.
2. GitHub Webhook memicu pipeline **Jenkins** di `vps1-cicd`.
3. Jenkins menjalankan unit test (Vitest), analisis **SonarQube** + Quality Gate, multi-stage Docker build, vulnerability scan dengan **Trivy**, dan push image ke Docker Hub.
4. Jenkins memperbarui image tag pada `kubernetes/minesweeper/deployment.yaml` lalu melakukan push ke repository ini.
5. **Argo CD** mendeteksi perubahan pada branch `main` dan otomatis melakukan sinkronisasi Deployment ke cluster **K3s**.
6. **Prometheus** mengumpulkan metrics cluster/workload dan **Grafana** memvisualisasikan kondisi sistem.

---

## Prinsip Arsitektur & Keamanan

- **Pemisahan Tanggung Jawab (GitOps):** Jenkins tidak pernah melakukan deployment langsung ke Kubernetes dengan `kubectl apply`; Jenkins hanya memperbarui image tag di repository ini, sementara Argo CD yang melakukan sinkronisasi ke cluster.
- **Tanpa Secret di Git:** Password, token, SSH private key, dan file `.env` tidak boleh di-commit ke repository. Gunakan `.env.example` sebagai template dan simpan secret pipeline di Jenkins Credentials.
- **Efisiensi Resource:** Seluruh manifest aplikasi dan monitoring mendefinisikan resource requests dan limits agar tetap aman berjalan di VPS dengan spesifikasi 2 vCPU / 4 GB RAM.
