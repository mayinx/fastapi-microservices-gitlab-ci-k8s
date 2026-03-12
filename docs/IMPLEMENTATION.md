



## TODO: Prerequistes 


Project status / tree 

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

## Step 2 - smoke test 

### Create gitlab ci file for initial smoke test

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

![FastAPI gateway docs reachable locally](./evidence/[2026-03-11]-FastAPI-Swagger-UI.png)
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