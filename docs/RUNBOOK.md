# Runbook - GitLab CI / Kubernetes exam project

Short operational runbook for the FastAPI microservices GitLab CI/Kubernetes exam project.

---

## Step 01 - Import upstream repo and prepare local working copy

### Import into own public GitLab project
- Source URL: `https://github.com/DataScientest/gitlab_devops_exams.git`
- Leave **Mirror repository** unchecked
- Leave **Username** and **Password** empty for this public GitHub repo

### Verify GitLab SSH access
~~~bash
ssh -T git@gitlab.com
~~~

Expected result:
~~~text
Welcome to GitLab, @<gitlab-username>!
~~~

### Clone own GitLab project and add upstream
~~~bash
git clone git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git
cd fastapi-microservices-gitlab-ci-k-8-s

git remote -v
git branch --show-current

git remote add upstream https://github.com/DataScientest/gitlab_devops_exams.git
git remote -v
~~~

### Verify
- `origin` points to own GitLab repo
- `upstream` points to DataScientest GitHub repo
- current branch is `main`

---

## Step 02 - Run initial CI smoke test on the local shell runner

### Create `.gitlab-ci.yml`
~~~yaml
stages:
  - smoke

smoke_check:
  stage: smoke
  tags:
    - gitlab
  script:
    - echo "=== basic context ==="
    - whoami
    - pwd
    - git branch --show-current || true

    - echo "=== repo tree ==="
    - ls -la
    - test -f docker-compose.yml
    - test -d gateway
    - test -d users
    - test -d orders

    - echo "=== tool versions ==="
    - docker --version
    - docker compose version
    - python3 --version

    - echo "=== compose validation ==="
    - docker compose config > /tmp/compose-resolved.yml
    - test -s /tmp/compose-resolved.yml

    - echo "Smoke check passed on local shell runner."
~~~

### Commit and push
~~~bash
git add .gitlab-ci.yml
git commit -m "Add initial GitLab CI smoke test pipeline"
git push origin main
~~~

### Verify
- pipeline starts in GitLab
- job runs on the **local shell runner**
- job succeeds
- Docker, Docker Compose, and Python are available in the runner environment

### Evidence to capture
- screenshot of successful smoke pipeline
- short job-log excerpt showing:
  - shell executor
  - `docker --version`
  - `docker compose version`
  - `python3 --version`
  - `Smoke check passed on local shell runner.`

---

## Step 03 - Validate the local microservices stack with Docker Compose

### Start and verify the stack
~~~bash
docker compose up --build -d
docker compose ps
docker compose logs --tail=50 gateway
curl -I http://localhost:8001/docs
curl -s http://localhost:8001/openapi.json | head -c 300 && echo
~~~

### Verify
- all 3 services are up:
  - `gateway`
  - `users`
  - `orders`
- gateway is published on `localhost:8001`
- `http://localhost:8001/docs` returns `200 OK`
- OpenAPI schema is exposed at `/openapi.json`

### Evidence to capture
- screenshot of Swagger UI at `http://localhost:8001/docs`
- terminal output of `docker compose ps`
- terminal output of `curl -I http://localhost:8001/docs`

---

## Step 04 - Prepare project-specific Kubernetes target environments

### Check cluster reachability
~~~bash
kubectl get nodes -o wide
~~~

### Create project-specific namespaces
~~~bash
for env in dev qa staging prod; do
  ns="fastapi-gitlab-$env"

  kubectl create namespace "$ns" --dry-run=client -o yaml | kubectl apply -f -

  kubectl label namespace "$ns" \
    environment="$env" \
    app.kubernetes.io/part-of=fastapi-gitlab-ci-k8s \
    --overwrite
done
~~~

### Verify
~~~bash
kubectl get namespaces --show-labels
~~~

### Expected namespaces
- `fastapi-gitlab-dev`
- `fastapi-gitlab-qa`
- `fastapi-gitlab-staging`
- `fastapi-gitlab-prod`

### Evidence to capture
- terminal output of `kubectl get namespaces --show-labels`
- optional screenshot of the namespace list

---

## Current status
- upstream repo imported into own public GitLab project
- local Git workflow prepared (`origin` + `upstream`)
- initial CI smoke test passed on the local shell runner
- local Docker Compose runtime validated
- project-specific Kubernetes target namespaces created


---

## Step 05 - Generate initial Kubernetes manifests from Compose with Kompose

~~~bash
# Install Kompose from the official binary release.
curl -L https://github.com/kubernetes/kompose/releases/download/v1.38.0/kompose-linux-amd64 -o kompose
chmod +x kompose
sudo mv ./kompose /usr/local/bin/kompose

# Verify installation.
kompose version

# Generate base Kubernetes manifests from docker-compose.yml.
mkdir -p k8s/base
kompose convert -f docker-compose.yml -o k8s/base

# Inspect generated files.
ls -al k8s/base
tree k8s/base
~~~

### Verify
- `kompose version` returns a version string
- `k8s/base/` contains generated manifests
- Deployments exist for `gateway`, `orders`, and `users`
- A Service exists for `gateway`
- Kompose warns that `users` and `orders` Services were not created because no ports were defined
