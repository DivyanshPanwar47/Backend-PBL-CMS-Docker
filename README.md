# Backend Development PBL — Containerized CMS

**Student:** Divyansh Panwar

**SAP ID:** 590018990

**Course:** Backend Development

This repository is the clean replacement for the earlier PBL attempt. It
packages a previous Flask content-management project as a reproducible Docker
application and adds the complete Unit 4 delivery workflow:

- Flask CMS with server-rendered post listing, creation and detail routes;
- MongoDB-backed persistence when run with Docker Compose;
- a liveness and dependency health endpoint at `/health`;
- structured request logs with method, path, status and duration;
- `automationTesting.py` covering every application route and validation path;
- GitHub Actions that run the route tests before building and publishing the
  Docker image to Docker Hub.

## Project structure

```text
.
├── app.py
├── automationTesting.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .dockerignore
├── .env.example
├── .gitignore
├── .github/workflows/docker-publish.yml
├── templates/
└── static/
```

## Run the automated checks

The route tests use Flask's test client and an isolated memory store, so they
do not require MongoDB or Docker:

```powershell
python -m pip install -r requirements.txt
python automationTesting.py
```

The tests cover every route: `/`, `/posts`, `/posts/new`, `POST /posts`,
`/posts/<id>`, `/health`, validation failures and missing posts. They use an
isolated in-memory store, so CI does not depend on a developer's MongoDB.

## Run locally without Docker

```powershell
$env:CMS_STORAGE = "memory"
python app.py
```

Open <http://127.0.0.1:5000>. The application logs each request with its
method, path, status and duration. Local memory data is intentionally cleared
when the process stops.

## Run with Docker Compose

Compose starts MongoDB and the CMS together. The app waits for MongoDB's
health check before starting:

```powershell
docker compose up --build
```

Open <http://127.0.0.1:5000>. Create a post, refresh the list and open the post
title to verify the full request flow. Stop the stack with:

```powershell
docker compose down
```

Use `docker compose down -v` only when you intentionally want to remove the
Compose-managed MongoDB volume and its data.

## Build and run the image manually

```powershell
docker build -t divyanshpanwar47/pbl-cms:local .
docker run --rm -p 5000:5000 -e CMS_STORAGE=memory divyanshpanwar47/pbl-cms:local
```

For the Compose deployment, use `docker compose` so the app can resolve the
MongoDB hostname `mongo` on the shared Compose network.

## GitHub Actions and Docker Hub

The workflow is at `.github/workflows/docker-publish.yml`. It runs
`automationTesting.py` on pull requests and pushes. On a push to `main`, the
image job runs only after the tests pass and publishes:

```text
<DOCKERHUB_USERNAME>/pbl-cms:latest
<DOCKERHUB_USERNAME>/pbl-cms:sha-<commit>
```

Before using the publishing job, create these GitHub Actions secrets in the
repository settings:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token, not the account password |

The workflow never stores a token in the repository. The Unit 4 handout
requires a fresh repository for testing Actions; this repository is that clean
submission repository.

## Route summary

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | List posts |
| GET | `/posts` | List posts |
| GET | `/posts/new` | Render create form |
| POST | `/posts` | Validate and create a post |
| GET | `/posts/<id>` | Read one post |
| GET | `/health` | Liveness and storage health check |

## Submission checklist

- [x] Previous backend project reused as the main source
- [x] `Dockerfile` added
- [x] `docker-compose.yml` added
- [x] `automationTesting.py` tests every route
- [x] GitHub Actions tests before Docker build/push
- [ ] Add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` in repository Actions secrets
