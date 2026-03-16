# Runbook - GitLab CI / Kubernetes exam project

Short operational runbook for the FastAPI microservices GitLab CI/Kubernetes project.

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


---

## Step 06 - Bootstrap Kubernetes objects and generate the missing internal Services

~~~bash
kubectl apply -n fastapi-gitlab-dev -f k8s/base

kubectl expose deployment users \
  --name=users \
  --port=8000 \
  --target-port=8000 \
  --dry-run=client \
  -o yaml \
  -n fastapi-gitlab-dev > k8s/base/users-service.yaml

kubectl expose deployment orders \
  --name=orders \
  --port=8000 \
  --target-port=8000 \
  --dry-run=client \
  -o yaml \
  -n fastapi-gitlab-dev > k8s/base/orders-service.yaml

kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/users-service.yaml \
  -f k8s/base/orders-service.yaml
~~~

### Verify
~~~bash
kubectl get services -n fastapi-gitlab-dev
~~~

Expected services:
- `gateway`
- `users`
- `orders`

---

## Step 07 - Publish images, patch manifests, apply the hotfix, and verify the successful dev deployment

### Publish images to DockerHub
~~~bash
docker login

docker tag baranbartu/k-api-gateway:latest mayinx/fastapi-gitlab-gateway:dev1
docker tag baranbartu/k-users:latest mayinx/fastapi-gitlab-users:dev1
docker tag baranbartu/k-orders:latest mayinx/fastapi-gitlab-orders:dev1

docker push mayinx/fastapi-gitlab-gateway:dev1
docker push mayinx/fastapi-gitlab-users:dev1
docker push mayinx/fastapi-gitlab-orders:dev1
~~~

### Patch the image references in the Deployment manifests
~~~bash
sed -i 's#image: baranbartu/k-api-gateway:latest#image: mayinx/fastapi-gitlab-gateway:dev1#' k8s/base/gateway-deployment.yaml
sed -i 's#image: baranbartu/k-users:latest#image: mayinx/fastapi-gitlab-users:dev1#' k8s/base/users-deployment.yaml
sed -i 's#image: baranbartu/k-orders:latest#image: mayinx/fastapi-gitlab-orders:dev1#' k8s/base/orders-deployment.yaml

grep -R "image:" -n k8s/base/*deployment.yaml
~~~

### Remove the broken Kompose-generated `/app` ConfigMap mounts
~~~bash
cp k8s/base/gateway-deployment.yaml k8s/base/gateway-deployment.yaml.bak
cp k8s/base/users-deployment.yaml k8s/base/users-deployment.yaml.bak
cp k8s/base/orders-deployment.yaml k8s/base/orders-deployment.yaml.bak

sed -i '38,45d' k8s/base/gateway-deployment.yaml
sed -i '35,42d' k8s/base/users-deployment.yaml
sed -i '35,42d' k8s/base/orders-deployment.yaml
~~~

### Redeploy and verify rollout
~~~bash
kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/gateway-deployment.yaml \
  -f k8s/base/users-deployment.yaml \
  -f k8s/base/orders-deployment.yaml

kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
kubectl rollout status deployment/users -n fastapi-gitlab-dev
kubectl rollout status deployment/orders -n fastapi-gitlab-dev

kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
~~~

### Verify Kubernetes access
~~~bash
kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
~~~

In a second terminal:
~~~bash
curl -I http://localhost:9001/docs
~~~

### Cleanup
~~~bash
docker compose down
~~~

### Success criteria
- all 3 Deployments roll out successfully
- `gateway`, `users`, and `orders` log clean startup
- `curl -I http://localhost:9001/docs` returns `200 OK`

---

## Step 08 - Scaffold a minimal Helm chart from the working manifests

### Create the Helm chart scaffold
~~~bash
# Verify Helm is available locally.
helm version

# Create the chart scaffold.
mkdir -p charts
helm create charts/fastapi-gitlab
~~~

### Freeze the currently working manifest set
~~~bash
# Create a stable copy of the currently trusted working manifests.
mkdir -p k8s/final-dev-snapshot

cp k8s/base/gateway-deployment.yaml k8s/final-dev-snapshot/
cp k8s/base/users-deployment.yaml k8s/final-dev-snapshot/
cp k8s/base/orders-deployment.yaml k8s/final-dev-snapshot/
cp k8s/base/gateway-service.yaml k8s/final-dev-snapshot/
cp k8s/base/users-service.yaml k8s/final-dev-snapshot/
cp k8s/base/orders-service.yaml k8s/final-dev-snapshot/
cp k8s/base/gateway--env-configmap.yaml k8s/final-dev-snapshot/
cp k8s/base/users--env-configmap.yaml k8s/final-dev-snapshot/
cp k8s/base/orders--env-configmap.yaml k8s/final-dev-snapshot/
~~~

### Replace the default Helm example templates with the working manifests
~~~bash
# Remove Helm's default example templates.
rm -f charts/fastapi-gitlab/templates/deployment.yaml \
      charts/fastapi-gitlab/templates/service.yaml \
      charts/fastapi-gitlab/templates/serviceaccount.yaml \
      charts/fastapi-gitlab/templates/hpa.yaml \
      charts/fastapi-gitlab/templates/ingress.yaml \
      charts/fastapi-gitlab/templates/httproute.yaml \
      charts/fastapi-gitlab/templates/NOTES.txt

rm -rf charts/fastapi-gitlab/templates/tests

# Copy the known-good manifests into the Helm chart templates directory.
cp k8s/final-dev-snapshot/*.yaml charts/fastapi-gitlab/templates/
~~~

### Verify the chart structure and validity
~~~bash
tree -L 2 charts/fastapi-gitlab
helm lint charts/fastapi-gitlab
~~~

### Success criteria
- Helm is available locally
- `charts/fastapi-gitlab/` exists
- the chart `templates/` directory contains the copied working manifests
- `helm lint charts/fastapi-gitlab` passes

---

## Step 09 - Render, install, and verify the Helm chart in QA

### Prepare kubeconfig for Helm
~~~bash
mkdir -p ~/.kube
kubectl config view --raw > ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config

helm version
kubectl cluster-info
~~~

### Prepare the chart templates for reusable installation
~~~bash
grep -R "namespace:" -n charts/fastapi-gitlab/templates

sed -i '/^[[:space:]]*namespace: fastapi-gitlab-dev$/d' charts/fastapi-gitlab/templates/*.yaml
sed -i '/^status:$/,$d' charts/fastapi-gitlab/templates/users-service.yaml
sed -i '/^status:$/,$d' charts/fastapi-gitlab/templates/orders-service.yaml
~~~

### Render the chart locally
~~~bash
helm template fastapi-gitlab charts/fastapi-gitlab -n fastapi-gitlab-qa > /tmp/fastapi-gitlab-rendered.yaml
grep -n "namespace:" /tmp/fastapi-gitlab-rendered.yaml | head -n 20
head -n 120 /tmp/fastapi-gitlab-rendered.yaml
~~~

### Install the QA Helm release
~~~bash
helm install fastapi-gitlab-qa charts/fastapi-gitlab -n fastapi-gitlab-qa
~~~

### Verify rollout
~~~bash
kubectl get all -n fastapi-gitlab-qa
kubectl rollout status deployment/gateway -n fastapi-gitlab-qa
kubectl rollout status deployment/users -n fastapi-gitlab-qa
kubectl rollout status deployment/orders -n fastapi-gitlab-qa
~~~

### Verify application access
~~~bash
kubectl port-forward -n fastapi-gitlab-qa deployment/gateway 9002:8000
~~~

In a second terminal:
~~~bash
curl -I http://localhost:9002/docs
~~~

### Success criteria
- Helm can access the cluster
- the chart renders without hardcoded `dev` namespace lines
- `helm install` succeeds in `fastapi-gitlab-qa`
- all 3 deployments are running in QA
- `curl -I http://localhost:9002/docs` returns `200 OK`

---

## Step 10 - Automate build, push, and multi-environment Helm deployment with GitLab CI

### Required GitLab CI/CD variables
Create these in the GitLab project settings:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `KUBE_CONFIG`
  - type: **File**
  - value: working kubeconfig content from the local k3s setup

### Pipeline behavior
- `smoke` validates the repo/tooling baseline
- `build` builds the 3 Docker images
- `push` pushes the images to Docker Hub
- `deploy_dev` deploys automatically to `fastapi-gitlab-dev`
- `deploy_qa` deploys automatically to `fastapi-gitlab-qa`
- `deploy_staging` deploys automatically to `fastapi-gitlab-staging`
- `deploy_prod` is **manual** and deploys to `fastapi-gitlab-prod`

### Verify pipeline success
- check GitLab pipeline graph
- check GitLab jobs list
- manually trigger `deploy_prod` on `main`

### Verify Kubernetes releases
~~~bash
kubectl get all -n fastapi-gitlab-dev
kubectl get all -n fastapi-gitlab-qa
kubectl get all -n fastapi-gitlab-staging
kubectl get all -n fastapi-gitlab-prod

helm list -A
~~~

### Verify local runtime access
~~~bash
kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
kubectl port-forward -n fastapi-gitlab-qa deployment/gateway 9002:8000
kubectl port-forward -n fastapi-gitlab-staging deployment/gateway 9003:8000
kubectl port-forward -n fastapi-gitlab-prod deployment/gateway 9004:8000
~~~

In another terminal:

~~~bash
curl -I http://localhost:9001/docs
curl -I http://localhost:9002/docs
curl -I http://localhost:9003/docs
curl -I http://localhost:9004/docs
~~~

---