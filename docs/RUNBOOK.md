# 🧭 Runbook (TL;DR): FastAPI Microservices CI/CD Pipeline with GitLab, Docker Hub, k3s, and Helm

> ## 👤 About
> This operational runbook is the short, command-first version of the project setup, excecution and verification flow.  
> It’s meant as a quick reference for reruns without the long-form diary.  
> For the full narrative log, see: **[docs/IMPLEMENTATION.md](IMPLEMENTATION.md)**.

---

## 📌 Index (top-level)

- [**Step 01 - Import upstream repo and prepare local working copy**](#step-01---import-upstream-repo-and-prepare-local-working-copy)
- [**Step 02 - Run initial CI smoke test on the local shell runner**](#step-02---run-initial-ci-smoke-test-on-the-local-shell-runner)
- [**Step 03 - Validate the local microservices stack with Docker Compose**](#step-03---validate-the-local-microservices-stack-with-docker-compose)
- [**Step 04 - Prepare project-specific Kubernetes target environments**](#step-04---prepare-project-specific-kubernetes-target-environments)
- [**Step 05 - Generate initial Kubernetes manifests from Compose with Kompose**](#step-05---generate-initial-kubernetes-manifests-from-compose-with-kompose)
- [**Step 06 - Prepare the Kubernetes manifests for the first successful dev deployment**](#step-06---prepare-the-kubernetes-manifests-for-the-first-successful-dev-deployment)
- [**Step 07 - Deploy the corrected manifests to dev and verify the successful Kubernetes runtime**](#step-07---deploy-the-corrected-manifests-to-dev-and-verify-the-successful-kubernetes-runtime)
- [**Step 08 - Scaffold a minimal Helm chart from the working manifests**](#step-08---scaffold-a-minimal-helm-chart-from-the-working-manifests)
- [**Step 09 - Render, install, and verify the Helm chart in QA**](#step-09---render-install-and-verify-the-helm-chart-in-qa)
- [**Step 10 - Parameterize the Helm chart and automate build, push, and multi-environment deployment with GitLab CI**](#step-10---parameterize-the-helm-chart-and-automate-build-push-and-multi-environment-deployment-with-gitlab-ci)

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

## Step 06 - Prepare the Kubernetes manifests for the first successful dev deployment


### Apply the generated base manifests once to create the existing baseline objects

~~~bash
kubectl apply -n fastapi-gitlab-dev -f k8s/base
~~~

### Generate the missing internal Service manifests

~~~bash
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
~~~

### Publish the locally built images to Docker Hub

~~~bash
docker login

docker tag baranbartu/k-api-gateway:latest mayinx/fastapi-gitlab-gateway:dev1
docker tag baranbartu/k-users:latest mayinx/fastapi-gitlab-users:dev1
docker tag baranbartu/k-orders:latest mayinx/fastapi-gitlab-orders:dev1

docker push mayinx/fastapi-gitlab-gateway:dev1
docker push mayinx/fastapi-gitlab-users:dev1
docker push mayinx/fastapi-gitlab-orders:dev1
~~~

### Correct the 3 Deployment manifests

Open and edit these files:

- `k8s/base/gateway-deployment.yaml`
- `k8s/base/users-deployment.yaml`
- `k8s/base/orders-deployment.yaml`

#### 1) Replace the incorrect image references

In `k8s/base/gateway-deployment.yaml`:

~~~yaml
image: baranbartu/k-api-gateway:latest
~~~

becomes:

~~~yaml
image: mayinx/fastapi-gitlab-gateway:dev1
~~~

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

#### 2) Remove the broken `/app` ConfigMap mounts

In each of the 3 Deployment files:

- keep the envFrom section that references the corresponding `*-env` ConfigMap
- remove the `volumeMounts` block that mounts `/app`
- remove the matching top-level `volumes` block that references the corresponding `*-cm0` ConfigMap

Representative example of what must be removed:

~~~yaml
volumeMounts:
  - mountPath: /app
    name: gateway-cm0
~~~

and:

~~~yaml
volumes:
  - configMap:
      name: gateway-cm0
    name: gateway-cm0
~~~

#### Verify the corrected manifests before deployment

~~~bash
kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/users-service.yaml \
  -f k8s/base/orders-service.yaml

grep -R "image:" -n k8s/base/*deployment.yaml
grep -R "cm0" -n k8s/base/*deployment.yaml
~~~

### Success criteria

- `users-service.yaml` and `orders-service.yaml` exist
- all 3 Deployment files point to `mayinx/...:dev1`
- `grep -R "cm0" -n k8s/base/*deployment.yaml` returns no output

---

## Step 07 - Deploy the corrected manifests to dev and verify the successful Kubernetes runtime

### Apply the corrected Services and Deployments

~~~bash
kubectl apply -n fastapi-gitlab-dev \
  -f k8s/base/users-service.yaml \
  -f k8s/base/orders-service.yaml \
  -f k8s/base/gateway-deployment.yaml \
  -f k8s/base/users-deployment.yaml \
  -f k8s/base/orders-deployment.yaml
~~~

### Verify rollout and runtime logs

~~~bash
kubectl rollout status deployment/gateway -n fastapi-gitlab-dev
kubectl rollout status deployment/users -n fastapi-gitlab-dev
kubectl rollout status deployment/orders -n fastapi-gitlab-dev

kubectl logs deployment/gateway -n fastapi-gitlab-dev --tail=100
kubectl logs deployment/users -n fastapi-gitlab-dev --tail=100
kubectl logs deployment/orders -n fastapi-gitlab-dev --tail=100
~~~

### Verify Kubernetes access through the gateway

~~~bash
kubectl port-forward -n fastapi-gitlab-dev deployment/gateway 9001:8000
~~~

In a second terminal:

~~~bash
curl -I http://localhost:9001/docs
~~~


### Verify authenticated API interaction

~~~bash
curl -s \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"username":"admin","password":"a"}' \
  http://localhost:9001/api/login
~~~

Then use the returned token:

~~~bash
curl -s \
  -H "Authorization: Bearer <PASTE_TOKEN_HERE>" \
  http://localhost:9001/api/users
~~~


### Cleanup local Compose stack

~~~bash
docker compose down
~~~

### Success criteria

- all 3 Deployments roll out successfully

- `gateway`, `users`, and `orders` show clean startup logs

- `curl -I http://localhost:9001/docs` returns `200 OK`

- the old local Compose stack is stopped to avoid later port confusion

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

## Step 10 - Parameterize the Helm chart and automate build, push, and multi-environment deployment with GitLab CI

### Create the required GitLab CI/CD variables

Create these variables in the GitLab project settings:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `KUBE_CONFIG`
  - type: **File**
  - value: the working kubeconfig content from the local k3s setup

### Parameterize the Helm chart for CI-driven image injection

#### Extend `charts/fastapi-gitlab/values.yaml`

Append these image blocks near the end of `charts/fastapi-gitlab/values.yaml`:

~~~yaml
gateway:
  image:
    repository: mayinx/fastapi-gitlab-gateway
    tag: dev1
    pullPolicy: Always

users:
  image:
    repository: mayinx/fastapi-gitlab-users
    tag: dev1
    pullPolicy: Always

orders:
  image:
    repository: mayinx/fastapi-gitlab-orders
    tag: dev1
    pullPolicy: Always
~~~

#### Replace the static image lines in the 3 Helm Deployment templates

In:

- `charts/fastapi-gitlab/templates/gateway-deployment.yaml`
- `charts/fastapi-gitlab/templates/users-deployment.yaml`
- `charts/fastapi-gitlab/templates/orders-deployment.yaml`

replace the fixed image section

~~~yaml
image: mayinx/fastapi-gitlab-...:dev1
imagePullPolicy: Always
~~~

with the values-driven form:

~~~yaml
image: "{{ .Values.<service>.image.repository }}:{{ .Values.<service>.image.tag }}"
imagePullPolicy: {{ .Values.<service>.image.pullPolicy }}
~~~

Use the correct value path per file:

- gateway: `.Values.gateway.image.*`
- users: `.Values.users.image.*`
- orders: `.Values.orders.image.*`

### Verify the parameterized chart before wiring it into CI

~~~bash
helm lint charts/fastapi-gitlab

helm template fastapi-gitlab charts/fastapi-gitlab -n fastapi-gitlab-dev > /tmp/fastapi-gitlab-final-rendered.yaml

head -n 120 /tmp/fastapi-gitlab-final-rendered.yaml
~~~

### Replace `.gitlab-ci.yml` with the final multi-stage pipeline

The final pipeline should implement this flow:

- `smoke`
- `build`
- `push`
- `deploy_dev`
- `deploy_qa`
- `deploy_staging`
- `deploy_prod`

It should:
- build the 3 service images with `$CI_COMMIT_SHORT_SHA` as tag
- push those images to Docker Hub
- deploy the Helm chart automatically to:
  - `fastapi-gitlab-dev`
  - `fastapi-gitlab-qa`
  - `fastapi-gitlab-staging`
- keep `deploy_prod` manual on `main`

### Commit and push the final automation setup

~~~bash
git add charts/fastapi-gitlab/values.yaml \
        charts/fastapi-gitlab/templates/ \
        .gitlab-ci.yml

git commit -m "Automate Docker build/push and Helm deployment with GitLab CI"
git push origin main
~~~

### Verify pipeline success in GitLab

- confirm that the pipeline stages succeed in order:
  - `smoke`
  - `build`
  - `push`
  - `deploy_dev`
  - `deploy_qa`
  - `deploy_staging`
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

### Success criteria

- the Helm chart is parameterized for dynamic image injection
- the final `.gitlab-ci.yml` is pushed to GitLab
- the pipeline builds and pushes commit-tagged images
- `dev`, `qa`, and `staging` deploy automatically
- `prod` deploys manually
- all 4 environments respond successfully on their forwarded local ports

---