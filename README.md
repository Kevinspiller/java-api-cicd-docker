
# Java API · CI/CD with Docker and GitHub Actions

[![core-api-pipeline](https://github.com/Kevinspiller/java-api-cicd-docker/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/Kevinspiller/java-api-cicd-docker/actions/workflows/pipeline.yml)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker)

A learning project built to practice **CI/CD** on a Java application. The API itself is intentionally minimal (a single health-check endpoint): the focus is the delivery pipeline around it — building the app, packaging it into a Docker image and publishing that image automatically on every push to `main`.

## 🎯 What this project practices

- Writing a **GitHub Actions** workflow from scratch
- Building a Java project with the **Gradle wrapper** in CI, with dependency caching
- Creating a **multi-stage Dockerfile** (JDK to build, JRE to run) for a smaller runtime image
- Authenticating to **Docker Hub** with repository secrets
- **Tagging images** with both `latest` and the commit SHA, so every build is traceable
- Running the app locally with **Docker Compose**

## 🧰 Stack

| Layer | Tools |
|---|---|
| Language / framework | Java 21, Spring Boot 4.1 (Web MVC) |
| Build | Gradle (wrapper) |
| Tests | JUnit 5 (Spring Boot test) |
| Containers | Docker (multi-stage, Eclipse Temurin Alpine images), Docker Compose |
| CI/CD | GitHub Actions, Docker Hub |

## 🔄 Pipeline

The workflow is defined in [`.github/workflows/pipeline.yml`](.github/workflows/pipeline.yml) and runs on every **push to `main`**:

```
push to main
   │
   ├─ 1. Checkout source code
   ├─ 2. Set up JDK 21 (Temurin) with Gradle cache
   ├─ 3. Build the application   → ./gradlew clean build -x test
   ├─ 4. Log in to Docker Hub    → DOCKER_USERNAME / DOCKER_TOKEN secrets
   └─ 5. Build and push image    → <user>/core-api:latest
                                   <user>/core-api:<commit-sha>
```

### Required secrets

To run the pipeline in your own fork, add these under **Settings → Secrets and variables → Actions**:

| Secret | Description |
|---|---|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_TOKEN` | A Docker Hub access token (not your password) |

## 🐳 Docker image

The [`Dockerfile`](Dockerfile) uses two stages:

1. **Builder** — `eclipse-temurin:21-jdk-alpine` compiles the project and generates the JAR.
2. **Runtime** — `eclipse-temurin:21-jre-alpine` receives only the JAR, so the final image doesn't carry the JDK or the source code.

The container exposes port **8080**.

## 🚀 Running locally

### With Docker Compose (recommended)

```bash
git clone https://github.com/Kevinspiller/java-api-cicd-docker.git
cd java-api-cicd-docker
docker compose up --build
```

### With Gradle

Requires JDK 21.

```bash
./gradlew bootRun
```

### Running the tests

```bash
./gradlew test
```

## 📡 Endpoint

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Returns the service status |

```bash
curl http://localhost:8080/api/health
```

Example response:

```json
{
  "service": "core-api",
  "status": "UP",
  "timestamp": "2026-11-30T21:00:00Z",
  "message": "CI/CD Pipeline successfully executed."
}
```

## 🗂 Project structure

```
.github/workflows/pipeline.yml   → CI/CD workflow
src/main/java/org/example/coreapi/
  ├── CoreApiApplication.java    → Spring Boot entry point
  ├── HealthCheckController.java → GET /api/health
  └── Payload.java               → response record
src/test/java/...                → context-load test
Dockerfile                       → multi-stage image build
docker-compose.yml               → local run
build.gradle                     → dependencies and build config
```

## 🧭 Next steps

Things I plan to add as I keep practicing:

- [ ] Run the test suite in the pipeline (it's currently skipped with `-x test` to keep the first version focused on build and delivery)
- [ ] Add API tests for `/api/health` (status code, contract and response time)
- [ ] Run the pipeline on pull requests as a quality gate before merging
- [ ] Add a deploy step to a cloud environment
