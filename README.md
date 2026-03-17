
# 🦊 FastAPI Microservices CI/CD Pipeline with GitLab, Docker Hub, Helm, and k3s

### GitLab-driven local shell-runner CI/CD • DockerHub image publication • Namespace-based environments (`dev` / `qa` / `staging` / `prod`) • Helm packaging • Commit-tagged Docker images • Manual production deployment

DevOps project based on an upstream FastAPI microservices application - demonstrating a complete **GitLab-centered delivery path** from **local Docker Compose validation** to **Kubernetes deployment automation** on a GitLab-driven **local single-node k3s cluster**, using Docker Hub, Kompose, and Helm.

> **Repository note:** The canonical development flow and CI/CD pipeline for this project are implemented in **GitLab** and executed on a **local self-managed GitLab shell runner**.  
> **Primary project / pipeline host:** https://gitlab.com/mayinx/fastapi-microservices-gitlab-ci-k-8-s/  
> **Public mirror note:** This project is also mirrored on GitHub for portfolio visibility and documentation showcase: https://github.com/mayinx/fastapi-microservices-gitlab-ci-k8s 

---

## 🎯 What this project demonstrates

✅ Local runtime validation of an upstream FastAPI microservices app with Docker Compose  
✅ GitLab CI execution on a local self-managed shell runner  
✅ Docker image publication to a user-owned Docker Hub namespace  
✅ Kubernetes manifest generation from `docker-compose.yml` with Kompose  
✅ Manual correction of generated manifests for real Kubernetes runtime compatibility  
✅ Helm chart creation from a validated Kubernetes manifest snapshot  
✅ Helm-based installation and validation in `qa`  
✅ Helm parameterization for CI-driven image injection  
✅ Automated GitLab CI deployment to `dev`, `qa`, and `staging`  
✅ Manual production deployment from `main`

---

## 🧱 Tech Stack
🐍 **Python** | ⚡ **FastAPI** | 🐳 **Docker** | 🧩 **Docker Compose** | 📦 **Docker Hub** | 🦊 **GitLab CI** | ☸️ **Kubernetes** | 🚜 **k3s** | ⛵ **Helm** | 🔄 **Kompose** | 🛠️ **kubectl**

---

## 🏗️ Architecture (high level)

~~~text
(developer push to main)
          |
          v
+---------------------------+
| GitLab project            |
| .gitlab-ci.yml            |
+-------------+-------------+
              |
              | pipeline runs on local self-managed shell runner
              v
+---------------------------+
| GitLab shell runner       |
| smoke -> build -> push    |
| -> deploy_dev/qa/staging  |
| -> deploy_prod (manual)   |
+-------------+-------------+
              |
              | docker push
              v
+---------------------------+
| Docker Hub                |
| commit-tagged images      |
| gateway / users / orders  |
+-------------+-------------+
              |
              | helm upgrade --install
              v
+--------------------------- local k3s cluster -----------------------------+
| Namespaces:                                                               |
|   fastapi-gitlab-dev                                                      |
|   fastapi-gitlab-qa                                                       |
|   fastapi-gitlab-staging                                                  |
|   fastapi-gitlab-prod                                                     |
|                                                                           |
|  gateway Service  --->  gateway Pod  --->  users Service  ---> users Pod  |
|                                   \----->  orders Service ---> orders Pod |
+---------------------------------------------------------------------------+
~~~

Notes:
- `gateway` is the public application entrypoint inside each namespace.
- `users` and `orders` are internal-only services for in-cluster communication.
- GitLab CI injects the image repository and commit-based tag into Helm at deploy time.

---

## 📦 Application Overview

The upstream application consists of 3 FastAPI-based services:

- `gateway` - public API gateway handling routing, authentication, and authorization
- `users` - internal user-management service backed by a file-based fake database
- `orders` - internal orders service for authenticated order creation and retrieval

The `gateway` is the only public-facing application entrypoint.  
It communicates with `users` and `orders` over internal Kubernetes Services inside each namespace.

> Upstream note: the project is based on an upstream FastAPI microservices demo. The relevant runtime behavior and delivery setup are summarized here in English.

---

## 🔄 Final Delivery Flow

1. Upstream application imported into a public GitLab project
2. Local runtime validated with Docker Compose
3. Kubernetes namespaces prepared for `dev`, `qa`, `staging`, and `prod`
4. Initial manifests generated from Compose with Kompose
5. Missing internal Services added and generated manifests corrected
6. Images published to Docker Hub under a user-owned namespace
7. Corrected manifests deployed successfully into `fastapi-gitlab-dev`
8. Working manifest snapshot frozen and packaged as a Helm chart
9. Helm chart validated through installation in `fastapi-gitlab-qa`
10. Helm chart parameterized for dynamic image injection
11. GitLab CI builds commit-tagged images, pushes them to Docker Hub, and deploys:
    - automatically to `dev`
    - automatically to `qa`
    - automatically to `staging`
    - manually to `prod`

---

## ✅ DevOps Scope Implemented

- Imported the upstream GitHub repository into an own public GitLab project
- Validated the application locally with Docker Compose
- Executed CI jobs on a local self-managed GitLab shell runner
- Created project-specific Kubernetes namespaces for:
  - `fastapi-gitlab-dev`
  - `fastapi-gitlab-qa`
  - `fastapi-gitlab-staging`
  - `fastapi-gitlab-prod`
- Generated initial Kubernetes manifests from `docker-compose.yml` with Kompose
- Added missing internal Kubernetes Services for `users` and `orders`
- Published application images to a user-owned Docker Hub namespace
- Corrected generated Deployment manifests to use those images
- Removed broken Kompose-generated `/app` ConfigMap mounts that hid application code
- Successfully deployed the corrected manifest-based setup into `fastapi-gitlab-dev`
- Created a minimal Helm chart from the validated manifest snapshot
- Rendered, installed, and validated the Helm chart in `fastapi-gitlab-qa`
- Parameterized the Helm chart for CI-driven image injection
- Automated image build, push, and deployment with GitLab CI
- Enabled automatic deployment to `dev`, `qa`, and `staging`
- Kept production deployment manual on the `main` branch

---

## 📁 Project Structure

~~~bash
.
├── charts/
│   └── fastapi-gitlab/                 # Helm chart used for manual installs and CI-driven deployments
│       ├── Chart.yaml                  # Chart metadata
│       ├── values.yaml                 # Default image values overridden by GitLab CI
│       ├── templates/                  # Helm-managed Kubernetes resources
│       └── .helmignore                 # Standard Helm ignore file
├── docs/
│   ├── evidence/                       # Screenshots and proof artifacts
│   │   ├── [2026-03-11]-FastAPI-Swagger-UI_8001_compose.png
│   │   ├── [2026-03-11]-GitLab-CI-Successful-Smoke-Test-Pipeline.png
│   │   ├── [2026-03-13]-GitLab-CI-Successful-Pipeline-01.png
│   │   ├── [2026-03-13]-GitLab-CI-Successful-Pipeline-02.png
│   │   ├── [2026-03-16]-DockerHub_Example-Repo-Gateway.png
│   │   ├── [2026-03-16]-DockerHub_Repolist-Dashboard.png
│   │   └── [2026-03-16]-FastAPI-Swagger-UI_9001_k8s.png
│   ├── IMPLEMENTATION.md              # Full build diary, decisions, fixes, and validation evidence
│   └── RUNBOOK.md                     # Shorter "happy-path" rerun guide
├── gateway/                           # Public FastAPI gateway service (routing + auth/authz)
├── k8s/
│   ├── base/                          # Kompose-generated manifests plus corrected deployment/service files
│   └── final-dev-snapshot/            # Frozen working manifest set used to bootstrap Helm
├── orders/                            # Internal FastAPI orders service
├── users/                             # Internal FastAPI users service
├── .gitlab-ci.yml                     # Final CI/CD pipeline (smoke, build, push, deploy)
├── docker-compose.yml                 # Local runtime baseline and Kompose input source
└── README.md                          # Project overview and quick navigation
~~~

**The final solution centers around 5 main building blocks:**

- **(1) the original application source** (`gateway`, `users`, `orders`)
- **(2) the generated Kubernetes baseline** (`k8s/base`)
- **(3) the frozen working manifest snapshot used to bootstrap Helm** (`k8s/final-dev-snapshot`)
- **(4) the Helm packaging layer** (`charts/fastapi-gitlab`)
- **(5) the GitLab CI/CD automation entrypoint** (`.gitlab-ci.yml`)

---

## ✅ What works

- GitLab CI runs successfully on the local self-managed shell runner
- Docker Compose validates the application locally
- Kubernetes namespaces exist for:
  - `fastapi-gitlab-dev`
  - `fastapi-gitlab-qa`
  - `fastapi-gitlab-staging`
  - `fastapi-gitlab-prod`
- `gateway`, `users`, and `orders` run successfully on local k3s
- Internal Kubernetes service discovery works for `users` and `orders`
- The application is packaged as a Helm chart and validated through a Helm-managed QA installation
- The Helm chart is parameterized for CI-driven image injection
- GitLab CI builds commit-tagged images and pushes them to Docker Hub
- GitLab CI deploys automatically to `dev`, `qa`, and `staging`
- Production deployment remains manual on `main`
- The gateway is reachable through Kubernetes port-forwarding in all 4 environments

---

## 🔧 Key Engineering Fixes

This project included two realistic Kubernetes migration fixes:

- **Image source fix**  
  The first Kubernetes deployment failed because the generated Deployments referenced upstream image names that the local k3s cluster could not pull.  
  The fix was to retag and publish the local images to a user-owned Docker Hub namespace and update the Deployment manifests accordingly.

- **Kompose volume-mount fix**  
  Kompose generated ConfigMap mounts onto `/app`, which hid application code already baked into the images.  
  This caused Python import errors in `gateway` and `users`.  
  The fix was to remove those `/app` ConfigMap mounts while keeping the generated env ConfigMaps.

---

## 🧾 Evidence

Current proof captured in `docs/evidence/` includes:

- successful GitLab CI smoke pipeline
- successful end-to-end GitLab CI/CD pipeline
- browser-based Swagger UI proof for the local Docker Compose runtime
- browser-based Swagger UI proof for the Kubernetes deployment via port-forward
- proof of the published Docker Hub repositories

![GitLab CI successful pipeline graph](docs/evidence/[2026-03-13]-GitLab-CI-Successful-Pipeline-01.png)
*Pipeline graph showing the successful end-to-end execution of the automated GitLab CI/CD flow.*

---

![GitLab CI successful pipeline jobs list](docs/evidence/[2026-03-13]-GitLab-CI-Successful-Pipeline-02.png)
*Jobs list showing successful completion of the automated stages, including the manual production deployment.*

---

![FastAPI gateway docs reachable through Kubernetes](docs/evidence/[2026-03-16]-FastAPI-Swagger-UI_9001_k8s.png)
*FastAPI Swagger UI reachable through the Kubernetes deployment via local port-forward on `http://localhost:9001/docs`.*

---

![Docker Hub repository list](docs/evidence/[2026-03-16]-DockerHub_Repolist-Dashboard.png)
*Docker Hub repository overview for the `mayinx` namespace, showing the published project images `fastapi-gitlab-gateway`, `fastapi-gitlab-users`, and `fastapi-gitlab-orders`.*

---

![Docker Hub example repository page](docs/evidence/[2026-03-16]-DockerHub_Example-Repo-Gateway.png)
*Example public Docker Hub repository page for `mayinx/fastapi-gitlab-gateway`.*

---

Additional proof documented in `docs/IMPLEMENTATION.md` includes:

- successful rollout status in:
  - `fastapi-gitlab-dev`
  - `fastapi-gitlab-qa`
  - `fastapi-gitlab-staging`
  - `fastapi-gitlab-prod`
- successful `curl -I` checks against the Kubernetes-deployed gateway via port-forward
- authenticated API interaction proof via login and protected endpoint call through the Kubernetes deployment (documented in `docs/IMPLEMENTATION.md`)
- proof that the Docker images were pushed to Docker Hub - direct public links to the 3 published Docker Hub repositories:
  - https://hub.docker.com/r/mayinx/fastapi-gitlab-gateway
  - https://hub.docker.com/r/mayinx/fastapi-gitlab-users
  - https://hub.docker.com/r/mayinx/fastapi-gitlab-orders

---

## 🧠 Runbook + Implementation Log

**Runbook**  
For the short happy-path rerun guide:
- [docs/RUNBOOK.md](docs/RUNBOOK.md)

**Implementation log**  
For the detailed build diary, corrections, decisions, and validation evidence:
- [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md)

---

## APPENDIX: Project Requirements (excerpt)

**Scenario:**  
The project goal was to industrialize the delivery path of an existing FastAPI microservices application by using GitLab CI, Docker Hub, Kubernetes, and Helm.

**Core requirements:**
- use a public GitLab project as the main automation hub
- use Docker Hub to store the produced application images
- prepare a Kubernetes cluster with 4 deployment environments:
  - `dev`
  - `qa`
  - `staging`
  - `prod`
- use the Kubernetes Namespace model to separate those environments
- generate Kubernetes manifests from the existing `docker-compose.yml`
- generate the associated Helm chart from the validated Kubernetes deployment state
- create a `.gitlab-ci.yml` pipeline that automates the required jobs
- automate build, image publication, and multi-environment deployment with GitLab CI
- keep the production deployment manual and only allow it from the `main` branch

**Expected proof / deliverables:**
- public repository access
- proof of successful GitLab CI pipeline execution
- proof that Docker images were published
- proof that the application was deployed successfully in Kubernetes

--- 
