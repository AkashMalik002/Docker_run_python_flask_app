# 🐍 Dockerized Python Flask Application with CI/CD Pipeline

> **Enterprise-Grade Python Flask Containerization with Jenkins CI/CD and GitHub Actions Matrix Testing**

---

## 1. Project Overview

| Attribute        | Details                                                                          |
|------------------|----------------------------------------------------------------------------------|
| **Project Name** | Dockerized Python Flask App with CI/CD                                           |
| **Type**         | DevOps / Containerization / CI/CD Automation                                     |
| **Stack**        | Python · Flask · Docker · Jenkins · GitHub Actions · pytest                      |
| **Purpose**      | Containerize a Python Flask web application and automate testing & quality gates |
| **Target Users** | DevOps Engineers, Python Developers, Platform Engineers                          |

This project demonstrates containerizing a Python Flask application using Docker on Ubuntu, while implementing a full CI/CD pipeline with both Jenkins and GitHub Actions. It covers automated linting with flake8, unit testing with pytest, code coverage reporting, and cross-platform matrix testing across multiple Python versions and operating systems.

**Business Value:** Combining Docker containerization with dual CI/CD pipelines (Jenkins for enterprise on-premises and GitHub Actions for cloud-native workflows) ensures every code change is automatically validated, tested, and deployment-ready — reducing manual effort and production defect rates.

---

## 2. Business Problem

| Challenge                              | Impact                                                          |
|----------------------------------------|-----------------------------------------------------------------|
| Inconsistent Python runtime environments | Application behaves differently across developer machines and servers |
| No automated code quality enforcement  | Linting and style issues reach production undetected            |
| Manual testing before every deployment | Slow release cycles and human error risk                        |
| Single-platform testing only           | Python version or OS-specific bugs missed before deployment     |
| No containerized deployment strategy   | Complex environment setup required on every new server          |

This project solves these challenges by packaging the application in a portable Docker container and automating the entire quality pipeline through Jenkins and GitHub Actions on every code push.

---

## 3. Objectives

- Containerize a Python Flask application using an Ubuntu-based Docker image
- Expose the Flask application on port 8080 within the container
- Implement automated unit testing with pytest and code coverage reporting
- Enforce code quality standards via flake8 linting
- Run CI/CD pipelines using both Jenkins (enterprise) and GitHub Actions (cloud-native)
- Validate the application across multiple Python versions (3.8, 3.9) and operating systems (Ubuntu, Windows) using matrix strategy

---

## 4. Key Features

| Feature                         | Description                                                                 | Business Benefit                                           |
|---------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------|
| Docker containerization         | Ubuntu 20.04 base image with Python 3 and Flask installed                   | Reproducible, portable deployments across any environment   |
| Flask web server                | Lightweight HTTP server responding on port 8080                             | Simple, production-ready Python web service                 |
| Unit testing with pytest        | Tests for `add` and `subtract` functions with assertions                    | Automated regression detection on every commit              |
| Code coverage reporting         | pytest-cov generates XML coverage reports archived in CI                    | Quantified test quality for engineering and audit purposes  |
| flake8 linting                  | PEP8 style enforcement across application and test files                    | Consistent code quality and reduced review overhead         |
| Jenkins Pipeline                | Declarative pipeline with virtualenv, lint, test, and archive stages        | Enterprise on-premises CI/CD automation                     |
| GitHub Actions matrix testing   | Cross-platform matrix: Ubuntu + Windows × Python 3.8 + 3.9                 | Guarantees compatibility across environments before release |
| JUnit test reports              | Test results published as JUnit XML artifacts in Jenkins                    | Visible test health in CI dashboards                        |
| Workspace cleanup               | `cleanWs()` in Jenkins post-stage ensures no state leaks between builds     | Reliable, repeatable build environment                      |

---

## 5. Architecture Diagram

### System Architecture

```mermaid
flowchart TD
    Dev["👨‍💻 Developer\nLocal Machine"] -->|git push| GitHub["GitHub Repository"]

    GitHub -->|triggers| GHA["GitHub Actions\nMatrix CI"]
    GitHub -->|webhook| Jenkins["Jenkins CI Server"]

    subgraph GHA ["GitHub Actions — Matrix CI"]
        Matrix["Matrix Strategy\nUbuntu + Windows\nPython 3.8 + 3.9"] --> Install["pip install\nrequirements.txt"]
        Install --> Tests["pytest"]
    end

    subgraph Jenkins ["Jenkins Pipeline"]
        Checkout["Checkout Code"] --> SetupVenv["Setup Virtualenv\npip install"]
        SetupVenv --> Lint["flake8 Lint"]
        Lint --> RunTests["pytest + Coverage"]
        RunTests --> Archive["Archive Reports\nJUnit XML + coverage.xml"]
    end

    subgraph Docker ["Docker Container"]
        Ubuntu["Ubuntu 20.04 Base"] --> PyFlask["Python3 + Flask"]
        PyFlask --> App["app1.py\nFlask Server :8080"]
    end

    Browser["🌐 Client Browser\nport 8080"] --> App
```

### CI/CD Pipeline Flow

```mermaid
flowchart LR
    Push["git push"] --> GH["GitHub"]
    GH --> GHA["GitHub Actions\nMatrix Build"]
    GH --> JK["Jenkins\nWebhook Trigger"]

    GHA --> Install["Install Dependencies"]
    Install --> Test1["pytest\n(Ubuntu/Win × Py3.8/3.9)"]
    Test1 --> Pass1{Tests Pass?}
    Pass1 -->|Yes| Done1["✅ Build Green"]
    Pass1 -->|No| Fail1["❌ Notify Failure"]

    JK --> Venv["Setup Virtualenv"]
    Venv --> Lint["flake8 Lint"]
    Lint --> Test2["pytest + Coverage"]
    Test2 --> Report["Archive JUnit XML\n+ coverage.xml"]
    Report --> Pass2{All Stages Pass?}
    Pass2 -->|Yes| Done2["✅ Build Success"]
    Pass2 -->|No| Fail2["❌ Build Failed"]
```

### Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant DockerContainer
    participant FlaskApp

    Client->>DockerContainer: HTTP GET :8080/
    DockerContainer->>FlaskApp: Forward request
    FlaskApp-->>DockerContainer: "Hello from Container World!"
    DockerContainer-->>Client: HTTP 200 Response
```

---

## 6. Tech Stack

### Backend

| Technology | Version   | Purpose                                         |
|------------|-----------|-------------------------------------------------|
| Python     | 3.x       | Primary application runtime                     |
| Flask      | 2.2.5     | Lightweight WSGI web framework                  |

### Testing & Quality

| Technology  | Version | Purpose                                          |
|-------------|---------|--------------------------------------------------|
| pytest      | Latest  | Unit test runner                                 |
| pytest-cov  | Latest  | Code coverage measurement and reporting          |
| flake8      | Latest  | PEP8 linting and code style enforcement          |

### DevOps & Infrastructure

| Technology      | Purpose                                                              |
|-----------------|----------------------------------------------------------------------|
| Docker          | Containerize Flask app on Ubuntu 20.04 base image                   |
| Jenkins         | Enterprise CI/CD pipeline with declarative Jenkinsfile              |
| GitHub Actions  | Cloud-native CI with matrix strategy (multi-OS, multi-Python)       |

---

## 7. Folder Structure

```text
Project 3/
├── .github/
│   └── workflows/
│       └── main.yml          # GitHub Actions matrix CI workflow
├── tests/
│   └── test_app.py           # pytest unit tests for app.py
├── app.py                    # Python utility functions (add, subtract)
├── app1.py                   # Flask web application (main container entry point)
├── dockerfile                # Docker image build instructions
├── Jenkinsfile               # Declarative Jenkins pipeline
├── requirements.txt          # Python dependencies (pytest, flake8, flask)
└── README.md
```

| File/Folder              | Purpose                                                                 |
|--------------------------|-------------------------------------------------------------------------|
| `app1.py`                | Flask server — serves HTTP on port 8080, deployed inside the container  |
| `app.py`                 | Pure Python utility functions — tested by pytest in the CI pipeline     |
| `dockerfile`             | Builds Ubuntu 20.04 image, installs Python/Flask, copies and runs app   |
| `Jenkinsfile`            | 5-stage Jenkins pipeline: checkout, venv, lint, test, archive           |
| `.github/workflows/`     | GitHub Actions workflow with 4-way matrix (2 OS × 2 Python versions)   |
| `tests/test_app.py`      | Unit tests validating `add()` and `subtract()` function correctness     |
| `requirements.txt`       | Pins pytest, flake8, pytest-cov, and flask==2.2.5                       |

---

## 8. CI/CD Pipeline

### Jenkins Pipeline

The Jenkinsfile defines a 5-stage declarative pipeline running inside a `python:3.11-slim` Docker agent:

```mermaid
flowchart LR
    A["Checkout Code"] --> B["Set Up\nVirtualenv"]
    B --> C["Lint\nflake8"]
    C --> D["Run Tests\npytest + Coverage"]
    D --> E["Archive Reports\nJUnit + XML"]
    E --> F{Result}
    F -->|success| G["✅ Build Passed\ncleanWs"]
    F -->|failure| H["❌ Build Failed\ncleanWs"]
```

| Stage              | Action                                                                 |
|--------------------|------------------------------------------------------------------------|
| Checkout Code      | Pulls source from SCM via `checkout scm`                               |
| Set Up Environment | Creates Python virtualenv, upgrades pip, installs `requirements.txt`   |
| Lint               | Runs `flake8 app.py tests/` — fails build on PEP8 violations           |
| Run Tests          | Executes `pytest` with JUnit XML output and coverage report            |
| Archive Reports    | Publishes JUnit results to Jenkins UI; archives `coverage.xml`         |
| Post (always)      | `cleanWs()` cleans workspace regardless of build outcome               |

**Pipeline Configuration:**
- **Agent:** `python:3.11-slim` Docker container with root access
- **Timeout:** 10 minutes
- **PYTHONPATH:** Set to `.` to resolve local module imports

### GitHub Actions Workflow

Matrix strategy tests across 4 combinations on every push:

| OS             | Python 3.8 | Python 3.9 |
|----------------|------------|------------|
| ubuntu-latest  | ✅          | ✅          |
| windows-latest | ✅          | ✅          |

```mermaid
flowchart TD
    Push["git push (any branch)"] --> Trigger["GitHub Actions Triggered"]
    Trigger --> M1["ubuntu + py3.8"]
    Trigger --> M2["ubuntu + py3.9"]
    Trigger --> M3["windows + py3.8"]
    Trigger --> M4["windows + py3.9"]
    M1 & M2 & M3 & M4 --> Steps["checkout → setup-python\n→ pip install → pytest"]
```

---

## 9. Deployment Architecture

### Docker Container

```dockerfile
FROM ubuntu:20.04
RUN apt update && apt install python3 -y && apt install python3-flask -y
COPY app1.py /tmp
EXPOSE 8080
CMD ["python3", "/tmp/app1.py"]
```

| Instruction             | Purpose                                                           |
|-------------------------|-------------------------------------------------------------------|
| `FROM ubuntu:20.04`     | Stable, widely-supported LTS base image                           |
| `RUN apt install`       | Install Python3 and Flask directly via system package manager     |
| `COPY app1.py /tmp`     | Copy Flask application into the container                         |
| `EXPOSE 8080`           | Document the port Flask listens on                                |
| `CMD ["python3", ...]`  | Start Flask server automatically when container launches          |

### Build & Run

```bash
# Build the Docker image
docker build -t python-flask-app .

# Run container, map host port 8080 to container port 8080
docker run -p 8080:8080 python-flask-app

# Access the application
curl http://localhost:8080/
# Response: Hello from Container World!-Deployment using Docker Image
```

---

## 10. Installation & Setup

### Prerequisites

| Requirement     | Version  | Notes                                    |
|-----------------|----------|------------------------------------------|
| Docker          | 20.x+    | Docker Engine or Docker Desktop          |
| Python          | 3.8+     | For local development without Docker     |
| Jenkins         | 2.4+     | With Docker Pipeline plugin installed    |
| Git             | Any      | To clone the repository                  |

### Clone Repository

```bash
git clone https://github.com/Skillfyme-R/DevOps-Projects-Skillfyme.git
cd "DevOps-Projects-Skillfyme/Docker/Project 3"
```

### Local Development Setup

```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\activate           # Windows

# Install dependencies
pip install -r requirements.txt

# Run linting
flake8 app.py tests/

# Run tests with coverage
pytest tests/ --cov=app --cov-report=term-missing

# Run Flask app locally
python app1.py
# Visit http://localhost:8080/
```

### Docker Setup

```bash
# Build image
docker build -t python-flask-app .

# Run container
docker run -d -p 8080:8080 --name flask-container python-flask-app

# Verify
docker ps
curl http://localhost:8080/

# View logs
docker logs flask-container

# Stop and remove
docker stop flask-container && docker rm flask-container
```

### Jenkins Setup

1. Ensure the **Docker Pipeline** plugin is installed in Jenkins
2. Create a new **Pipeline** job in Jenkins
3. Set **Pipeline definition** to `Pipeline script from SCM`
4. Point SCM to this repository — Jenkins will auto-detect the `Jenkinsfile`
5. Trigger a build — the pipeline will execute all 5 stages automatically

### Verification Steps

```bash
# Verify tests pass locally
pytest tests/ -v

# Expected output:
# tests/test_app.py::test_add        PASSED
# tests/test_app.py::test_subtract   PASSED
# 2 passed in X.XXs

# Verify Flask responds
curl http://localhost:8080/
# Hello from Container World!-Deployment using Docker Image
```

---

## 11. Challenges & Learnings

### Technical Challenges

| Challenge                                      | Resolution                                                              |
|------------------------------------------------|-------------------------------------------------------------------------|
| `PYTHONPATH` not set in CI — import errors     | Added `PYTHONPATH=.` in Jenkins env block and GitHub Actions env step   |
| apt package install requires `-y` flag in Docker | Added `-y` to `apt install` to prevent interactive prompts blocking build |
| flake8 failing on test files                   | Explicitly included `tests/` in flake8 command for consistent coverage  |
| Windows path handling in GitHub Actions matrix | Used `echo "PYTHONPATH=$GITHUB_WORKSPACE" >> $GITHUB_ENV` for cross-OS  |
| Coverage report empty archive warning          | Used `allowEmptyArchive: true` to prevent pipeline failure on first run |

### Key Learnings

- **Docker Ubuntu base** vs. `python:slim` — Ubuntu gives full `apt` ecosystem but results in larger images; `python:slim` is preferred for production
- **Declarative Jenkinsfile** with a Docker agent isolates the build environment completely — no dependency pollution from the Jenkins host
- **GitHub Actions matrix strategy** is the most efficient way to test cross-platform compatibility without maintaining separate workflow files
- **virtualenv inside Docker agent** adds an extra isolation layer — useful when the Docker image itself is shared across pipelines
- **`cleanWs()` in `always` post block** is critical for Jenkins agents with limited disk — prevents stale artifacts from corrupting subsequent builds

### Improvements Made

- Added `PYTHONPATH = '.'` environment variable to Jenkins pipeline to resolve local module imports reliably
- Used `allowEmptyArchive: true` for coverage artifact archiving to prevent false build failures
- Applied matrix strategy in GitHub Actions to catch OS and Python version specific regressions early

---

## 12. Future Enhancements

| Enhancement                              | Business Impact                                                        |
|------------------------------------------|------------------------------------------------------------------------|
| Multi-stage Docker build                 | Reduce final image size; separate build and runtime dependencies       |
| Docker image push to registry (ECR/DockerHub) | Enable automated image versioning and deployment pipelines        |
| Add Gunicorn as WSGI server              | Production-grade Flask serving with worker process management          |
| Integration tests with Docker Compose   | Test Flask app with real dependencies (DB, cache) in isolated stack    |
| Kubernetes Deployment manifest           | Scale and orchestrate the Flask container in a production cluster      |
| SonarQube code quality gate              | Enterprise-grade static analysis beyond flake8                         |
| Slack/Teams build notifications          | Real-time CI/CD status alerts to engineering channels                  |
| Secrets management via Vault/AWS SSM     | Secure injection of environment variables without hardcoding           |
| Container vulnerability scanning        | Shift-left security — scan Docker image layers in the CI pipeline      |

---

## 13. License

© **Learnsyte Learning Private Limited (Skillfyme)**. All rights reserved.

This project is developed and maintained as part of the Skillfyme DevOps learning curriculum. Unauthorized reproduction, distribution, or commercial use without explicit written permission from Learnsyte Learning Private Limited is prohibited.

---

*Built with the Skillfyme DevOps Engineering Program — bridging real-world infrastructure skills with enterprise-grade practices.*
