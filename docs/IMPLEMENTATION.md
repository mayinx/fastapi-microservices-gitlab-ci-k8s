# 🧱 Implementation Log: FastAPI Microservices CI/CD Pipeline with GitLab, Docker Hub, k3s, and Helm

> ## 👤 About
> This document is the implementation log and detailed project build diary for a **FastAPI Microservices CI/CD Pipeline with GitLab, Docker Hub, k3s, and Helm**.  
> It records the full implementation path, including key decisions, corrections, verification steps, and captured evidence.  
> For a shorter, reproducible "TL;DR command checklist and quick setup guide", see: **[docs/RUNBOOK.md](RUNBOOK.md)**.

---

## 📌 Index (top-level)

- [**Purpose / Goal**](#purpose--goal)
- [**Definition of done**](#definition-of-done)
- [**Preconditions**](#preconditions)
- [**Step 01 - Import GitHub repo into own public GitLab project + local project setup + quick repo inspection**](#step-01---import-github-repo-into-own-public-gitlab-project--local-project-setup--quick-repo-inspection)
- [**Step 2 - GitLab CI Smoke Test**](#step-2---gitlab-ci-smoke-test)
- [**Step 03 - Validate the local microservices stack with Docker Compose**](#step-03---validate-the-local-microservices-stack-with-docker-compose)
- [**Step 04 - Prepare the Kubernetes target environments**](#step-04---prepare-the-kubernetes-target-environments)
- [**Step 05 - Generate initial Kubernetes manifests from `docker-compose.yml` with Kompose**](#step-05---generate-initial-kubernetes-manifests-from-docker-composeyml-with-kompose)
- [**Step 06 - Complete the missing internal Services and perform the first Kubernetes deployment attempt in `fastapi-gitlab-dev`**](#step-06---complete-the-missing-internal-services-and-perform-the-first-kubernetes-deployment-attempt-in-fastapi-gitlab-dev)
- [**Step 07 - Publish user-owned images to DockerHub, hotfix the generated Deployment manifests, and validate the successful dev deployment**](#step-07---publish-user-owned-images-to-dockerhub-fix-the-generated-deployment-manifests-and-validate-the-successful-dev-deployment)
- [**Step 08 - Scaffold a minimal Helm chart from the working Kubernetes manifest snapshot**](#step-08---scaffold-a-minimal-helm-chart-from-the-working-kubernetes-manifest-snapshot)
- [**Step 09 - Render, install, and validate the Helm chart in `fastapi-gitlab-qa`**](#step-09---render-install-and-validate-the-helm-chart-in-fastapi-gitlab-qa)
- [**Step 10 - Parameterize the Helm chart and automate image build, Docker Hub push, and multi-environment Helm deployment with GitLab CI**](#step-10---parameterize-the-helm-chart-and-automate-image-build-docker-hub-push-and-multi-environment-helm-deployment-with-gitlab-ci)
- [**Final project structure**](#final-project-structure)
- [**Sources**](#sources)

---

## Purpose / Goal 

- Build, validate, and document a complete end-to-end CI/CD path for a small FastAPI microservices application with 4 environments: `dev`, `qa`, `staging`, and `prod` 

- The project goal is 
  - to prove the application locally with Docker Compose, 
  - convert it into Kubernetes manifests with Kompose, 
  - package the working deployment as a Helm chart, 
  - publish images to Docker Hub, 
  - and automate multi-environment deployment through GitLab CI on a local single-node k3s cluster.

- The final result should be public and reproducible.

## Definition of done

The project is considered done when the following conditions are met:

- The upstream application has been imported into a public GitLab project and can be worked on locally via Git + SSH.
- A local GitLab shell runner is connected to the project and executes the pipeline successfully.
- The FastAPI microservices stack is validated locally with Docker Compose.
- Project-specific Kubernetes namespaces exist for `dev`, `qa`, `staging`, and `prod`.
- Kubernetes manifests have been generated from docker-compose.yml and validated through an actual deployment.
- A Helm chart exists for the application and has been validated through a Helm-managed installation.
- Docker images are built and published to Docker Hub under a user-owned namespace.
- GitLab CI automatically builds, pushes, and deploys the application to dev, qa, and staging.
- Production deployment remains manual and is executed only from the main branch.
- Evidence is captured through screenshots, command output, and clear documentation in IMPLEMENTATION.md and RUNBOOK.md.

## Preconditions

### Local baseline before project work
- **Ubuntu 24.04 workstation** available as the local DevOps environment
- **Git and SSH access to GitLab** already working
- **Docker Engine and Docker Compose** already installed locally
- **Python 3** already available locally
- **`kubectl`** already installed and configured
- Local single-node **k3s cluster** already running and reachable
- Local **GitLab shell runner** already installed and later assigned to this project
- **Kompose (!= Compose) was not part of the initial baseline** and was installed later in **Step 05**

### Initial project status / tree

~~~bash
├── diagram.png
├── docker-compose.yml
├── docs.png
├── gateway
│   ├── auth.py
│   ├── conf.py
│   ├── core.py
│   ├── datastructures
│   │   ├── orders.py
│   │   └── users.py
│   ├── Dockerfile
│   ├── exceptions.py
│   ├── __init__.py
│   ├── main.py
│   ├── network.py
│   ├── post_processing.py
│   └── requirements.txt
├── orders
│   ├── Dockerfile
│   ├── init_db.py
│   ├── __init__.py
│   ├── main.py
│   ├── models.py
│   └── requirements.txt
├── README.md
└── users
    ├── auth.py
    ├── datastructures.py
    ├── Dockerfile
    ├── fake
    │   ├── db.py
    │   ├── __init__.py
    │   └── users.json
    ├── __init__.py
    ├── main.py
    ├── requirements.txt
    └── tests
        ├── auth.py
        ├── fake_db.py
        └── __init__.py
~~~

---

## Step 01 - Import GitHub repo into own public GitLab project + local project setup + quick repo inspection

### Create new gitlab project and import github upsteram / original repo into gitlab   

- URL used: https://github.com/DataScientest/gitlab_devops_exams.git
- Mirror repository left unchecked
- Username and Password fields left empty
  Rationale. Filling those optional credentials can break the import; leaving them empty makes the public import work

### Git access setup

Existing GitLab SSH key was reused successfully

~~~bash
$ ssh -T git@gitlab.com
Welcome to GitLab, @<gitlab-username>!
~~~

### Local repo wiring: clone gitlab repo, verify origin + and add upstream pointing     

~~~bash
 
$ git clone git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git
Cloning into 'fastapi-microservices-gitlab-ci-k-8-s'...
remote: Enumerating objects: 78, done.
remote: Total 78 (delta 0), reused 0 (delta 0), pack-reused 78 (from 1)
Receiving objects: 100% (78/78), 219.65 KiB | 1.15 MiB/s, done.
Resolving deltas: 100% (33/33), done.

$ cd fastapi-microservices-gitlab-ci-k-8-s
$ git remote -v
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (fetch)
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (push)

$ git branch --show-current
main

$ git remote add upstream https://github.com/DataScientest/gitlab_devops_exams.git
$ git remote -v
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (fetch)
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (push)
upstream        https://github.com/DataScientest/gitlab_devops_exams.git (fetch)
upstream        https://github.com/DataScientest/gitlab_devops_exams.git (push)

~~~

Result: We have a clean baseline: 
- original upstream GitHub repo imported to GitLab as `fastapi-microservices-gitlab-ci-k-8-s` 
- local clone works
- origin points to your GitLab repo
- upstream points to the DataScientest GitHub repo
- current branch is main

---

### Initial repo inspection - **README +** `docker-compose.yml`

#### Purpose
- Quick orientation only, not a deep code audit
- Identify **the app’s purpose**, **service layout**, **ports**, **build contexts**, and likely **runtime flow** before adding CI/CD automation

#### What the README says about the app
- Small **FastAPI microservices** project built around an **API gateway** pattern
- 3 services total: `gateway`, `users`, `orders`
- **`gateway`** handles routing, authentication, and authorization
- Internal microservices are not meant to be accessed directly; traffic should go through the gateway
- `users` manages user data and CRUD-style operations via a file-based fake database
- `orders` lets authenticated users create and view orders
- Documented local entrypoint: `http://localhost:8001/docs`

#### What the Compose file shows
- 3 FastAPI-based services: `gateway`, `users`, `orders`
- **`gateway`** is the public entrypoint
- Port mapping: `8001:8000`
- `users` and `orders` have no direct host port exposure
- `gateway` depends on `users` and `orders`
- Expected traffic flow: external client -> `gateway` -> internal `users` / `orders`

~~~yaml
services:
    gateway:
        image: baranbartu/k-api-gateway:latest
        command: sh -c "uvicorn main:app --reload --host 0.0.0.0"
        build:
            context: ./gateway
            dockerfile: Dockerfile
        env_file:
            - ./gateway/.env
        ports:
          - 8001:8000
        depends_on:
          - users
          - orders
        volumes:
          - ./gateway:/app

    users:
        image: baranbartu/k-users:latest
        command: sh -c "uvicorn main:app --reload --host 0.0.0.0"
        build:
            context: ./users
            dockerfile: Dockerfile
        env_file:
            - ./users/.env
        volumes:
          - ./users:/app

    orders:
        image: baranbartu/k-orders:latest
        command: sh -c "uvicorn main:app --reload --host 0.0.0.0"
        build:
            context: ./orders
            dockerfile: Dockerfile
        env_file:
            - ./orders/.env
        volumes:
          - ./orders:/app
~~~

#### Implementation-relevant observations
- Each service is built from its own subdirectory: `./gateway`, `./users`, `./orders`
- Each service loads its own `.env` file
- Current image names still point to the upstream namespace: `baranbartu/...`
- Those upstream image names are acceptable for initial local validation, but will need replacement later for exam-specific DockerHub publishing

#### What this suggested for the next steps
- Verify that the repo structure matches the Compose layout
- Verify that Docker Compose can parse the project successfully
- Verify that the gateway comes up on `localhost:8001`
- Treat `users` and `orders` as internal-only services unless later Kubernetes exposure requires otherwise

---

## Step 2 - GitLab CI Smoke Test 

### Create gitlab CI file for initial smoke test

> Info: A local shell runner was chosen for the exam workflow because the project needed direct access to locally installed tools and the existing Kubernetes-capable Ubuntu environment (whcih was all set upo in the previous excercises). An initial untagged pipeline ran on a GitLab-hosted shared runner instead, where Docker was unavailable. The fix was to assign the local project runner and target it explicitly via runner tags. GitLab notes that the shell executor runs jobs directly on the runner host and is less isolated, so this approach is best reserved for trusted projects on owned infrastructure

~~~yaml
# Purpose:
# - verify that GitLab can create and start a pipeline for this project
# - force the job onto the local Ubuntu shell runner
# - confirm that the expected repo checkout and structure are present
# - confirm that required local tools (Docker, Docker Compose, Python) are available
# - validate that docker-compose.yml parses successfully

stages:
  - smoke

smoke_check:
  stage: smoke

  # Important:
  # This tag must match the tag configured on the local project runner.
  # Based on the current runner view, the tag is assumed to be "gitlab".
  tags:
    - gitlab

  script:
    # Show execution context so we can prove which environment ran the job
    - echo "=== basic context ==="
    - whoami
    - pwd
    - git branch --show-current || true

    # Verify the expected repo structure is present
    # - test -f = fail if the path is not a regular file
    # - test -d = fail if the path is not a directory
    - echo "=== repo tree ==="
    - ls -la
    - test -f docker-compose.yml
    - test -d gateway
    - test -d users
    - test -d orders

    # Verify key tools needed for te3h next steps
    - echo "=== tool versions ==="
    - docker --version
    - docker compose version
    - python3 --version

    # Validate that Docker Compose can parse the project file
    # by writing the resolved config to a temporary file.
    # - test -s = fail if the file is missing or empty
    - echo "=== compose validation ==="
    - docker compose config > /tmp/compose-resolved.yml
    - test -s /tmp/compose-resolved.yml

    - echo "Smoke check passed on local shell runner."
~~~

Push file to gitlab to trigger pipeline 

### Evidence - initial CI smoke test passed on the local shell runner

This run confirmed that the pipeline executed on the intended local shell runner and that the project environment had access to Docker, Docker Compose, and Python before proceeding to later build and deployment steps.


![GitLab CI pipeline showing the successful smoke_check job](./evidence/[2026-03-11]-GitLab-CI-Successful-Smoke-Test-Pipeline.png)
*GitLab pipeline view showing the successful `smoke_check` job in the initial `smoke` stage.*


~~~bash
Preparing the "shell" executor
Using Shell (bash) executor...
Getting source from Git repository
Checking out ec9b6e0f as detached HEAD (ref is main)...
...
$ whoami
gitlab-runner
...
$ docker --version
Docker version 29.1.5, build 0e6fee6
...
$ docker compose version
Docker Compose version v5.0.2
...
$ python3 --version
Python 3.12.3
...
$ docker compose config > /tmp/compose-resolved.yml
$ test -s /tmp/compose-resolved.yml
...
$ echo "Smoke check passed on local shell runner."
Smoke check passed on local shell runner.
...
Job succeeded
~~~

---

## Step 03 - Validate the local microservices stack with Docker Compose

### Rationale

Before automating builds, image publishing, Helm packaging, and Kubernetes deployment, the application should first be proven to work locally in its original Docker Compose form. This is the fastest way to confirm that the imported project builds successfully, starts all expected services, and exposes the gateway on the documented local entrypoint.

### Commands

~~~bash
# Start the full 3-service stack locally and rebuild images from the current repo state.
$ docker compose up --build -d
...
[+] Building finished
[+] Running 7/7
 ✔ Image baranbartu/k-orders:latest Built
 ✔ Image baranbartu/k-api-gateway:latest Built
 ✔ Image baranbartu/k-users:latest Built
 ✔ Network fastapi-microservices-gitlab-ci-k-8-s_default Created
 ✔ Container fastapi-microservices-gitlab-ci-k-8-s-users-1 Created
 ✔ Container fastapi-microservices-gitlab-ci-k-8-s-orders-1 Created
 ✔ Container fastapi-microservices-gitlab-ci-k-8-s-gateway-1 Created
~~~

### Result 

The imported FastAPI microservices application built successfully with Docker Compose, started all expected containers, exposed the gateway on `localhost:8001`, and returned both the Swagger UI and the generated OpenAPI document. This provided a local runtime baseline before moving on to CI build, image publishing, Helm, and Kubernetes automation.

### Notes

- The upstream project currently builds images with the original image names from the imported repository. This will be adjusted later for the exam-specific DockerHub publishing flow.

### Evidence

~~~bash
# Confirm that all expected services are running
# => showing all 3 services (`gateway`, `orders`, `users`) in `Up` state, with the gateway published on local port `8001`.*
$ docker compose ps
NAME                                              IMAGE                             STATUS    PORTS
fastapi-microservices-gitlab-ci-k-8-s-gateway-1   baranbartu/k-api-gateway:latest   Up ...    0.0.0.0:8001->8000/tcp
fastapi-microservices-gitlab-ci-k-8-s-orders-1    baranbartu/k-orders:latest        Up ...
fastapi-microservices-gitlab-ci-k-8-s-users-1     baranbartu/k-users:latest         Up ...

# Check the gateway logs for a clean application startup
$ docker compose logs --tail=50 gateway
gateway-1  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
gateway-1  | INFO:     Started reloader process [7] using statreload
gateway-1  | INFO:     Started server process [9]
gateway-1  | INFO:     Waiting for application startup.
gateway-1  | INFO:     Application startup complete.

# Verify that the public FastAPI docs endpoint responds successfully
# (the Swagger UI provides human-readable proof that the gateway is reachable) 
$ curl -I http://localhost:8001/docs
HTTP/1.1 200 OK
server: uvicorn
content-type: text/html; charset=utf-8

# Proof the backend is exposing the OpenAPI endpoint by fetching the generated OpenAPI document
# (provides machine-readable proof that the FastAPI application is exposing its schema correctly)
$ curl -s http://localhost:8001/openapi.json | head -c 300 && echo
{"openapi":"3.0.2","info":{"title":"FastAPI","version":"0.1.0"},"paths":{"/api/login":{"post":{"summary":"Login","operationId":"login_api_login_post" ...
...
~~~

![FastAPI gateway docs reachable locally](./evidence/[2026-03-11]-FastAPI-Swagger-UI_8001_compose.png)
*FastAPI Swagger UI reachable at `http://localhost:8001/docs`, confirming that the gateway is accessible after the local Compose startup.*

---

## Step 04 - Prepare the Kubernetes target environments

### Rationale

Before generating manifests or automating deployments, the cluster should expose the four required target environments: `dev`, `qa`, `staging`, and `prod`. Using Kubernetes namespaces for these environments keeps resources separated within the same cluster and gives the later deployment and Helm steps clear targets.

Note: The local cluster already contained generic namespaces such as `dev`, `staging`, and `prod`. To avoid collisions with unrelated workloads, project-specific namespace names were used instead of reusing the generic ones.

### Commands

~~~bash
# Check that the cluster is reachable and at least one node is ready.
$ kubectl get nodes -o wide
NAME                     STATUS   ROLES           AGE   VERSION  OS-IMAGE             CONTAINER-RUNTIME
mayinx-ideapad-3-17aba7  Ready    control-plane   ...   ...      Ubuntu 24.04.3 LTS   containerd://2.1.5-k3s1  

# Create the 4 required target namespaces in a project-specific and idempotent way 
# (avoids collison + safe to rerun) 
$ for env in dev qa staging prod; do
  ns="fastapi-gitlab-$env"

  # Create the namespace object locally as YAML first, then apply it to the cluster from stdin.
  # --dry-run=client = do not create anything yet; only build the object locally
  # -o yaml          = print that generated namespace object as YAML
  # kubectl apply    = apply the generated YAML to the cluster
  # -f -             = read that YAML not from a file path but from standard input (stdin)    
  kubectl create namespace "$ns" --dry-run=client -o yaml | kubectl apply -f -

  # Labels als Metadaten setzen:
  # - environment=... beschreibt die Zielumgebung
  # - app.kubernetes.io/part-of=... ordnet den Namespace dem Gesamtprojekt zu
  kubectl label namespace "$ns" \
    environment="$env" \
    app.kubernetes.io/part-of=fastapi-gitlab-ci-k8s \
    --overwrite
 done
namespace/fastapi-gitlab-dev created
namespace/fastapi-gitlab-dev labeled
namespace/fastapi-gitlab-qa created
namespace/fastapi-gitlab-qa labeled
namespace/fastapi-gitlab-staging created
namespace/fastapi-gitlab-staging labeled
namespace/fastapi-gitlab-prod created
namespace/fastapi-gitlab-prod labeled
~~~

### Result

The Kubernetes cluster is reachable, and the 4 required target environments (`dev`, `qa`, `staging`, `prod`) now exist as project-specific namespaces:
- `fastapi-gitlab-dev`
- `fastapi-gitlab-qa`
- `fastapi-gitlab-staging`
- `fastapi-gitlab-prod`

 This establishes the deployment targets needed for the next steps: generating Kubernetes manifests from the Compose setup and preparing later environment-specific releases.

 This avoides conflicts with already existing namespaces in the local cluster and establishes clear deployment targets needed for the next steps: 
 - generating Kubernetes manifests from the Compose setup 
 - preparing later environment-specific releases.

### Notes

- The namespace creation command is idempotent because it uses `--dry-run=client -o yaml | kubectl apply -f -`, which makes reruns safe.
- At this stage, only the target environments are prepared. No application resources have been deployed into them yet.
- If the later DockerHub repository is kept public, image pull secrets may not be needed initially. If it is private, a registry secret can be added per namespace in a later step.

### Evidence

~~~bash
# Verify that all required namespaces now exist:
$ kubectl get namespaces
NAME                                 STATUS   AGE
...
fastapi-gitlab-dev                   Active   3s
fastapi-gitlab-prod                  Active   2s
fastapi-gitlab-qa                    Active   3s
fastapi-gitlab-staging               Active   3s
...
~~~

---

## Step 05 - Generate initial Kubernetes manifests from `docker-compose.yml` with Kompose

### Rationale

The exam explicitly requires Kubernetes manifests derived from the Compose setup before moving on to Helm packaging. Kompose was used here as a fast bootstrap tool to translate the existing `docker-compose.yml` into an initial Kubernetes manifest set. This is a strong starting point, even though Kompose conversions are not always fully production-ready and usually need a manual review pass afterwards.

> [!NOTE]
> **Kompose** is a conversion tool that translates a Docker Compose file into initial Kubernetes manifests. It is useful as a fast bootstrap step, but the generated files usually still need manual review before deployment.

### Commands

### Install Kompose

~~~bash
# Install Kompose via the official Linux binary release.
$ curl -L https://github.com/kubernetes/kompose/releases/download/v1.38.0/kompose-linux-amd64 -o kompose

# Make it executable and place it on PATH
$ chmod +x kompose
$ sudo mv ./kompose /usr/local/bin/kompose

# Verify that Kompose is installed and available on PATH.
$ kompose version
1.38.0 (a8f5d1cbd)
~~~

### Convert docker-compose into Kubernetes manifests

~~~bash
# Create a target directory for the generated base manifests.
$ mkdir -p k8s/base

# Convert docker-compose.yml into Kubernetes manifests.
$ kompose convert -f docker-compose.yml -o k8s/base
WARN docker-compose.yml: the attribute `version` is obsolete, it will be ignored
WARN Service "orders" won't be created because 'ports' is not specified
WARN Service "users" won't be created because 'ports' is not specified
INFO Kubernetes file "k8s/base/gateway-service.yaml" created
INFO Kubernetes file "k8s/base/gateway-deployment.yaml" created
INFO Kubernetes file "k8s/base/gateway--env-configmap.yaml" created
INFO Kubernetes file "k8s/base/gateway-cm0-configmap.yaml" created
INFO Kubernetes file "k8s/base/orders-deployment.yaml" created
INFO Kubernetes file "k8s/base/orders--env-configmap.yaml" created
INFO Kubernetes file "k8s/base/orders-cm0-configmap.yaml" created
INFO Kubernetes file "k8s/base/users-deployment.yaml" created
INFO Kubernetes file "k8s/base/users--env-configmap.yaml" created
INFO Kubernetes file "k8s/base/users-cm0-configmap.yaml" created
~~~

### Generated files overview

~~~bash
$ tree k8s/base
.
├── gateway-cm0-configmap.yaml      # ConfigMap generated from gateway mounted content / files
├── gateway-deployment.yaml         # Deployment for the public gateway workload
├── gateway--env-configmap.yaml     # ConfigMap generated from gateway env_file
├── gateway-service.yaml            # Service generated for gateway because ports were defined in Compose
├── orders-cm0-configmap.yaml       # ConfigMap generated from orders mounted content / files
├── orders-deployment.yaml          # Deployment for the internal orders workload
├── orders--env-configmap.yaml      # ConfigMap generated from orders env_file
├── users-cm0-configmap.yaml        # ConfigMap generated from users mounted content / files
├── users-deployment.yaml           # Deployment for the internal users workload
└── users--env-configmap.yaml       # ConfigMap generated from users env_file
~~~

> [!NOTE]
> A **Deployment** is a **Kubernetes workload object** that **manages the desired state of Pods** for an application, for example which container image should run and how many replicas should exist.

> [!NOTE]
> A **Service** is a **Kubernetes networking object** that gives a **stable endpoint to a set of Pods**. In this step, only the `gateway` received a generated Service because only `gateway` exposed ports in the Compose file.

> [!NOTE]
> A **ConfigMap** is a Kubernetes object for **non-secret configuration data**. Kompose generated ConfigMaps here from `env_file` entries and mounted content from the Compose setup.

#### Gateway
- `gateway-deployment.yaml`
  - Deployment for the `gateway` workload
  - In Kubernetes terms, a Deployment manages the desired Pod state for this service
- `gateway-service.yaml`
  - Service for the `gateway`
  - This is the only generated Service because `gateway` was the only Compose service with published ports
- `gateway--env-configmap.yaml`
  - ConfigMap generated from the Compose `env_file` input for `gateway`
- `gateway-cm0-configmap.yaml`
  - Additional ConfigMap generated by Kompose from mounted configuration/content
  - In this project, this appears to come from the Compose-mounted gateway application directory

#### Orders
- `orders-deployment.yaml`
  - Deployment for the `orders` workload
- `orders--env-configmap.yaml`
  - ConfigMap generated from the Compose `env_file` input for `orders`
- `orders-cm0-configmap.yaml`
  - Additional ConfigMap generated from mounted configuration/content
- No `orders-service.yaml` was generated
  - Kompose explicitly warned that no Service was created because no `ports` entry exists for `orders` in the Compose file

#### Users
- `users-deployment.yaml`
  - Deployment for the `users` workload
- `users--env-configmap.yaml`
  - ConfigMap generated from the Compose `env_file` input for `users`
- `users-cm0-configmap.yaml`
  - Additional ConfigMap generated from mounted configuration/content
- No `users-service.yaml` was generated
  - Kompose explicitly warned that no Service was created because no `ports` entry exists for `users` in the Compose file

### Result

Kompose successfully generated an initial Kubernetes manifest set from the existing Compose setup. The conversion produced Deployments for all three application services, a Service for the public `gateway`, and ConfigMaps for environment/configuration inputs. This established the first Kubernetes-native baseline for the project.

### Notes

- Kompose is a bootstrap/conversion tool, not a guarantee of final production-ready manifests.
- The conversion warning about the obsolete Compose `version` field is non-blocking but worth cleaning up later.
- The missing `users` and `orders` Services are an expected follow-up item and should be reviewed before deployment, especially if the gateway needs stable in-cluster service discovery for those internal backends.

### Evidence

~~~bash
# created k8s files
$ ls -al k8s/base
...
-rw-r--r-- 1 ... ...   203 ... gateway--env-configmap.yaml
-rw-r--r-- 1 ... ... 16214 ... gateway-cm0-configmap.yaml
-rw-r--r-- 1 ... ...  1126 ... gateway-deployment.yaml
-rw-r--r-- 1 ... ...   337 ... gateway-service.yaml
-rw-r--r-- 1 ... ...   114 ... orders--env-configmap.yaml
-rw-r--r-- 1 ... ...  2633 ... orders-cm0-configmap.yaml
-rw-r--r-- 1 ... ...  1033 ... orders-deployment.yaml
-rw-r--r-- 1 ... ...   111 ... users--env-configmap.yaml
-rw-r--r-- 1 ... ...  5678 ... users-cm0-configmap.yaml
-rw-r--r-- 1 ... ...  1023 ... users-deployment.yaml

# Missing `users` and `orders` Services
$ kompose convert -f docker-compose.yml -o k8s/base
...
WARN Service "orders" won't be created because 'ports' is not specified
WARN Service "users" won't be created because 'ports' is not specified
INFO Kubernetes file "k8s/base/gateway-service.yaml" created
INFO Kubernetes file "k8s/base/gateway-deployment.yaml" created
...
INFO Kubernetes file "k8s/base/orders-deployment.yaml" created
...
INFO Kubernetes file "k8s/base/users-deployment.yaml" created
...

~~~

---

## Step 06 - Complete the missing internal Services and perform the first Kubernetes deployment attempt in `fastapi-gitlab-dev`

### Rationale

- The Kompose-generated base manifests inm Step 05 created a `Service` only for `gateway` and not for the inetrnal backend `users` + `orders`, because `gateway` was the only Compose service with published ports. 

- At the same time, the gateway configuration expects to reach those internal backends by stable in-cluster service names as `http://users:8000` and `http://orders:8000`:

~~~bash
# gateway/.env (injected in docker-compose.yml)
USERS_SERVICE_URL=http://users:8000
ORDERS_SERVICE_URL=http://orders:8000
~~~

~~~yml
# docker-compose.yml

# The gateway is published as `8001:8000` in Compose and included env-vars 
# for users- + orders-service-urls from gateway/.env, that point each to 8000:
# - Application / container port = `8000`
# - Gateway host port in Compose = `8001`
# - Internal backend service port expected by the gateway = `8000`
services:
    gateway:
        image: baranbartu/k-api-gateway:latest
        # ...
        env_file:
            - ./gateway/.env
        ports:
          - 8001:8000
        depends_on:
          - users
          - orders
    # ...
~~~

- So the `users` and `orders` Pods also need Kubernetes `Service` objects with stable in-cluster Service names, even though they are not meant to be exposed outside the cluster. The goal here is internal service discovery, not public exposure.

- The next steps are therefore to:
  - deploy the generated manifests into the `fastapi-gitlab-dev` namespace
  - create the missing internal Services
  - check whether the first Kubernetes-based deployment attempt actually starts successfully
  - and, if not, capture the failure mode for the corrective step in Step 07

### Deploy the Kompose-generated base manifests into `fastapi-gitlab-dev` with `kubectl apply`

> [!NOTE]
> `kubectl apply` creates or updates Kubernetes resources from YAML manifests. It is the standard manifest-driven workflow for managing application resources in a cluster. 
> Applying the manifests deploys the declared Kubernetes resources into the local k3s cluster, scoped to the fastapi-gitlab-dev namespace. The YAML files in the repository are the declarative source of truth; the live Deployments, Services, ConfigMaps, Pods, and ReplicaSets are created inside the cluster.

~~~bash
# Apply the generated base manifests into the dev namespace.
$ kubectl apply -n fastapi-gitlab-dev -f k8s/base
~~~

### Generate the missing internal Service manifests with `kubectl expose` 

> [!NOTE]
> `kubectl expose` creates a Kubernetes Service from an existing resource such as a Deployment. It reuses the resource selector to create a stable network endpoint for the Pods behind it.
> `kubectl expose ... --dry-run=client -o yaml >` does not deploy anything yet. It only generates Service manifests and saves them in the repo.

~~~bash
# Generate a Service manifest for the users Deployment.
# kubectl expose = create a Service from an existing Deployment
# --port         = Service port exposed inside the cluster
# --target-port  = container port inside the target Pods
# --dry-run      = generate only, do not create yet
# -o yaml        = print the generated Service as YAML
# -n             = use the fastapi-gitlab-dev namespace
$ kubectl expose deployment users \
  --name=users \
  --port=8000 \
  --target-port=8000 \
  --dry-run=client \
  -o yaml \
  -n fastapi-gitlab-dev > k8s/base/users-service.yaml

# Generate a Service manifest for the orders Deployment.
$ kubectl expose deployment orders \
  --name=orders \
  --port=8000 \
  --target-port=8000 \
  --dry-run=client \
  -o yaml \
  -n fastapi-gitlab-dev > k8s/base/orders-service.yaml
~~~

### Apply the missing internal Services

~~~bash
# Apply the newly generated internal Service manifests.
$ kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/users-service.yaml \
  -f k8s/base/orders-service.yaml
~~~

### Verify rollout and resource state

~~~bash
# Show all workload and networking resources in the dev namespace.
$ kubectl get all -n fastapi-gitlab-dev

# Check the rollout status of all 3 Deployments.
# A failed rollout here is still valuable evidence for the next corrective step.
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev

# Inspect the gateway logs.
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=50
~~~

### Initial local access verification attempt

We utilize kubectl port-forward for a first attempt to access the gateway locally through Kubernetes:

> [!NOTE]
> `kubectl port-forward` creates a temporary local tunnel to a Pod or Service inside the cluster. This is useful for quick testing without changing the Service type.

~~~bash
# First access attempt during the initial deployment phase:
# forward local port 8001 to the gateway Service and then test the docs endpoint.
$ kubectl port-forward -n fastapi-gitlab-dev service/gateway 8001:8000
~~~

In a second terminal:

~~~bash
$ curl -I http://localhost:8001/docs
~~~

- **This attempt did not provide a reliable Kubernetes success proof yet.** 
  - During Step 06, the rollout had not actually succeeded, and the old Docker Compose stack was still bound to local port `8001`. 
  - A successful `curl` on that port could therefore have hit the still-running Compose gateway instead of the Kubernetes deployment.

- **The final successful Kubernetes access verification is documented in Step 07.**

- **At this point, the missing internal Services had been added successfully, but the deployment still could not be treated as functionally running because the Pods had not started cleanly yet.**

### Result

- 1. The first Kubernetes deployment attempt into `fastapi-gitlab-dev` successfully created the expected ConfigMaps, Deployments, and Services, including the newly added internal `users` and `orders` Services. 
- 2. **However, the Pods did not start successfully. The workloads failed with `ErrImagePull` / `ImagePullBackOff`**.
  - In Kubernetes, `ImagePullBackOff` means the kubelet could not pull the referenced container image and keeps retrying with increasing backoff. 
  - This suggests, **that the immediate blocker is image availability** rather than missing Kubernetes object definitions.
  - This needs to be fied in Step 07.

### Notes

- The internal `users` and `orders` Services were not generated by Kompose because those services had no published `ports` entries in the original Compose file.
- Generating the missing Services with `kubectl expose ... --dry-run=client -o yaml` keeps the result reproducible and stores the manifests back into the repository.
- `kubectl port-forward` is a temporary local access method for validation; it does not change the actual Service type in the cluster.

- The first rollout failure was caused by the upstream `baranbartu/...` image references not being pullable by the local k3s cluster.
- The corrective image publication, manifest patching, and successful redeployment are documented in Step 07.

### Evidence

~~~bash
# Base manifests applied into the dev namespace
$ kubectl apply -n fastapi-gitlab-dev -f k8s/base
configmap/gateway--env created
configmap/gateway-cm0 created
deployment.apps/gateway created
service/gateway created
configmap/orders--env created
configmap/orders-cm0 created
deployment.apps/orders created
configmap/users--env created
configmap/users-cm0 created
deployment.apps/users created

# Missing internal Services created from Deployments
$ kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/users-service.yaml \
  -f k8s/base/orders-service.yaml
service/users created
service/orders created

# Resources visible in the dev namespace after the first deployment attempt
$ kubectl get all -n fastapi-gitlab-dev
NAME                           READY   STATUS             RESTARTS   AGE
pod/gateway-...                0/1     ImagePullBackOff   0          ...
pod/orders-...                 0/1     ImagePullBackOff   0          ...
pod/users-...                  0/1     ImagePullBackOff   0          ...

NAME              TYPE        CLUSTER-IP      PORT(S)    AGE
service/gateway   ClusterIP   ...             8001/TCP   ...
service/orders    ClusterIP   ...             8000/TCP   ...
service/users     ClusterIP   ...             8000/TCP   ...

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/gateway   0/1     1            0           ...
deployment.apps/orders    0/1     1            0           ...
deployment.apps/users     0/1     1            0           ...

# Pod pull failure evidence
$ kubectl describe pod orders-... -n fastapi-gitlab-dev
...
Image:         baranbartu/k-orders:latest
State:         Waiting
  Reason:      ErrImagePull
Events:
  ...
  Failed to pull image "baranbartu/k-orders:latest": pull access denied, repository does not exist or may require authorization
  ...
  Error: ImagePullBackOff
~~~

---

## Step 07 - Publish user-owned images to DockerHub, fix the generated Deployment manifests, and validate the successful dev deployment

### Rationale

- Step 06 showed that the Kubernetes objects could be created successfully, but the Pods did not start (see `ImagePullBackOff`). 

- **The first blocker was the image source:**
  - the generated Deployment manifests (see `k8s/base/(gateway|orders|users)-deployment.yaml`) still pointed to upstream image names such as `baranbartu/k-api-gateway:latest`
  - the local k3s cluster could not pull those images successfully
  - therefore, the images first had to be published under a **user-owned Docker Hub namespace**

- **After that, a second blocker became visible:**
  - the Kompose-generated `*-cm0` ConfigMap mounts were mounted onto `/app`
  - that mount hid the application code that was already baked into the Docker images
  - as a result, Python modules such as `datastructures` and `fake` could no longer be imported at runtime

So the way to go here is:
  1. Publish the locally built images to Docker Hub
  2. Update the image references in the 3 Deployment manifests (`k8s/base/(gateway|orders|users)-deployment.yaml`)
  3. Remove the broken `/app` ConfigMap mount blocks from those manifests
  4. Re-apply the corrected Deployments
  5. Verify that the dev deployment now runs successfully

> [!NOTE]
> `ImagePullBackOff` means Kubernetes cannot pull the referenced image and keeps retrying with increasing backoff.

> [!NOTE]
> The local Docker Compose build and the local k3s cluster do not automatically share images. Even though Docker had already built the images locally, k3s still tried to pull them by image name.

### Inspect the current k8s image references and local images created by docker compose

Before changing anything, we verify the mismatch explicitly by comparing   
- ... what the Kubernetes Deployment files currently reference
- ... what images actually exist locally after the Compose build

~~~bash
# Show the image references currently used by the generated k8s-Deployments manifests.
$ grep -R "image:" -n k8s/base/*deployment.yaml
k8s/base/gateway-deployment.yaml:33:          image: baranbartu/k-api-gateway:latest
k8s/base/orders-deployment.yaml:33:          image: baranbartu/k-orders:latest
k8s/base/users-deployment.yaml:33:          image: baranbartu/k-users:latest

# Show the locally available images after the successful Docker Compose build.
$ docker images | grep -E 'baranbartu/k-(api-gateway|users|orders)'
baranbartu/k-api-gateway   latest   ...
baranbartu/k-users         latest   ...
baranbartu/k-orders        latest   ...
~~~

**This makes the first blocker visible:**
- While the local Docker daemon already contains the correct images (built earlier via Docker Compose) - the k8s-manifests still reference the old upstream images (`baranbartu/...`) 
- Therefore Kubernetes tries to pull those upstream image names that the cluster could not pull successfully; this ultimately caused the `ImagePullBackOff`-Issue from Step 06
- That is why the next step is to retag and publish them under the user-owned Docker Hub namespace.

### Publish the local images to DockerHub

Now that the mismatch is visible, the locally built images must be retagged for the user-owned Docker Hub namespace and pushed there.

> [!NOTE]
> `docker login` authenticates the Docker client against Docker Hub.  
> `docker tag` creates a new image reference that points to an existing local image.  
> `docker push` uploads that image reference to Docker Hub.

~~~bash
# Authenticate to Docker Hub.
$ docker login

# Retag the locally built images for the user-owned Docker Hub namespace.
$ docker tag baranbartu/k-api-gateway:latest mayinx/fastapi-gitlab-gateway:dev1
$ docker tag baranbartu/k-users:latest mayinx/fastapi-gitlab-users:dev1
$ docker tag baranbartu/k-orders:latest mayinx/fastapi-gitlab-orders:dev1

# Push the images to Docker Hub.
$ docker push mayinx/fastapi-gitlab-gateway:dev1
$ docker push mayinx/fastapi-gitlab-users:dev1
$ docker push mayinx/fastapi-gitlab-orders:dev1
~~~

After this, the images are no longer available only on the local Docker host.  
They are now available from Docker Hub under the user-owned namespace and can be referenced from the Kubernetes Deployment manifests in the next correction step.

### K8s-Deloyment manifest correction 1 - replace the image references in the 3 Deployment files

The generated k8s-Deployment manifests in `k8s/base/` still point to the old upstream images - and not to newly pushed Docker Hub images. These image references must now be updated.

Affected files:
- `k8s/base/gateway-deployment.yaml`
- `k8s/base/users-deployment.yaml`
- `k8s/base/orders-deployment.yaml`

#### Example: `k8s/base/gateway-deployment.yaml`

**Old image reference:**

~~~yaml
image: baranbartu/k-api-gateway:latest
~~~

**New image refrence:**

~~~yaml
image: mayinx/fastapi-gitlab-gateway:dev1
~~~

#### The same pattern must be applied to the other 2 files

In `k8s/base/users-deployment.yaml`:

~~~yaml
image: baranbartu/k-users:latest
~~~

becomes:

~~~yaml
image: mayinx/fastapi-gitlab-users:dev1
~~~

In `k8s/base/orders-deployment.yaml`:

~~~yaml
image: baranbartu/k-orders:latest
~~~

becomes:

~~~yaml
image: mayinx/fastapi-gitlab-orders:dev1
~~~

### K8s-Deloyment manifest correction 2 - remove the broken `/app` ConfigMap mounts

After the image references are fixed and the Deployments are re-applied, a second blocker becomes visible in the application logs. 

Check the logs again:

~~~bash
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
~~~

The output of those commands contains the relevant hints:

- `gateway`: `ModuleNotFoundError: No module named 'datastructures'`
- `users`: `ModuleNotFoundError: No module named 'fake'`
- `orders`: starts successfully

This shows that the image can now be pulled, but parts of the application can still not start correctly.

The cause is the Kompose-generated `*-cm0` mount logic:
- a ConfigMap is mounted onto `/app`
- but `/app` is exactly where the application code already exists inside the Docker image
- the mount therefore hides that baked-in code at runtime

So the `*-cm0` mount blocks must be removed from the 3 Deployment manifests:

#### What must stay and what must go

This means:

- We keep the `envFrom` section that references:
  - `gateway--env`
  - `users--env`
  - `orders--env`

- And we need to remove:
  - the `volumeMounts` block that mounts `/app`
  - the matching `volumes` block that references:
    - `gateway-cm0`
    - `users-cm0`
    - `orders-cm0`

In the generated Deployment file, the `volumeMounts` block for `/app` and the matching `volumes` block must be removed.

~~~yaml
containers:
  - args:
      - sh
      - -c
      - uvicorn main:app --reload --host 0.0.0.0
    envFrom:
      - configMapRef:
          name: gateway--env
    image: mayinx/fastapi-gitlab-gateway:dev1
    name: gateway
    volumeMounts:
      - mountPath: /app
        name: gateway-cm0
volumes:
  - configMap:
      name: gateway-cm0
    name: gateway-cm0
~~~

The corrected structure:

~~~yaml
containers:
  - args:
      - sh
      - -c
      - uvicorn main:app --reload --host 0.0.0.0
    envFrom:
      - configMapRef:
          name: gateway--env
    image: mayinx/fastapi-gitlab-gateway:dev1
    name: gateway
~~~

#### The same cleanup must be applied to all 3 Deployment files

Namely:

- `k8s/base/gateway-deployment.yaml`
- `k8s/base/users-deployment.yaml`
- `k8s/base/orders-deployment.yaml`

In each file we need to:

- **keep** the `envFrom` section that points to the corresponding `*-env` ConfigMap
- **keep** the container definition itself (`args`, `image`, `name`, and ports where present)
- **remove** the `volumeMounts` block that mounts `/app`
- **remove** the matching top-level `volumes` block that references the corresponding `*-cm0` ConfigMap

This cleanup is necessary because the application code is already part of the Docker image.  
Mounting the generated `*-cm0` ConfigMap onto `/app` overlays that directory and hides the packaged application files.


### Verify the corrected Deployment manifests before re-applying

Before re-applying the Deployments, one short sanity check is in order:
- The `image:` lines should now point to the user-owned Docker Hub images
- The broken `*-cm0` mount blocks should be gone from the files

~~~bash
# Check that the Deployment manifests now point to the correct Docker Hub images.
$ grep -R "image:" -n k8s/base/*deployment.yaml
k8s/base/gateway-deployment.yaml:...:          image: mayinx/fastapi-gitlab-gateway:dev1
k8s/base/orders-deployment.yaml:...:          image: mayinx/fastapi-gitlab-orders:dev1
k8s/base/users-deployment.yaml:...:           image: mayinx/fastapi-gitlab-users:dev1

# Optional: inspect the cleaned Deployment files manually.
$ sed -n '1,220p' k8s/base/gateway-deployment.yaml
$ sed -n '1,220p' k8s/base/users-deployment.yaml
$ sed -n '1,220p' k8s/base/orders-deployment.yaml
~~~

At this point, the old upstream image references are gone and the k8s-Deployment files now reflect the intended corrected state.

### Redeploy the patched Deployments

~~~bash
# Re-apply the patched Deployments into the dev namespace.
$ kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/gateway-deployment.yaml \
  -f k8s/base/users-deployment.yaml \
  -f k8s/base/orders-deployment.yaml
~~~

### Verify rollout success

~~~bash
# Wait for the corrected rollout to finish.
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev

# Inspect the resource state.
$ kubectl get all -n fastapi-gitlab-dev
~~~

### Verify healthy runtime logs

~~~bash
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
~~~

Expected result:
- all 3 services start cleanly
- no `ModuleNotFoundError`
- `gateway` and `users` show `Application startup complete`
- `orders` shows successful Tortoise ORM startup


### Verify Kubernetes access through the gateway

After rollout and log validation, the application should also be checked from the outside through the Kubernetes deployment itself.

> [!NOTE]
> As mentioned earlier, `kubectl port-forward` creates a temporary local tunnel from the workstation into the cluster. Here it is used only for local verification, because the cluster is not exposed through a public ingress or NodePort.

~~~bash
# Forward local port 9001 to the gateway Deployment inside the dev namespace.
$ kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
~~~

In a second terminal:

~~~bash
# Verify that the FastAPI docs endpoint is reachable through the Kubernetes deployment.
$ curl -I http://localhost:9001/docs
HTTP/1.1 200 OK
server: uvicorn
content-type: text/html; charset=utf-8
~~~

![FastAPI gateway docs reachable through Kubernetes](./evidence/[2026-03-16]-FastAPI-Swagger-UI_9001_k8s.png)
*FastAPI Swagger UI reachable at `http://localhost:9001/docs`, confirming that the gateway is accessible through the Kubernetes deployment.*


### Verify authenticated API interaction through the Kubernetes deployment

To validate not only reachability but also functionally, we issue API calls to prove the gateway can process a login request and that an authenticated endpoint behind the gateway responds successfully:

~~~bash
# 1) Request a JWT access token through the gateway login endpoint.
$ curl -s \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"username":"admin","password":"a"}' \
  http://localhost:9001/api/login
{"access_token":"<redacted-token>","token_type":"bearer"}

# 2) Use that token to call a protected endpoint through the same gateway.
$ curl -s \
  -H "Authorization: Bearer <redacted-token>" \
  http://localhost:9001/api/users
[
  {
    "id": 1,
    "username": "admin",
    "email": "admin@baran.com",
    "full_name": "Admin Admin",
    "user_type": "admin",
    "hashed_password": "...",
    "created_by": 1
  },
  {
    "id": 2,
    "username": "baranbartu",
    "email": "baran@baran.com",
    "full_name": "Baran Bartu Demirci",
    "user_type": "default",
    "hashed_password": "...",
    "created_by": 1
  }
  ...
]
~~~

This proves:
- the gateway is reachable through Kubernetes
- authentication via `/api/login` works
- authenticated API access via `/api/users` works through the Kubernetes deployment

This is the final functional proof for the dev deployment in this step:
- the Pods are running
- the services start cleanly
- the gateway is reachable through Kubernetes
- authenticated API interaction works through the deployment

### Result

**The dev deployment now works successfully on the local k3s cluster.**

This was achieved by:

- publishing the application images under a user-owned Docker Hub namespace
- manually replacing the old upstream image references in the Deployment manifests
- manually removing the broken Kompose-generated `/app` ConfigMap mounts
- re-applying the corrected Deployment manifests
- validating the application through rollout checks, runtime logs, and local port-forward access

At the end of this step, `gateway`, `users`, and `orders` all run successfully in `fastapi-gitlab-dev`, and the gateway responds correctly through Kubernetes on the forwarded local port.

### Notes

- The generated `*-env` ConfigMaps were kept, because they provide the runtime environment variables the services still need.
- Only the Kompose-generated `*-cm0` `/app` mounts were removed, because they overlaid and hid the application code already baked into the Docker images.
- The old Docker Compose stack was stopped afterwards with `docker compose down` to avoid local port confusion during Kubernetes-based verification.
- This step still belongs to the manifest-based Kubernetes phase. The Helm packaging phase begins afterwards in Step 08.

### Evidence

#### 1st Blocker + Correction (image-references in k8s Deployment files)

~~~bash
# Before the manual correction, the generated Deployment manifests still pointed
# to the upstream image names from the imported project.
$ grep -R "image:" -n k8s/base/*deployment.yaml
k8s/base/gateway-deployment.yaml:...:          image: baranbartu/k-api-gateway:latest
k8s/base/orders-deployment.yaml:...:          image: baranbartu/k-orders:latest
k8s/base/users-deployment.yaml:...:          image: baranbartu/k-users:latest

# The corresponding images did exist locally from the earlier Docker Compose build,
# but only under the upstream names.
$ docker images | grep -E 'baranbartu/k-(api-gateway|users|orders)'
baranbartu/k-api-gateway   latest   ...
baranbartu/k-users         latest   ...
baranbartu/k-orders        latest   ...

# Docker Hub images successfully pushed
$ docker push mayinx/fastapi-gitlab-gateway:dev1
...
dev1: digest: sha256:e3de0aa11789b15090a3bd725f0e742e573bac3137b5c22a8ebdf245385b6a6a size: 856

$ docker push mayinx/fastapi-gitlab-users:dev1
...
dev1: digest: sha256:26f12ea405237ff942eab4d3a035250430af32f4c0ea3a1dc716281543befecf size: 856

$ docker push mayinx/fastapi-gitlab-orders:dev1
...
dev1: digest: sha256:4e0a4dd91445fa7c99d39b127001b6b4533c050f61a5f5883bc17e72d41c0837 size: 856

# Inspect patched image references
# After the manual manifest correction, the Deployment files now point
# to the user-owned Docker Hub images.
$ grep -R "image:" -n k8s/base/*deployment.yaml
k8s/base/gateway-deployment.yaml:33:          image: mayinx/fastapi-gitlab-gateway:dev1
k8s/base/orders-deployment.yaml:33:          image: mayinx/fastapi-gitlab-orders:dev1
k8s/base/users-deployment.yaml:33:          image: mayinx/fastapi-gitlab-users:dev1
~~~

#### 2nd Blocker + Correction (`/app` mount cleanup / Kompose generated *-cm0 ConfigMaps)

~~~bash
# After the image source issue was fixed, a second blocker became visible:
# the Kompose-generated /app mounts hid code already baked into the images.
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=50
...
ModuleNotFoundError: No module named 'datastructures'

$ kubectl logs deployment/users -n fastapi-gitlab-dev --tail=50
...
ModuleNotFoundError: No module named 'fake'

# After removing the broken /app mount blocks, the Deployments no longer
# reference the Kompose-generated *-cm0 ConfigMaps.
$ grep -R "cm0" -n k8s/base/*deployment.yaml
# no output
~~~

#### Successful rollout after fixes

~~~bash
# Successful rollout after image correction and /app mount cleanup
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
deployment "gateway" successfully rolled out

$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
deployment "users" successfully rolled out

$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev
deployment "orders" successfully rolled out

# Clean runtime logs
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [7] using statreload
INFO:     Started server process [9]
INFO:     Waiting for application startup.
INFO:     Application startup complete.

$ kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [7] using statreload
INFO:     Started server process [9]
INFO:     Waiting for application startup.
INFO:     Application startup complete.

$ kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [7] using statreload
INFO:     Started server process [9]
INFO:     Waiting for application startup.
INFO:     Tortoise-ORM startup
...
INFO:     Application startup complete.

# Successful Kubernetes access verification
$ curl -I http://localhost:9001/docs
HTTP/1.1 200 OK
server: uvicorn
content-type: text/html; charset=utf-8
~~~

----

## Step 08 - Scaffold a minimal Helm chart from the working Kubernetes manifest snapshot

### Rationale

The exam requires not only Kubernetes manifests, but also the associated Helm chart. At this stage, a full parameterized multi-service Helm chart would have been unnecessary complexity. The safer and faster approach was to start from the already working Kubernetes manifest set and wrap that state in a minimal Helm chart first.

To make that possible, the current known-good dev manifests were frozen into `k8s/final-dev-snapshot/`. This "snapshot" is simply a stable copy of the manifests that were already proven to work after the DockerHub image fix and the `/app` ConfigMap mount hotfix.

The goal of this step was therefore:

- create a Helm chart scaffold
- remove the default example templates from that scaffold
- copy the known-good manifests into the chart
- verify that the resulting chart is structurally valid before attempting a Helm-based installation

> [!NOTE]
> **Helm** is the package manager for Kubernetes. A **chart** is a packaged set of Kubernetes resources, and a **release** is one installed instance of that chart in a cluster.

> [!NOTE]
> In this project, the first Helm chart is intentionally minimal. Instead of parameterizing everything immediately, the chart is built from the already working Kubernetes manifest set first. This reduces risk and gives a stable baseline before later Helm improvements such as values-driven image tags or replica counts.

> [!NOTE]
> `helm create` generates a starter chart with common example files and directories. Those defaults are useful as a scaffold, but in this project they did not reflect the real 3-service application structure. The chart was therefore reduced to the minimal set needed for the working application manifests.

> [!NOTE]
> The `k8s/final-dev-snapshot/` directory is not a Kubernetes feature. In this project, it simply means: a frozen copy of the currently trusted, working manifest set, used as a stable input for the first Helm chart.

### Create the Helm chart scaffold

~~~bash
# Check that Helm is installed and available on PATH.
$ helm version
version.BuildInfo{Version:"v3.20.0", ...}

# Create the charts directory if it does not exist yet.
$ mkdir -p charts

# Generate a starter Helm chart scaffold.
# This creates standard chart files such as Chart.yaml, values.yaml, and templates/.
$ helm create charts/fastapi-gitlab
Creating charts/fastapi-gitlab
~~~

### Freeze the currently working manifest set

~~~bash
# Create a stable copy of the currently working manifests.
$ mkdir -p k8s/final-dev-snapshot

# Copy the known-good deployment, service, and env ConfigMap manifests.
$ cp k8s/base/gateway-deployment.yaml k8s/final-dev-snapshot/
$ cp k8s/base/users-deployment.yaml k8s/final-dev-snapshot/
$ cp k8s/base/orders-deployment.yaml k8s/final-dev-snapshot/
$ cp k8s/base/gateway-service.yaml k8s/final-dev-snapshot/
$ cp k8s/base/users-service.yaml k8s/final-dev-snapshot/
$ cp k8s/base/orders-service.yaml k8s/final-dev-snapshot/
$ cp k8s/base/gateway--env-configmap.yaml k8s/final-dev-snapshot/
$ cp k8s/base/users--env-configmap.yaml k8s/final-dev-snapshot/
$ cp k8s/base/orders--env-configmap.yaml k8s/final-dev-snapshot/
~~~

### Replace the default Helm example templates with the working manifests

**Rationale:** The files generated by `helm create` are generic example templates for a starter application. They do not match the actual 3-service FastAPI project and would add extra Kubernetes objects that are unrelated to the working application state.

The safer approach here is therefore:
- keep the Helm chart scaffold itself
- remove the default example templates
- copy the already working manifests into `templates/`
- validate the resulting chart before installing it

~~~bash
# Remove Helm's default example templates.
# These belong to a generic starter app, not to the real 3-service project.
$ rm -f charts/fastapi-gitlab/templates/deployment.yaml \
      charts/fastapi-gitlab/templates/service.yaml \
      charts/fastapi-gitlab/templates/serviceaccount.yaml \
      charts/fastapi-gitlab/templates/hpa.yaml \
      charts/fastapi-gitlab/templates/ingress.yaml \
      charts/fastapi-gitlab/templates/httproute.yaml \
      charts/fastapi-gitlab/templates/NOTES.txt

$ rm -rf charts/fastapi-gitlab/templates/tests

# Copy the known-good manifests into the Helm chart templates directory.
$ cp k8s/final-dev-snapshot/*.yaml charts/fastapi-gitlab/templates/
~~~

### Inspect and validate the chart structure

~~~bash
# Inspect the chart structure after replacing the default templates.
$ tree -L 2 charts/fastapi-gitlab
charts/fastapi-gitlab
├── charts
├── Chart.yaml
├── templates
│   ├── gateway-deployment.yaml
│   ├── gateway--env-configmap.yaml
│   ├── gateway-service.yaml
│   ├── _helpers.tpl
│   ├── orders-deployment.yaml
│   ├── orders--env-configmap.yaml
│   ├── orders-service.yaml
│   ├── users-deployment.yaml
│   ├── users--env-configmap.yaml
│   └── users-service.yaml
└── values.yaml

# Lint the chart to verify that it is structurally valid.
$ helm lint charts/fastapi-gitlab
==> Linting charts/fastapi-gitlab
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
~~~

### Result

A minimal Helm chart scaffold now exists for the working multi-service application. The default example templates were removed, the known-good manifests were copied into the chart, and `helm lint` confirmed that the resulting chart is well-formed.

This established a safe baseline for the next step: rendering and installing the chart into a separate namespace as a real Helm-managed release.

### Notes

- This first Helm chart is intentionally minimal and not yet strongly parameterized.
- The goal of this step was packaging and validation, not advanced chart design.
- The remaining `_helpers.tpl` and `values.yaml` files are still part of the Helm scaffold, even though the copied manifests do not yet use them directly.
- The `icon is recommended` message from `helm lint` is informational only and did not block chart validation.
- At this stage, the chart still packages a known-good static manifest set. The later values-driven image parameterization for CI-based deployments is introduced in Step 10.


### Evidence

~~~bash
# Helm available locally
$ helm version
version.BuildInfo{Version:"v3.20.0", ...}

# Chart scaffold created successfully
$ helm create charts/fastapi-gitlab
Creating charts/fastapi-gitlab

# Final chart structure after replacing default templates
$ tree -L 2 charts/fastapi-gitlab
charts/fastapi-gitlab
├── charts
├── Chart.yaml
├── templates
│   ├── gateway-deployment.yaml
│   ├── gateway--env-configmap.yaml
│   ├── gateway-service.yaml
│   ├── _helpers.tpl
│   ├── orders-deployment.yaml
│   ├── orders--env-configmap.yaml
│   ├── orders-service.yaml
│   ├── users-deployment.yaml
│   ├── users--env-configmap.yaml
│   └── users-service.yaml
└── values.yaml

# Chart validated successfully
$ helm lint charts/fastapi-gitlab
==> Linting charts/fastapi-gitlab
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
~~~

---

## Step 09 - Render, install, and validate the Helm chart in `fastapi-gitlab-qa`

### Rationale

- After Step 08, a minimal Helm chart already existed for the working application manifests.

- The next goal was to prove that this chart could actually be used as a real Helm-managed package, not just as a copied directory structure.

- The first Helm-managed installation was intentionally performed in fastapi-gitlab-qa, not in fastapi-gitlab-dev, so that the already validated dev deployment could remain untouched while Helm was proven in a separate namespace.

- To make that work reliably, a few normal preparation steps were required first:
  - ensure that Helm uses a valid kubeconfig instead of falling back to localhost:8080
  - remove hardcoded namespace lines from copied templates so the chart can be installed into a different target namespace such as fastapi-gitlab-qa
  - remove generated status: sections from copied Service manifests, because those belong to live Kubernetes objects, not to installable source manifests

- The goal of this step was therefore to:
  - prepare the chart for namespace-agnostic installation
  - render the chart locally with helm template
  - install it into fastapi-gitlab-qa as a Helm release
  - verify rollout and application access in QA

> [!NOTE]
> `helm template` renders chart templates locally without installing them. This is useful as a safe inspection step before applying anything to the cluster.

> [!NOTE]
> `helm install` creates a Helm release from a chart. In this project, the release name `fastapi-gitlab-qa` was installed into the Kubernetes namespace `fastapi-gitlab-qa`.

### Prepare a kubeconfig for Helm

~~~bash
# Create the standard kubeconfig directory for the current user.
$ mkdir -p ~/.kube

# Export the current kubectl config in raw form into ~/.kube/config.
# --raw ensures that certificate and auth data are written in fully usable form.
$ kubectl config view --raw > ~/.kube/config

# Restrict kubeconfig file permissions to the current user.
$ chmod 600 ~/.kube/config

# Point Helm explicitly to that kubeconfig for the current shell session.
$ export KUBECONFIG=~/.kube/config

# Verify that Helm and kubectl now both see the cluster correctly.
$ helm version
$ kubectl cluster-info
~~~

### Prepare the chart templates for namespace-agnostic installation

~~~bash
# Check whether any copied templates still contain a hardcoded namespace.
$ grep -R "namespace:" -n charts/fastapi-gitlab/templates

# Remove hardcoded 'fastapi-gitlab-dev' namespace lines from the copied templates.
# The Helm install target namespace should be controlled by the release command, not baked into the manifest files.
$ sed -i '/^[[:space:]]*namespace: fastapi-gitlab-dev$/d' charts/fastapi-gitlab/templates/*.yaml

# Remove generated status blocks from copied Service manifests.
# status: belongs to live cluster objects and should not be kept in installable source manifests.
$ sed -i '/^status:$/,$d' charts/fastapi-gitlab/templates/users-service.yaml
$ sed -i '/^status:$/,$d' charts/fastapi-gitlab/templates/orders-service.yaml
~~~

### Render the chart locally before installation

~~~bash
# Render the chart locally into a single YAML file without installing it.
# -n fastapi-gitlab-qa sets the target namespace context for the render.
$ helm template fastapi-gitlab-qa charts/fastapi-gitlab -n fastapi-gitlab-qa > /tmp/fastapi-gitlab-rendered.yaml

# Verify that no hardcoded namespace lines remain in the rendered output.
$ grep -n "namespace:" /tmp/fastapi-gitlab-rendered.yaml | head -n 20

# Inspect the first part of the rendered manifest.
$ head -n 120 /tmp/fastapi-gitlab-rendered.yaml
~~~

### Install the Helm chart into QA

> [!NOTE]
> The target namespace `fastapi-gitlab-qa` already exists from Step 04, so `--create-namespace` is not needed here.

~~~bash
# Install the chart as a Helm release into the QA namespace.
# fastapi-gitlab-qa = Helm release name
# charts/fastapi-gitlab = chart path
# -n fastapi-gitlab-qa = target Kubernetes namespace
$ helm install fastapi-gitlab-qa charts/fastapi-gitlab -n fastapi-gitlab-qa
~~~

### Verify Helm-managed QA deployment

~~~bash
# Inspect the deployed workloads and services in QA.
$ kubectl get all -n fastapi-gitlab-qa

# Check rollout status of the 3 deployments.
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-qa
$ kubectl rollout status deployment/users -n fastapi-gitlab-qa
$ kubectl rollout status deployment/orders -n fastapi-gitlab-qa
~~~

### Verify application access in QA

~~~bash
# Forward local port 9002 to the gateway Deployment port 8000 in QA.
# A different local port is used than in dev to avoid confusion between environments.
$ kubectl port-forward -n fastapi-gitlab-qa deployment/gateway 9002:8000
~~~

In a second terminal:

~~~bash
# Verify that the gateway docs endpoint responds successfully through the QA deployment.
$ curl -I http://localhost:9002/docs
~~~

### Result

- The minimal Helm chart was successfully rendered, installed, and validated as a Helm-managed QA release. 
  
- The copied templates were prepared for reusable installation by removing hardcoded namespace lines and generated `status:` sections.

- The `gateway`, `users`, and `orders` workloads rolled out successfully in `fastapi-gitlab-qa`, and the gateway was reachable through Kubernetes port-forwarding on local port `9002`.

- This proved that the application could now be deployed not only through raw manifests, but also as a real Helm-managed release in a separate environment, without disturbing the already validated dev baseline.


### Notes

- The kubeconfig preparation here is part of the normal happy path for Helm usage on this workstation.

- The copied manifests needed one cleanup pass before Helm installation: hardcoded namespace lines and live-object status: sections were removed.

- This first Helm chart is still intentionally minimal and mostly static.

- The chart is now proven installable as a real Helm release in QA.

- The choice of QA for the first Helm-managed installation kept the already working dev deployment untouched while Helm packaging was being validated.

- At this stage, the chart is already Helm-installable, but it is still mostly static. The next step introduces the manual chart edits needed so GitLab CI can inject Docker image tags dynamically at deploy time.

### Evidence

~~~bash
# Helm now sees the cluster correctly
$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
...

# No hardcoded namespace lines remain in the chart templates
$ grep -R "namespace:" -n charts/fastapi-gitlab/templates
# no output

# Helm install succeeded
$ helm install fastapi-gitlab-qa charts/fastapi-gitlab -n fastapi-gitlab-qa
NAME: fastapi-gitlab-qa
LAST DEPLOYED: ...
NAMESPACE: fastapi-gitlab-qa
STATUS: deployed
REVISION: 1
TEST SUITE: None

# QA resources are running
$ kubectl get all -n fastapi-gitlab-qa
NAME                           READY   STATUS    RESTARTS   AGE
pod/gateway-...                1/1     Running   0          ...
pod/orders-...                 1/1     Running   0          ...
pod/users-...                  1/1     Running   0          ...

NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/gateway   ClusterIP   ...             <none>        8001/TCP   ...
service/orders    ClusterIP   ...             <none>        8000/TCP   ...
service/users     ClusterIP   ...             <none>        8000/TCP   ...

# Successful QA access verification
$ curl -I http://localhost:9002/docs
HTTP/1.1 200 OK
server: uvicorn
content-type: text/html; charset=utf-8
~~~

---

## Step 10 - Parameterize the Helm chart and automate image build, Docker Hub push, and multi-environment Helm deployment with GitLab CI

### Rationale

What was achieved so far:
- successful local application validation with Docker Compose
- successful deployment to Kubernetes with raw manifests
- successful packaging of the validated manifest set as a Helm chart
- successful Helm-managed installation into `fastapi-gitlab-qa`

Now the final goal is to automate the full delivery flow with GitLab CI, but first the Helm chart must be prepared for CI-driven image injection. 

- The Helm chart still containes mostly static image references. 
- That was acceptable for the first manual Helm validation, but not yet sufficient for CI/CD, where each pipeline run should deploy the newly built image tags automatically.

After preparation of the Helm chart for CI-driven image injection, the final pipeline will perform the following tasks (on the local self-managed GitLab shell runner):

- run an initial smoke/validation stage
- build the 3 FastAPI service images
- push those images to Docker Hub
- deploy the Helm chart automatically to `dev`, `qa`, and `staging`
- keep `prod` as a manual deployment on the `main` branch (as required)

### Prepare the Helm chart for CI-driven image injection

Before the pipeline can deploy newly built images automatically, the Helm chart needs to be prepared for dynamic image values, sicne it still points to fixed image references. This is not sufficient for CI/CD, where each pipeline run should deploy the newly built image tags automatically.

The following manual chart adjustments are necessary:

- add image configuration blocks for `gateway`, `users`, and `orders` to `charts/fastapi-gitlab/values.yaml`
- replace the still-static `image`-definitions in the following Deployment templates with Helm value lookups:
  - `charts/fastapi-gitlab/templates/gateway-deployment.yaml`
  - `charts/fastapi-gitlab/templates/users-deployment.yaml`
  - `charts/fastapi-gitlab/templates/orders-deployment.yaml`
- verify the rendered chart locally before wiring it into GitLab CI

> [!NOTE]
> This is the key preparation step that made GitLab CI deployment-ready. Without it, the chart would still deploy fixed image tags instead of the freshly built images from the current pipeline run.

### Manual chart adjustment 1 - extend `charts/fastapi-gitlab/values.yaml`

The default `values.yaml` created by `helm create` did not yet contain service-specific image settings for the 3 microservices.  
The following block was appended near the end of `charts/fastapi-gitlab/values.yaml`:

~~~yaml
# Image settings for the public gateway service.
# - repository = image repository without the tag
# - tag        = image tag/version to deploy
# - pullPolicy = Kubernetes pull behavior for that image
gateway:
  image:
    repository: mayinx/fastapi-gitlab-gateway
    tag: dev1
    pullPolicy: Always

# Image settings for the internal users service.
users:
  image:
    repository: mayinx/fastapi-gitlab-users
    tag: dev1
    pullPolicy: Always

# Image settings for the internal orders service.
orders:
  image:
    repository: mayinx/fastapi-gitlab-orders
    tag: dev1
    pullPolicy: Always
~~~

These values give Helm a clean place to store image-related settings outside the Deployment manifests themselves. Later, GitLab CI can override these values per pipeline run via helm upgrade --install --set ..., without manually editing YAML files again.

### Manual chart adjustment 2 - replace the static image block in one Deployment template

A representative example is charts/fastapi-gitlab/templates/gateway-deployment.yaml.

The previously fixed image section was replaced with a values-driven version.

**Static form:**

~~~yaml
image: mayinx/fastapi-gitlab-gateway:dev1
imagePullPolicy: Always
~~~

**Values-driven form used for Helm:**

~~~yaml
# Build the full gateway image reference from Helm values:
# <repository>:<tag>
image: "{{ .Values.gateway.image.repository }}:{{ .Values.gateway.image.tag }}"

# Tell Kubernetes when to pull the image.
imagePullPolicy: {{ .Values.gateway.image.pullPolicy }}
~~~ 

**Why this is necessary:**

- `{{ .Values.gateway.image.repository }}` reads the repository name from `values.yaml`
- '{{ .Values.gateway.image.tag }}' reads the image tag from `values.yaml`
- `{{ .Values.gateway.image.pullPolicy }}` reads the Kubernetes pull behavior from `values.yaml`

This makes the chart flexible: the same chart can deploy different image tags without editing the template again.

### Apply the same pattern to the other 2 Deployment templates

The same replacement pattern was then applied to:

- `charts/fastapi-gitlab/templates/users-deployment.yaml`

- `charts/fastapi-gitlab/templates/orders-deployment.yaml`

using the corresponding value paths:

- `{{ .Values.users.image.repository }}`

- `{{ .Values.users.image.tag }}`

- `{{ .Values.users.image.pullPolicy }}`

and:

- `{{ .Values.orders.image.repository }}`

- `{{ .Values.orders.image.tag }}`

- `{{ .Values.orders.image.pullPolicy }}`

After that preparation, the Helm chart was ready for CI-driven image injection.

### Final pipeline design

#### Rationale 

The pipeline is split into separate stages so that each responsibility stays clear and independently verifiable:

- `smoke` checks whether the repository and the runner environment are usable
- `build` creates the 3 Docker images from the current repository state
- `push` publishes those exact images to Docker Hub
- the deploy stages then reuse those already published images across the Kubernetes environments

This separation matters because Kubernetes does not deploy directly from the local Docker build cache of the runner host.
The cluster needs pullable image references from a registry, so the images must first be pushed to Docker Hub before Helm can deploy them reliably.

The pipeline uses the short Git commit SHA as the image tag, so each pipeline run produces a distinct image version that can be traced back to a specific commit.

#### Stages Overview

The final `.gitlab-ci.yml` defines the following stages:

- `smoke`
- `build`
- `push`
- `deploy_dev`
- `deploy_qa`
- `deploy_staging`
- `deploy_prod`

#### Stage responsibilities

The pipeline runs on the local self-managed GitLab shell runner and follows this sequence:

- **`smoke`**  
  verifies basic project structure and confirms that the runner has the required local tools available (`docker`, `docker compose`, `kubectl`, `helm`, `python3`)

- **`build`**  
  builds the 3 service images:
  - `gateway`
  - `users`
  - `orders`

- **`push`**  
  authenticates to Docker Hub and pushes the newly built images with the current short commit SHA as tag

- **`deploy_dev`**, **`deploy_qa`**, **`deploy_staging`**  
  deploy the Helm chart automatically into the corresponding Kubernetes namespaces

- **`deploy_prod`**  
  remains manual and is available only on the `main` branch, as required by the exam task

#### Deploy Jobs + Helm 

**The deploy jobs use the following Helm approach:**

- `helm upgrade --install`  
  to create the release if it does not exist yet, or update it if it already exists

- `--wait`  
  to wait until the Kubernetes resources are actually ready before the job succeeds

- `--atomic`  
  to roll back the release automatically if the deployment fails

- `--set ...`  
  to inject the current Docker Hub repository names and current image tag into the chart during the pipeline run, without editing `values.yaml` manually each time

This keeps the chart reusable while allowing each pipeline run to deploy the exact images that were just built and pushed.

##### What `--set` does in the Helm deploy commands 

The deploy commands use multiple `--set ...` flags to override specific Helm values for that one CI run, without editing `values.yaml` manually; effects:

- the chart keeps a reusable default structure in `values.yaml`
- the pipeline injects the current Docker Hub repositories
- the pipeline injects the current commit-based image tag
- Helm then deploys exactly the images that were just built and pushed in the same pipeline

Without these `--set` overrides, the chart would keep deploying its static default image tags instead of the freshly built pipeline images.

#### Required GitLab CI/CD variables

The pipeline relies on 3 GitLab CI/CD variables because some deployment inputs should not be hardcoded into `.gitlab-ci.yml`:

- the Docker Hub account name used for image push and pull
- the Docker Hub access token used for authenticated `docker login`
- the kubeconfig used by `kubectl` and Helm inside the runner jobs

**The corresponding variables can be created in the GitLab project settings:**

- `DOCKERHUB_USERNAME`
  - the Docker Hub account name used in image names such as `mayinx/fastapi-gitlab-gateway`

- `DOCKERHUB_TOKEN`
  - a Docker Hub access token used for `docker login` inside the pipeline

- `KUBE_CONFIG`
  - a **File-type** GitLab variable containing the working kubeconfig for the local k3s cluster

> [!NOTE]
> `KUBE_CONFIG` is stored as a **file variable**, not as a normal plain-text variable. During pipeline execution, GitLab provides it as a temporary file path, which is then copied into `~/.kube/config` so that both `kubectl` and Helm can use the cluster connection in their normal default location.

> [!NOTE]
> The Docker Hub token is created in Docker Hub, then stored in GitLab as a CI/CD variable. The username is just the Docker Hub account name.

#### Why kubeconfig preparation appears in every deploy job

Each deploy job prepares kubeconfig again before calling Helm. This repetition is intentional.

Why this is necessary:

- GitLab jobs should be treated as independent execution units
- a later deploy job should not assume that a previous job already prepared `~/.kube/config`
- `KUBE_CONFIG` is stored in GitLab as a file-type CI/CD variable
- during job execution, GitLab exposes that variable as a temporary file path
- copying that file into `~/.kube/config` gives both `kubectl` and Helm their normal default config location 

So this block does not create a new cluster configuration from scratch. It simply makes the already stored kubeconfig available in the standard place expected by `kubectl` and Helm during that specific CI job.

### Result

The GitLab CI pipeline now completes successfully on the local self-managed runner and automates the full delivery flow:

- the repository is validated first through the smoke stage
- the 3 service images are built from the current repository state
- those images are pushed to Docker Hub with the current commit SHA as tag
- the Helm chart is deployed automatically to:
  - `fastapi-gitlab-dev`
  - `fastapi-gitlab-qa`
  - `fastapi-gitlab-staging`
- the production deployment remains manual and was triggered successfully for: 
  - `fastapi-gitlab-prod`**

**This completes the intended CI/CD path for the project:**
- build, publish, and multi-environment deployment are now automated through GitLab CI, 
- production release control remains manual, as required.

### Notes

- The deploy jobs recreate `~/.kube/config` from the GitLab file variable `KUBE_CONFIG`, so that both `kubectl` and Helm can authenticate against the local k3s cluster during pipeline execution.
- The Helm chart is now prepared for CI-driven image injection:
  - the Deployment templates read image repository, tag, and pull policy from Helm values
  - the pipeline injects the current image coordinates at deploy time via `--set ...`
- The Helm deploy commands use `--wait` and `--atomic`, so the pipeline waits for resources to become ready and rolls back failed release attempts automatically.
- The final runtime verification is still done locally via `kubectl port-forward`, because this project does not expose the cluster through a public ingress or public GitLab environment URL.

### Evidence

> [!NOTE]
> The local Kubernetes cluster is not publicly exposed through a public ingress or external GitLab environment URL.  
> Therefore, the GitLab environments mainly serve as deployment history and environment records, while final runtime verification is performed locally via `kubectl port-forward`.

#### GitLab CI pipeline success

![GitLab CI successful pipeline graph](./evidence/[2026-03-13]-GitLab-CI-Successful-Pipeline-01.png)
*Pipeline graph showing the successful end-to-end execution of the automated GitLab CI/CD flow.*

![GitLab CI successful pipeline jobs list](./evidence/[2026-03-13]-GitLab-CI-Successful-Pipeline-02.png)
*Jobs list showing successful completion of the automated stages, including the manual production deployment.*

#### Docker Hub publication proof

The 3 application images produced for this project were published to the user-owned Docker Hub namespace `mayinx`.

**Direct public repository links:**
- `https://hub.docker.com/r/mayinx/fastapi-gitlab-gateway`
- `https://hub.docker.com/r/mayinx/fastapi-gitlab-users`
- `https://hub.docker.com/r/mayinx/fastapi-gitlab-orders`

![Docker Hub repository list](./evidence/[2026-03-16]-DockerHub_Repolist-Dashboard.png)
*Docker Hub repository overview for the `mayinx` namespace, showing the published project images.*

![Docker Hub example repository page](./evidence/[2026-03-16]-DockerHub_Example-Repo-Gateway.png)
*Example public Docker Hub repository page for `mayinx/fastapi-gitlab-gateway`.*

#### Kubernetes deployment verification

~~~bash
# (1) Verify all 4 target namespaces contain the expected workloads

# dev-env (fastapi-gitlab-dev):
$ kubectl get all -n fastapi-gitlab-dev
NAME                          READY   STATUS    RESTARTS   AGE
pod/gateway-7cdd865f-psjkk    1/1     Running   0          5h45m
pod/orders-69f4ffc984-44l7k   1/1     Running   0          5h45m
pod/users-b59888944-kgjs7     1/1     Running   0          5h45m

NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/gateway   ClusterIP   10.43.146.77    <none>        8001/TCP   5h45m
service/orders    ClusterIP   10.43.49.139    <none>        8000/TCP   5h45m
service/users     ClusterIP   10.43.180.108   <none>        8000/TCP   5h45m

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/gateway   1/1     1            1           5h45m
deployment.apps/orders    1/1     1            1           5h45m
deployment.apps/users     1/1     1            1           5h45m

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/gateway-7cdd865f    1         1         1       5h45m
replicaset.apps/orders-69f4ffc984   1         1         1       5h45m
replicaset.apps/users-b59888944     1         1         1       5h45m

# qa-env (fastapi-gitlab-qa):
$ kubectl get all -n fastapi-gitlab-qa
NAME                          READY   STATUS    RESTARTS   AGE
pod/gateway-7cdd865f-c979j    1/1     Running   0          5h45m
pod/orders-69f4ffc984-57s7c   1/1     Running   0          5h45m
pod/users-b59888944-ft9mv     1/1     Running   0          5h45m
...

# staging-env (fastapi-gitlab-staging):
$ kubectl get all -n fastapi-gitlab-staging
kubectl get all -n fastapi-gitlab-staging
NAME                          READY   STATUS    RESTARTS   AGE
pod/gateway-7cdd865f-9kqzl    1/1     Running   0          5h45m
pod/orders-69f4ffc984-wgdgx   1/1     Running   0          5h45m
pod/users-b59888944-pml94     1/1     Running   0          5h45m
...

# prod-env (fastapi-gitlab-prod):
$ kubectl get all -n fastapi-gitlab-prod
NAME                          READY   STATUS    RESTARTS   AGE
pod/gateway-7cdd865f-qmk66    1/1     Running   0          39m
pod/orders-69f4ffc984-9jwpl   1/1     Running   0          39m
pod/users-b59888944-fhhnx     1/1     Running   0          39m
...

# (2) Verify rollout success per environment

# dev-env (fastapi-gitlab-dev)
# - gateway
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
deployment "gateway" successfully rolled out
# - users
$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
deployment "users" successfully rolled out
# - orders
$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev
deployment "orders" successfully rolled out

# qa-env (fastapi-gitlab-qa)
# - gateway
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-qa
deployment "gateway" successfully rolled out
# - users
$ kubectl rollout status deployment/users -n fastapi-gitlab-qa
deployment "users" successfully rolled out
# - orders
$ kubectl rollout status deployment/orders -n fastapi-gitlab-qa
deployment "orders" successfully rolled out

# staging-env (fastapi-gitlab-staging)
# - gateway
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-staging
deployment "gateway" successfully rolled out
# - users
$ kubectl rollout status deployment/users -n fastapi-gitlab-staging
deployment "users" successfully rolled out
# - orders
$ kubectl rollout status deployment/orders -n fastapi-gitlab-staging
deployment "orders" successfully rolled out

# prod-env (fastapi-gitlab-prod)
# - gateway
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-prod
deployment "gateway" successfully rolled out
# - users
$ kubectl rollout status deployment/users -n fastapi-gitlab-prod
deployment "users" successfully rolled out
# - orders
$ kubectl rollout status deployment/orders -n fastapi-gitlab-prod
deployment "orders" successfully rolled out
~~~

#### Local runtime verification via port-forward

~~~bash
# Example local access verification for the 4 environments

# dev-env (fastapi-gitlab-dev)
$ kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
Forwarding from 127.0.0.1:9001 -> 8000
Handling connection for 9001
# ... in a second terminal:
$ curl -I http://localhost:9001/docs
HTTP/1.1 200 OK
date: Fri, 13 Mar 2026 19:41:00 GMT
server: uvicorn
content-length: 964
content-type: text/html; charset=utf-8

# qa-env (fastapi-gitlab-qa)
$ kubectl port-forward -n fastapi-gitlab-qa deployment/gateway 9002:8000
Forwarding from 127.0.0.1:9002 -> 8000
Handling connection for 9002
# ... in a second terminal:
$ curl -I http://localhost:9002/docs
HTTP/1.1 200 OK
...

# staging-env (fastapi-gitlab-staging)
$ kubectl port-forward -n fastapi-gitlab-staging deployment/gateway 9003:8000
Forwarding from 127.0.0.1:9003 -> 8000
Handling connection for 9003
# ... in a second terminal:
$ curl -I http://localhost:9003/docs
HTTP/1.1 200 OK
...

# prod-env (fastapi-gitlab-prod)
$ kubectl port-forward -n fastapi-gitlab-prod deployment/gateway 9004:8000
Forwarding from 127.0.0.1:9004 -> 8000
Handling connection for 9004
# ... in a second terminal:
$ curl -I http://localhost:9004/docs
HTTP/1.1 200 OK
...

~~~

### Final project structure 

~~~bash
$ tree -a -I '.git' -L 3
.
├── charts
│   └── fastapi-gitlab
│       ├── charts
│       ├── Chart.yaml
│       ├── .helmignore
│       ├── templates
│       └── values.yaml
├── diagram.png
├── docker-compose.yml
├── docs
│   ├── evidence
│   │   ├── [2026-03-11]-FastAPI-Swagger-UI_8001_compose.png
│   │   ├── [2026-03-11]-GitLab-CI-Successful-Smoke-Test-Pipeline.png
│   │   ├── [2026-03-13]-GitLab-CI-Successful-Pipeline-01.png
│   │   ├── [2026-03-13]-GitLab-CI-Successful-Pipeline-02.png
│   │   ├── [2026-03-16]-DockerHub_Example-Repo-Gateway.png
│   │   ├── [2026-03-16]-DockerHub_Repolist-Dashboard.png
│   │   └── [2026-03-16]-FastAPI-Swagger-UI_9001_k8s.png
│   ├── IMPLEMENTATION.md
│   └── RUNBOOK.md
├── docs.png
├── gateway
│   ├── auth.py
│   ├── conf.py
│   ├── core.py
│   ├── datastructures
│   │   ├── orders.py
│   │   └── users.py
│   ├── Dockerfile
│   ├── .env
│   ├── exceptions.py
│   ├── __init__.py
│   ├── main.py
│   ├── network.py
│   ├── post_processing.py
│   └── requirements.txt
├── .gitignore
├── .gitlab-ci.yml
├── k8s
│   ├── base
│   │   ├── gateway-cm0-configmap.yaml
│   │   ├── gateway-deployment.yaml
│   │   ├── gateway-deployment.yaml.bak
│   │   ├── gateway--env-configmap.yaml
│   │   ├── gateway-service.yaml
│   │   ├── orders-cm0-configmap.yaml
│   │   ├── orders-deployment.yaml
│   │   ├── orders-deployment.yaml.bak
│   │   ├── orders--env-configmap.yaml
│   │   ├── orders-service.yaml
│   │   ├── users-cm0-configmap.yaml
│   │   ├── users-deployment.yaml
│   │   ├── users-deployment.yaml.bak
│   │   ├── users--env-configmap.yaml
│   │   └── users-service.yaml
│   └── final-dev-snapshot
│       ├── gateway-deployment.yaml
│       ├── gateway--env-configmap.yaml
│       ├── gateway-service.yaml
│       ├── orders-deployment.yaml
│       ├── orders--env-configmap.yaml
│       ├── orders-service.yaml
│       ├── users-deployment.yaml
│       ├── users--env-configmap.yaml
│       └── users-service.yaml
├── orders
│   ├── Dockerfile
│   ├── .env
│   ├── init_db.py
│   ├── __init__.py
│   ├── main.py
│   ├── models.py
│   └── requirements.txt
├── README.md
└── users
    ├── auth.py
    ├── datastructures.py
    ├── Dockerfile
    ├── .env
    ├── fake
    │   ├── db.py
    │   ├── __init__.py
    │   └── users.json
    ├── __init__.py
    ├── main.py
    ├── requirements.txt
    └── tests
        ├── auth.py
        ├── fake_db.py
        └── __init__.py
~~~

The final solution now centers around 5 main building blocks:

- (1) The original application source (`gateway`, `users`, `orders`)
- (2) The generated Kubernetes baseline (`k8s/base`)
- (3) The frozen working manifest snapshot used to bootstrap Helm (`k8s/final-dev-snapshot`)
- (4) The Helm packaging layer (`charts/fastapi-gitlab`)
- (5) The GitLab CI/CD automation entrypoint (`.gitlab-ci.yml`)

---

## Sources

### Step 2 / Initial smoke test (`.gitlab-ci.yml`) 
- [GitLab CI/CD YAML syntax reference](https://docs.gitlab.com/ci/yaml/)
- [GitLab Runner - Shell executor](https://docs.gitlab.com/runner/executors/shell/)
- [Bash Conditional Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)
- [GNU Coreutils - `test` invocation - Check file types and compare values](https://www.gnu.org/software/coreutils/manual/html_node/test-invocation.html)
- [Docker Docs - `docker compose config`](https://docs.docker.com/reference/cli/docker/compose/config/)

### Step 03 / Local Docker Compose validation
- [Docker Docs - `docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/)
- [Docker Docs - `docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/)
- [Docker Docs - `docker compose logs`](https://docs.docker.com/reference/cli/docker/compose/logs/)
- [FastAPI - Metadata and Docs URLs (`/docs`, `/openapi.json`)](https://fastapi.tiangolo.com/tutorial/metadata/)
- [DigitalOcean - How To Install and Use Docker Compose on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-22-04)

### Step 04 / Kubernetes target namespaces
- [Kubernetes - Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [kubectl create namespace](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_namespace/)
- [Kubernetes - Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)

### Step 05 / Generate Kubernetes manifests with Kompose
- [Kompose - Installation](https://kompose.io/installation/)
- [Kompose - Getting Started](https://kompose.io/getting-started/)
- [Kompose - User Guide](https://kompose.io/user-guide/)
- [Kubernetes - Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes - Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes - ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)

### Step 06 / First Kubernetes deployment attempt in dev namespace
- [kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/)
- [kubectl expose](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_expose/)
- [Kubernetes - Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)
- [Kubernetes - Container Images](https://kubernetes.io/docs/concepts/containers/images/)
- [K3s - Import Images](https://docs.k3s.io/add-ons/import-images)

### Step 07 / DockerHub publication, deployment hotfix, and successful dev rollout
- [Docker Docs - `docker login`](https://docs.docker.com/reference/cli/docker/login/)
- [Docker Docs - `docker image tag`](https://docs.docker.com/reference/cli/docker/image/tag/)
- [Docker Docs - `docker image push`](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker Docs - Push images to Docker Hub](https://docs.docker.com/docker-hub/repos/manage/hub-images/push/)
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)
- [Kubernetes - ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kompose - User Guide](https://kompose.io/user-guide/)

### Step 08 / Minimal Helm chart scaffold from the working manifest snapshot
- [Helm - Charts](https://helm.sh/docs/topics/charts/)
- [helm create](https://helm.sh/docs/helm/helm_create/)
- [helm lint](https://helm.sh/docs/helm/helm_lint/)

### Step 09 / Render, install, and validate the Helm chart in QA
- [helm template](https://helm.sh/docs/helm/helm_template/)
- [helm install](https://helm.sh/docs/helm/helm_install/)
- [kubectl config view](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_view/)
- [kubectl cluster-info](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_cluster-info/)
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)

### Step 10 / Parameterize the Helm chart and automate GitLab CI deployment
- [GitLab CI/CD YAML syntax reference](https://docs.gitlab.com/ci/yaml/)
- [GitLab CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [GitLab predefined CI/CD variables](https://docs.gitlab.com/ci/variables/predefined_variables/)
- [GitLab environments](https://docs.gitlab.com/ci/environments/)
- [GitLab job rules](https://docs.gitlab.com/ci/jobs/job_rules/)
- [Docker CLI - `docker login`](https://docs.docker.com/reference/cli/docker/login/)
- [Docker CLI - `docker push`](https://docs.docker.com/reference/cli/docker/image/push/)
- [Helm - Values Files](https://helm.sh/docs/chart_template_guide/values_files/)
- [Helm - `helm upgrade`](https://helm.sh/docs/helm/helm_upgrade/)
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)