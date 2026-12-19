# springboot-thymeleaf-postgres

[![Java CI with Maven](https://github.com/hendisantika/springboot-thymeleaf-postgres/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/springboot-thymeleaf-postgres/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-brightgreen?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-blue?logo=postgresql)

Simple Student CRUD web application built with Spring Boot, Thymeleaf, Spring Data JPA and PostgreSQL.

## Tech Stack

| Component        | Version / Tool                          |
|------------------|-----------------------------------------|
| Java             | 25                                      |
| Spring Boot      | 4.2.x                                   |
| Template engine  | Thymeleaf + Bootstrap                   |
| Persistence      | Spring Data JPA (Hibernate)             |
| Database         | PostgreSQL                              |
| Build tool       | Maven (wrapper included)                |
| Others           | Lombok, Docker, Kubernetes manifests    |

## Prerequisites

- JDK 25 (e.g. `sdk install java 25-tem`)
- PostgreSQL running on `localhost:5432` with a database named `student`
- Docker (optional)

## Configuration

Database settings live in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student
spring.datasource.username=postgres
spring.datasource.password=hendi34
```

They can be overridden with environment variables, for example:

```shell
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/student
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres
```

## Things to do

1. Clone the repository: `git clone https://github.com/hendisantika/springboot-thymeleaf-postgres.git`
2. Go to folder: `cd springboot-thymeleaf-postgres`
3. (Optional) Start PostgreSQL with Docker:
   ```shell
   docker run -d --name postgres -p 5432:5432 \
     -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=hendi34 -e POSTGRES_DB=student \
     postgres:17-alpine
   ```
4. Run application: `./mvnw clean spring-boot:run`
5. Open your browser: http://localhost:8080

### Endpoints

| Method | Path          | Description             |
|--------|---------------|-------------------------|
| GET    | `/`           | List all students       |
| GET    | `/create`     | Show add student form   |
| POST   | `/create`     | Save student            |
| GET    | `/edit/{id}`  | Show edit student form  |
| GET    | `/hapus/{id}` | Delete student          |

## Build & Test

The test suite boots the full Spring context, so a PostgreSQL database must be reachable.

```shell
./mvnw clean package
```

## Docker

```shell
./mvnw clean package -DskipTests
docker build -t springboot-thymeleaf-postgres:latest .
```

The image is based on `bellsoft/liberica-openjdk-debian:25` and runs with the `k8s` Spring profile
(`DB_HOST`, `DB_NAME`, `POSTGRES_USER`, `POSTGRES_PASSWORD` environment variables are required).

## CI/CD & DEV Deployment

A single GitHub Actions workflow ([`.github/workflows/maven.yml`](.github/workflows/maven.yml)) runs the whole pipeline:

```
build (test) ──┬── dependency-graph
               └── docker (push to Docker Hub) ── deploy (DEV server)
```

| Job                | Runs on                         | What it does                                                                                     |
|--------------------|---------------------------------|--------------------------------------------------------------------------------------------------|
| `build`            | every push & PR to `master`     | `mvn package` on JDK 25 against a PostgreSQL 17 service container, uploads the JAR as an artifact |
| `dependency-graph` | push                            | submits the Maven dependency graph to GitHub (better Dependabot alerts)                          |
| `docker`           | push to `master` / manual run   | builds a `linux/amd64` image from the tested JAR and pushes it to Docker Hub                     |
| `deploy`           | after `docker`                  | copies the compose file to the DEV server, runs `docker compose up -d`, then smoke-tests `/`     |

Maven downloads are retried with backoff (via `MAVEN_ARGS`) so transient Maven Central rate limits (HTTP 429)
don't break the build. Deployments never cancel each other (`deploy-dev` concurrency group).

### Image tags

The image `hendisantika/springboot-thymeleaf-postgres` is tagged with the **GitHub Actions run number**
(`github.run_number`, e.g. `:69`) and `:latest`. To roll back, redeploy an older run number (see below).

### DEV environment

- App: `http://<DEV_HOST>:8094`
- Stack: [`deploy/docker-compose.dev.yml`](deploy/docker-compose.dev.yml), with the app plus a dedicated
  `postgres:19-alpine3.24` database (not exposed outside the Docker network; data kept in the `db-data` volume)
- Location on the server: `~/thymeleaf-postgres` (`docker-compose.yml` + `.env`)
- `.env` is managed by the pipeline: `POSTGRES_PASSWORD` is generated randomly on the first deploy and kept
  afterwards; `IMAGE_TAG` and `APP_PORT` are rewritten on every deploy. It is never committed.

### Required settings (Settings → Secrets and variables → Actions)

| Name                 | Type     | Value                                                                  |
|----------------------|----------|------------------------------------------------------------------------|
| `DOCKERHUB_USERNAME` | secret   | Docker Hub username                                                     |
| `DOCKERHUB_TOKEN`    | secret   | Docker Hub access token (Read & Write)                                 |
| `DEV_SSH_KEY`        | secret   | private SSH key authorized for `DEV_USER` on the DEV server            |
| `DEV_PASSWORD`       | secret   | optional fallback, only used when `DEV_SSH_KEY` is empty and the server allows password login |
| `DEV_HOST`           | variable | DEV server address                                                     |
| `DEV_USER`           | variable | SSH user                                                               |
| `DEV_PORT`           | variable | SSH port                                                               |

> The current DEV server accepts **public-key authentication only**, so `DEV_SSH_KEY` is required there.

### Manual operations

```shell
# Re-run the pipeline (build → push → deploy) without a new commit
gh workflow run maven.yml --ref master

# On the DEV server
cd ~/thymeleaf-postgres
docker compose ps
docker compose logs -f app

# Roll back to an older image (run number)
sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=68/' .env && docker compose up -d
```

## Dependency Updates

Dependabot ([`.github/dependabot.yml`](.github/dependabot.yml)) keeps these up to date:

- **Maven** — daily, grouped into `spring-boot`, `maven-plugins` and `minor-and-patch`
- **GitHub Actions** — weekly, grouped into a single PR
- **Docker** base image — weekly (major JDK upgrades are done manually)

A cooldown is applied before new releases are proposed (Maven: 3 days for patch, 7 for minor, 14 for major;
GitHub Actions and Docker: 3 days), and every Dependabot PR is assigned to the maintainer.

## Screen shot

![Add New Student](img/add.png "Add New Student")

![List Down Student](img/list.png "List Down Student")

## Kubernetes Command

```shell
kubectl apply -f k8s/postgres-configmap.yml
kubectl get configmap
kubectl apply -f k8s/postgres-credentials.yml
kubectl get secret
kubectl describe secret postgres-credentials
```

### Execute file deployment PostgreSQL database

```shell
kubectl apply -f k8s/postgres-deployment.yml
kubectl get deployment
kubectl get pod
kubectl logs -f postgres-77977dd68f-4dwjz
kubectl port-forward postgres-77977dd68f-4dwjz 5433:5432
```

### Deploy the application

```shell
docker build -t backend-service-k8s:1.0 .
kubectl apply -f k8s/app-deployment.yml
kubectl get svc
```
