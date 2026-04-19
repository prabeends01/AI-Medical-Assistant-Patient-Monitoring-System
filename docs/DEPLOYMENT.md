# Deployment guide — Docker (development) and GCP (production)

This document is aimed at engineers and operators: how to run the stack locally with **Docker Compose**, and how to land a **production-grade** deployment on **Google Cloud Platform** using the scripts and compose files in this repository.

---

## 1. Architecture at a glance

| Layer | Development (Docker Compose) | Production (GCP) |
|--------|------------------------------|---------------------|
| **Edge** | Browser → `localhost:3055` (Next dev) / `5055` (Flask) | Browser → **Nginx** on GCE `:80` → frontend/backend containers |
| **API** | Flask `backend` service (`flask run` or image) | Same app via **`backend/Dockerfile.prod`** + Gunicorn |
| **App DB** | **PostgreSQL** container | **Cloud SQL for PostgreSQL** (external to compose) |
| **Cache / queue** | **Redis** container | **Redis** container on VM (`docker-compose.prod.yml`) |
| **Object storage** | **MinIO** (S3-compatible) | **Google Cloud Storage** (S3 API via HMAC keys from `gcp-setup.sh`) |
| **Telemetry / search** | InfluxDB, Elasticsearch containers (optional for full parity) | Typically managed services or scaled equivalents — wire URLs in `.env.prod` |
| **Background jobs** | `celery-worker`, `celery-beat` | Same roles in `docker-compose.prod.yml` |

**Important:** Development `docker-compose.yml` runs Postgres, Redis, MinIO, InfluxDB, Elasticsearch, backend, frontend, and Celery. Production `docker-compose.prod.yml` on the VM runs **nginx + backend + frontend + Redis + Celery**; the **database is Cloud SQL**, not a container.

---

## 2. Local development — Docker Compose

### 2.1 Prerequisites

- Docker Engine + Docker Compose v2
- `backend/.env` copied from `backend/.env.example` and filled (secrets, `DATABASE_URL` is overridden by compose for Postgres service)

### 2.2 Start the stack

From the repository root:

```bash
docker compose up --build
```

### 2.3 Services (default `docker-compose.yml`)

| Service | Purpose | Host port (typical) |
|---------|---------|---------------------|
| `postgres` | Primary relational DB | `5499` → 5432 |
| `redis` | App cache, Celery broker/backend | `6399` → 6379 |
| `backend` | Flask API | `5055` → 5000 |
| `frontend` | Next.js dev server | `3055` → 3000 |
| `celery-worker` / `celery-beat` | Async tasks | (no public ports) |
| `minio` | S3-compatible dev storage | `9099` / console `9098` |
| `influxdb` | Time-series (vitals) | `8099` |
| `elasticsearch` | Search | `9299` |

Compose **overrides** `DATABASE_URL`, `REDIS_URL`, and Celery URLs so containers talk to service names (`postgres`, `redis`), not `localhost`.

### 2.4 Frontend → API

`frontend` receives `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:5055/api/v1`) so the browser calls the host-mapped backend.

### 2.5 When to use bare metal dev instead

`README.md` documents running Flask, Celery, and `npm run dev` on the host. Use that when you need faster reloads or debugging without rebuilding images.

---

## 3. Production — Google Cloud Platform

Production path is **scripted IaaS + managed SQL + Artifact Registry + Docker on a VM**, not GKE in this repo.

### 3.1 One-time infrastructure (`scripts/gcp-setup.sh`)

Run from repo root (requires `gcloud` CLI and billing):

```bash
export GCP_PROJECT_ID=your-project-id   # optional; default in script
make gcp-setup
# or: bash scripts/gcp-setup.sh
```

The script roughly:

1. Ensures GCP project + billing
2. Enables APIs (Compute, Cloud SQL, Storage, Artifact Registry, Secret Manager, Cloud Build)
3. Creates VPC + firewall (HTTP, SSH, internal)
4. Reserves a **regional static IP** for the VM
5. Provisions **Cloud SQL PostgreSQL 16** (tier, backups, authorized networks — **tighten `0.0.0.0/0` for production**)
6. Creates **GCS bucket** for reports and **HMAC keys** for S3-compatible clients
7. Creates **Artifact Registry** Docker repository
8. Provisions **GCE VM** (Ubuntu, Docker + Compose plugin via startup script)
9. Writes **`./.gcp-outputs`** with IPs, DB password, bucket, registry URL, HMAC material

**Security note for demos vs real prod:** Cloud SQL is created with a broad authorized network in the script; for production, restrict to the VM’s egress IP or use **Private Service Connect** / private IP only.

### 3.2 Build and deploy (`scripts/deploy.sh`)

After `.gcp-outputs` exists and secrets are in **`.env.prod`** (on the build machine and copied to the VM — see script output):

```bash
make deploy
# or: bash scripts/deploy.sh
```

This script:

1. `gcloud auth configure-docker` for Artifact Registry  
2. Builds **`backend/Dockerfile.prod`** and **`frontend/Dockerfile.prod`**  
3. Pushes `backend` / `frontend` images to `${REGISTRY_URL}`  
4. `gcloud compute scp` copies **`docker-compose.prod.yml`**, **`nginx/`**, and env templates to `/opt/medassist` on the VM  
5. SSHs to the VM and runs **`docker compose -f docker-compose.prod.yml pull/up`**

Image tag defaults to **short git SHA** (or `latest`).

### 3.3 Production compose (`docker-compose.prod.yml`)

- **nginx**: TLS termination can be added in front or via Google HTTPS Load Balancer; currently exposes **80** and proxies to `frontend:3000` and `backend:5000` per `nginx/nginx.conf`.
- **backend**: production image, healthcheck on `/health`, `env_file: .env.prod`.
- **celery-worker** / **celery-beat**: same image as backend; Redis on the VM.
- **redis**: persistent volume, AOF, memory cap.
- **frontend**: production Next image; API URL is baked at **build time** via deploy script `NEXT_PUBLIC_*` build args.

**Database:** Set `DATABASE_URL` in `.env.prod` to the **Cloud SQL** connection string (public IP or Cloud SQL Auth Proxy / private IP pattern your org uses).

**Object storage:** Point `S3_ENDPOINT_URL` / bucket / keys at **GCS** using the HMAC outputs from setup (or native GCS client if you extend the app).

### 3.4 Operations helpers (`Makefile`)

| Target | Use |
|--------|-----|
| `make gcp-setup` | One-time GCP resources |
| `make deploy` | Build, push, roll out on VM |
| `make ssh` | SSH to the VM (sources `.gcp-outputs`) |
| `make logs-prod` | Tail production compose logs |
| `make status-prod` | `docker compose ps` on VM |

---

## 4. Environment checklist

### Development (`backend/.env` + compose overrides)

- `SECRET_KEY`, `JWT_SECRET_KEY`
- AI: `EURI_*` / `OPENAI_*` as per `config.py`
- Mail: `SMTP_*` or `SENDGRID_*`
- `APP_PUBLIC_URL` for links in emails

### Production (`.env.prod` on VM — never commit)

- `DATABASE_URL` → Cloud SQL
- `REDIS_URL` → VM Redis service name if compose-internal
- `CELERY_BROKER_URL` / `CELERY_RESULT_BACKEND`
- `S3_*` / endpoint → GCS
- Strong secrets; prefer **Secret Manager** injection over plain files for regulated environments
- `CORS_ORIGINS` → real frontend origins / HTTPS

---

## 5. Alternative: Render (PaaS)

For a lighter production path (managed web + Postgres, fewer knobs), see **`render.yaml`** at the repo root. That is separate from the GCP VM flow.

---

## 6. Demo talking points (IT audience)

1. **Dev parity:** One `docker compose up` gives Postgres, Redis, API, UI, workers, and S3-compatible storage — same container images as prod build pipelines.  
2. **Prod split:** Stateful **Cloud SQL** + stateless **GCE + containers** + **GCS** — clear blast radius and backup story for the database.  
3. **Supply chain:** Images live in **Artifact Registry**; deploy is **immutable tag** + compose pull.  
4. **Hardening roadmap:** Private Cloud SQL, IAP for SSH, HTTPS LB + managed certs, Secret Manager, VPC egress controls — call out explicitly as “next steps” after the scripted bootstrap.

---

## 7. Related files

| File | Role |
|------|------|
| `docker-compose.yml` | Full local stack |
| `docker-compose.prod.yml` | VM production stack |
| `scripts/gcp-setup.sh` | GCP bootstrap |
| `scripts/deploy.sh` | Build/push/pull to VM |
| `backend/Dockerfile.prod` | API production image |
| `frontend/Dockerfile.prod` | UI production image |
| `nginx/nginx.conf` | Reverse proxy routing |
| `render.yaml` | Optional Render blueprint |
