# Task Manager API: CI Pipeline and Observability

![CI Pipeline](https://github.com/Chandrashekhar-cloud/cicd-flask-app/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue)

A Flask REST API that is tested with GitHub Actions, containerized with Docker, deployed on Render and monitored with Prometheus and Grafana.

**Live demo:** [App](https://cicd-flask-app-himd.onrender.com) · [Health](https://cicd-flask-app-himd.onrender.com/health) · [Metrics](https://cicd-flask-app-himd.onrender.com/metrics)

![Grafana dashboard](assets/api-observability-dashboard.png)

## Highlights

- **Tested:** 18 Pytest tests, 92.65% total coverage, 80% minimum enforced in CI
- **Observable:** Grafana panels for request rate, 5xx error rate, p95 latency and availability
- **Containerized:** Docker image `chandrashekharhs/cicd-flask-app`

## Architecture

```mermaid
flowchart LR
  Dev[Developer] --> GH[GitHub]
  GH --> CI[GitHub Actions: tests and coverage]
  GH --> R[Render: live API]
  subgraph Monitoring
    P[Prometheus] --> G[Grafana]
  end
  P -->|scrapes /metrics| API[Flask API]
```

## Tech Stack

| Area | Tools |
|---|---|
| Application | Python 3.12, Flask, Psutil |
| Testing | Pytest, Pytest-Cov |
| CI and containers | GitHub Actions, Docker, Docker Compose, Docker Hub |
| Monitoring | Prometheus, Grafana |
| Hosting | Render |

## Run Locally

```bash
git clone https://github.com/Chandrashekhar-cloud/cicd-flask-app.git
cd cicd-flask-app
docker build -t cicd-flask-app .
docker run -p 5000:5000 cicd-flask-app
```

Then check it:

```bash
curl http://localhost:5000/health
```

## Tests

```bash
pip install -r requirements.txt
pytest --cov=. --cov-report=term-missing
```

## CI Pipeline

1. A push to `main` triggers GitHub Actions.
2. It sets up Python 3.12 and installs dependencies.
3. It runs the Pytest suite with coverage.
4. The run fails if a test fails or coverage drops below 80%.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application info |
| GET | `/health` | Health check |
| GET | `/api/info` | Application details |
| GET | `/api/stats` | System statistics |
| GET, POST | `/api/tasks` | List or create tasks |
| GET, PATCH, DELETE | `/api/tasks/{id}` | Read, update or delete a task |
| GET | `/metrics` | Prometheus metrics |

## Roadmap

- Automated image publishing and deployment from GitHub Actions
- Infrastructure as code with Terraform
- Kubernetes deployment

## Author
---

## Author

**Chandrashekhar H S**  
Cloud · DevOps · SRE

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Chandrashekhar-cloud)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/chandrashekhar-cloud)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://personalportfolio-livid-one.vercel.app/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:chandrashekharhs653@gmail.com)
