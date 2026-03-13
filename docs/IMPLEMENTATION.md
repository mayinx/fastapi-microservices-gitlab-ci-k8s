



## Prerequisites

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

## Step 07 - Publish user-owned images to DockerHub, hotfix the generated Deployments, and validate the successful dev deployment

### Rationale

- Step 06 proved that the generated Kubernetes objects were structurally valid enough to be created, but the Pods did not start because the local k3s cluster could not pull the referenced upstream images. 
  - The next corrective step was therefore to publish the already built local images to a user-owned DockerHub namespace, patch the generated Deployment manifests to use those image references, and redeploy them into `fastapi-gitlab-dev`.

- A second runtime issue then became visible: the Kompose-generated `*-cm0` ConfigMap mounts were mounted onto `/app`, which hid the application code that was already baked into the images. 
  - This broke Python imports in `gateway` and `users` (`datastructures`, `fake`). The final hotfix was to remove those `/app` ConfigMap mounts while keeping the generated `*-env` ConfigMaps.

> [!NOTE]
> `ImagePullBackOff` means Kubernetes cannot pull the referenced image and keeps retrying with backoff.

> [!NOTE]
> The local Docker Compose build and the local k3s cluster do not automatically share the same image source. Docker built the images locally, but k3s still tried to pull them by image name.

### Inspect the current image references and local images

~~~bash
# Show the image references currently used by the generated Deployments.
$ grep -R "image:" -n k8s/base/*deployment.yaml

# Show the locally built images that are currently available in Docker.
$ docker images | grep -E 'baranbartu/k-(api-gateway|users|orders)'
~~~

### Publish the local images to DockerHub

> [!NOTE]
> `docker login` authenticates the Docker client against a registry.
> `docker image tag` creates a new image reference that points to an existing local image.
> `docker image push` uploads that image reference to the remote registry.

~~~bash
# Authenticate to DockerHub.
$ docker login

# Retag the locally built images for the user's own DockerHub namespace.
$ docker tag baranbartu/k-api-gateway:latest mayinx/fastapi-gitlab-gateway:dev1
$ docker tag baranbartu/k-users:latest mayinx/fastapi-gitlab-users:dev1
$ docker tag baranbartu/k-orders:latest mayinx/fastapi-gitlab-orders:dev1

# Push the images to DockerHub.
$ docker push mayinx/fastapi-gitlab-gateway:dev1
$ docker push mayinx/fastapi-gitlab-users:dev1
$ docker push mayinx/fastapi-gitlab-orders:dev1
~~~

### Patch the generated Deployment manifests to use the DockerHub images

~~~bash
# Replace the upstream image references with the user-owned DockerHub image references.
$ sed -i 's#image: baranbartu/k-api-gateway:latest#image: mayinx/fastapi-gitlab-gateway:dev1#' k8s/base/gateway-deployment.yaml
$ sed -i 's#image: baranbartu/k-users:latest#image: mayinx/fastapi-gitlab-users:dev1#' k8s/base/users-deployment.yaml
$ sed -i 's#image: baranbartu/k-orders:latest#image: mayinx/fastapi-gitlab-orders:dev1#' k8s/base/orders-deployment.yaml

# Verify the patched image references.
$ grep -R "image:" -n k8s/base/*deployment.yaml
~~~

### Redeploy the patched Deployments

~~~bash
# Re-apply the patched Deployments into the dev namespace.
$ kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/gateway-deployment.yaml \
  -f k8s/base/users-deployment.yaml \
  -f k8s/base/orders-deployment.yaml

# Check resource state.
$ kubectl get all -n fastapi-gitlab-dev

# Wait for the new rollout.
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev
~~~

### Diagnose the second runtime issue from the logs

~~~bash
# Inspect logs after the image issue is fixed.
$ kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
$ kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
~~~

The logs then showed:
- `gateway`: `ModuleNotFoundError: No module named 'datastructures'`
- `users`: `ModuleNotFoundError: No module named 'fake'`
- `orders`: started successfully

This pointed to the Kompose-generated `*-cm0` ConfigMap mounts that were mounted onto `/app` and hid the application code inside the images.

### Remove the broken `/app` ConfigMap mounts from the generated Deployments

~~~bash
# Backup the generated Deployment manifests first.
$ cp k8s/base/gateway-deployment.yaml k8s/base/gateway-deployment.yaml.bak
$ cp k8s/base/users-deployment.yaml k8s/base/users-deployment.yaml.bak
$ cp k8s/base/orders-deployment.yaml k8s/base/orders-deployment.yaml.bak

# Remove the Kompose-generated /app ConfigMap mounts.
$ sed -i '38,45d' k8s/base/gateway-deployment.yaml
$ sed -i '35,42d' k8s/base/users-deployment.yaml
$ sed -i '35,42d' k8s/base/orders-deployment.yaml

# Re-apply the patched Deployments.
$ kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/gateway-deployment.yaml \
  -f k8s/base/users-deployment.yaml \
  -f k8s/base/orders-deployment.yaml

# Wait for the corrected rollout to finish.
$ kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
$ kubectl rollout status deployment/users -n fastapi-gitlab-dev
$ kubectl rollout status deployment/orders -n fastapi-gitlab-dev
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

> [!NOTE]
> `kubectl port-forward` creates a temporary local tunnel to a Pod or Service inside the cluster. For a clean verification, a different local port was used than the old Docker Compose port to avoid collisions and misleading results.

~~~bash
# Forward local port 9001 directly to the gateway Deployment port 8000.
$ kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
~~~

In a second terminal:

~~~bash
# Verify that the gateway docs endpoint now responds through Kubernetes.
$ curl -I http://localhost:9001/docs
~~~

### Result

The dev deployment now works successfully on the local k3s cluster. The application images are published under a user-owned DockerHub namespace, the Deployment manifests use those image references, the broken Kompose-generated `/app` mounts were removed, and the gateway is reachable through Kubernetes via local port-forwarding.

### Notes

- Step 06 remains valid as the first Kubernetes deployment attempt and diagnosis step.
- Step 07 is the corrective image-publication, redeployment, and runtime-hotfix step.
- The old Docker Compose stack was stopped afterwards with `docker compose down` to avoid local port confusion with the Kubernetes validation flow.
- The generated `*-env` ConfigMaps were kept; only the `*-cm0` `/app` mounts were removed.

### Evidence

~~~bash
# DockerHub images successfully pushed
$ docker push mayinx/fastapi-gitlab-gateway:dev1
...
dev1: digest: sha256:e3de0aa11789b15090a3bd725f0e742e573bac3137b5c22a8ebdf245385b6a6a size: 856

$ docker push mayinx/fastapi-gitlab-users:dev1
...
dev1: digest: sha256:26f12ea405237ff942eab4d3a035250430af32f4c0ea3a1dc716281543befecf size: 856

$ docker push mayinx/fastapi-gitlab-orders:dev1
...
dev1: digest: sha256:4e0a4dd91445fa7c99d39b127001b6b4533c050f61a5f5883bc17e72d41c0837 size: 856

# Patched image references
$ grep -R "image:" -n k8s/base/*deployment.yaml
k8s/base/gateway-deployment.yaml:33:          image: mayinx/fastapi-gitlab-gateway:dev1
k8s/base/orders-deployment.yaml:33:          image: mayinx/fastapi-gitlab-orders:dev1
k8s/base/users-deployment.yaml:33:          image: mayinx/fastapi-gitlab-users:dev1

# Successful rollout after image patching and /app mount hotfix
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

- The next goal was to verify that this chart could actually be used as a real Helm-managed package, not just as a copied directory structure.

- To make that work reliably, a few normal preparation steps were required first:

  - ensure that Helm uses a valid kubeconfig instead of falling back to `localhost:8080`
  - remove hardcoded namespace lines from copied templates so the chart can be installed into a different target namespace such as `fastapi-gitlab-qa`
  - remove generated `status:` sections from copied Service manifests, because those belong to live Kubernetes objects, not to installable source manifests

- The goal of this step was therefore:

  - prepare the chart for namespace-agnostic installation
  - render the chart locally with `helm template`
  - install it into `fastapi-gitlab-qa` as a Helm release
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
$ helm template fastapi-gitlab charts/fastapi-gitlab -n fastapi-gitlab-qa > /tmp/fastapi-gitlab-rendered.yaml

# Verify that no hardcoded namespace lines remain in the rendered output.
$ grep -n "namespace:" /tmp/fastapi-gitlab-rendered.yaml | head -n 20

# Inspect the first part of the rendered manifest.
$ head -n 120 /tmp/fastapi-gitlab-rendered.yaml
~~~

### Install the Helm chart into QA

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

The minimal Helm chart was successfully rendered, installed, and validated as a Helm-managed QA release. The copied templates were prepared for reusable installation by removing hardcoded namespace lines and generated `status:` sections. The `gateway`, `users`, and `orders` workloads rolled out successfully in `fastapi-gitlab-qa`, and the gateway was reachable through Kubernetes port-forwarding on local port `9002`.

### Notes

- The kubeconfig preparation here is part of the happy path for Helm usage on this workstation.
- The copied manifests needed one final cleanup before Helm install: namespace hardcoding and live-object `status:` sections were removed.
- This first Helm chart is still intentionally minimal and mostly static.
- The chart is now proven installable as a real Helm release in QA.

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
- [helm template](https://helm.sh/docs/helm/helm_template/)
- [Helm - Chart Best Practices](https://helm.sh/docs/chart_best_practices/)

### Step 09 / Render, install, and validate the Helm chart in QA
- [helm template](https://helm.sh/docs/helm/helm_template/)
- [helm install](https://helm.sh/docs/helm/helm_install/)
- [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
- [kubectl config view](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_view/)
- [kubectl cluster-info](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_cluster-info/)
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)
- [Helm - Charts](https://helm.sh/docs/topics/charts/)