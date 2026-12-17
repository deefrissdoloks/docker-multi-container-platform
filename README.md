<div align="center">

![Docker Multi-Container Inventory Platform](assets/header.svg)

<br>

**A containerized inventory platform featuring REST API services, persistent database storage, automated CI, and integrated infrastructure monitoring.**

<br>

[![CI](https://github.com/defrisdoloksaribu/docker-multi-container-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/defrisdoloksaribu/docker-multi-container-platform/actions/workflows/ci.yml)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Author:** Defris Doloksaribu · **Focus:** DevOps · Containerization · CI · Infrastructure Monitoring

[Repository](https://github.com/defrisdoloksaribu/docker-multi-container-platform) · [Portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/)

</div>

---

## 📌 1. Project Overview

The **Docker Multi-Container Inventory Platform** is a practical DevOps project that demonstrates containerized application deployment, persistent storage, continuous integration, and infrastructure monitoring.

The application uses **FastAPI** to provide inventory REST API endpoints, **PostgreSQL** for persistent data storage, and **Nginx** as a reverse proxy.

Infrastructure monitoring is implemented with **Prometheus**, **cAdvisor**, and **Grafana**, supported by a custom Python-based **Docker Stats Exporter**. **GitHub Actions** automates application testing and Docker image builds.

### ✨ Key Features

- Multi-container application orchestration using Docker Compose
- REST API development with FastAPI
- Persistent database storage using PostgreSQL
- Reverse proxy configuration with Nginx
- Container resource monitoring using Prometheus and cAdvisor
- Custom Docker metrics collection using Python
- CI workflow for automated testing and Docker image builds

## 🏗️ 2. System Architecture

The diagram below shows the request flow, the monitoring components, and the CI workflow.

```mermaid
flowchart TB
    U(["Client"])
    N["Nginx<br/>Port 8080"]
    A["FastAPI<br/>Inventory API"]
    D[("PostgreSQL 17<br/>Persistent Volume")]

    U --> N --> A --> D

    subgraph MON["Infrastructure Monitoring"]
        C["cAdvisor"]
        E["Docker Stats Exporter<br/>Windows Host :9713"]
        P["Prometheus :9090"]
        G["Grafana :3000"]

        C --> P
        E --> P
        P --> G
    end

    subgraph CI["Continuous Integration"]
        H["GitHub Actions"]
        T["Automated Tests"]
        B["Docker Image Build"]

        H --> T --> B
    end
```

### Service Components

The platform consists of **six Docker Compose services**:

| Service | Responsibility |
|---|---|
| `api` | Provides inventory REST API endpoints using FastAPI |
| `db` | Stores inventory data using PostgreSQL |
| `nginx` | Routes incoming requests to the API |
| `cadvisor` | Collects container resource metrics |
| `prometheus` | Collects and stores monitoring metrics |
| `grafana` | Visualizes monitoring data through dashboards |

> The **Custom Docker Stats Exporter** runs separately on the Windows host. It is **not** one of the six Compose services.

## 🧰 3. Technology Stack

| Category | Technology |
|---|---|
| Application | Python, FastAPI |
| Database | PostgreSQL 17 |
| Containerization | Docker, Docker Compose |
| Reverse proxy | Nginx |
| Monitoring | Prometheus, cAdvisor, Grafana |
| Custom metrics | Python Docker Stats Exporter |
| Continuous integration | GitHub Actions |
| Testing | pytest |

## 🚀 4. Getting Started

<details open>
<summary><b>Prerequisites</b></summary>

- Docker Desktop with **Linux containers** enabled
- Git
- Python 3 (for the custom metrics exporter)

</details>

### Clone the repository

```cmd
git clone https://github.com/defrisdoloksaribu/docker-multi-container-platform.git
cd docker-multi-container-platform
copy .env.example .env
```

Configure the required credentials and environment variables in `.env` before starting the services.

### Start the platform

```cmd
docker compose up --build -d
docker compose ps
```

This starts the application and monitoring services in detached mode.

### Start the custom exporter

Open a **second CMD terminal** from the project root directory:

```cmd
py tools\docker-stats-exporter\exporter.py
```

Keep the exporter running while custom Docker metrics are needed.

## 🌐 5. Service Endpoints

| Component | URL |
|---|---|
| Inventory API | http://localhost:8080 |
| API health check | http://localhost:8080/health |
| Inventory items | http://localhost:8080/items |
| Prometheus | http://localhost:9090 |
| Prometheus targets | http://localhost:9090/targets |
| Grafana | http://localhost:3000 |
| Custom exporter metrics | http://localhost:9713/metrics |

### Verify the API

From Windows CMD:

```cmd
curl.exe http://localhost:8080/health
curl.exe http://localhost:8080/items
```

The health endpoint verifies that the API is available. The items endpoint returns the inventory data.

### Grafana data source

Add Prometheus as the Grafana data source using the internal Docker service address:

```text
http://prometheus:9090
```

Use the credentials configured in `.env` to sign in to Grafana.

## 📊 6. Infrastructure Monitoring

Prometheus and cAdvisor collect and monitor container metrics. The custom Python exporter adds Docker resource metrics:

| Metric | Description |
|---|---|
| `docker_container_cpu_percent` | Container CPU usage percentage |
| `docker_container_memory_usage_bytes` | Container memory usage in bytes |
| `docker_container_memory_limit_bytes` | Container memory limit in bytes |
| `docker_container_up` | Container availability status |

<details>
<summary><b>Example PromQL queries</b></summary>

```promql
up{job="cadvisor"}
up{job="docker-stats-exporter"}
docker_container_cpu_percent
docker_container_memory_usage_bytes
docker_container_up
```

</details>

> ⚠️ **Exporter limitation:** The exporter gets container statistics with `docker stats --no-stream`, so stopped containers may not appear in the metrics. It must also be started manually on the Windows host.

## 🔄 7. Continuous Integration and Testing

GitHub Actions runs the CI workflow on pushes and pull requests against the `main` branch.

### CI pipeline stages

1. Check out the repository source code
2. Set up the Python environment
3. Install development dependencies
4. Run automated tests with pytest
5. Build the Docker image

A previously recorded local test result was **3 passed**. Check the repository's **Actions** tab for the latest workflow status.

### Validation and manual tests

- API health endpoint verification
- Container status and monitoring checks
- Manual API restart testing
- Database persistence testing after recreating the database container while keeping its named volume

> The API recovery test uses a **manual restart**, not automatic self-healing. The current workflow runs automated tests and builds the Docker image; it does **not** yet deploy automatically.

## 📚 8. Documentation and Evidence

| Document | Description |
|---|---|
| [System Architecture](docs/architecture/ARCHITECTURE.md) | System design and service communication |
| [Installation Guide](docs/guides/INSTALLATION.md) | Environment setup and deployment instructions |
| [Monitoring Guide](docs/guides/MONITORING.md) | Prometheus, Grafana, and exporter configuration |
| [Testing Guide](docs/guides/TESTING.md) | Testing scenarios and validation procedures |
| [Troubleshooting Guide](docs/guides/TROUBLESHOOTING.md) | Common issues and fixes |
| [Project Report](docs/laporan/README.md) | Project report and implementation documentation |
| [Screenshot Evidence](docs/screenshots/README.md) | Screenshot index and implementation evidence |

Visual evidence of the API, Docker containers, Prometheus, Grafana, and GitHub Actions is in the [screenshots directory](docs/screenshots/).

## 🛣️ 9. Limitations and Future Improvements

The current implementation focuses on a **local Docker Compose** environment. Possible next steps:

- [ ] Integration tests for application and database interactions
- [ ] Automated database backup and restore procedures
- [ ] Prometheus alert rules
- [ ] Better container security and resource management
- [ ] Automated deployment workflow

> These are future goals and are **not** claimed as completed features.

---

<div align="center">

**Defris Doloksaribu** · [GitHub](https://github.com/defrisdoloksaribu) · [Portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/)

</div>
