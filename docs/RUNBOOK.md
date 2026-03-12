



## Step 03 - Validate the local microservices stack with Docker Compose

~~~bash
# Start the full 3-service stack locally and rebuild images from the current repo state
$ docker compose up --build -d

# Confirm that all expected services are running
docker compose ps

# Check the gateway logs for a clean application startup
docker compose logs --tail=50 gateway

# Verify that the public FastAPI docs endpoint responds successfully
# (the Swagger UI provides human-readable proof that the gateway is reachable) 
curl -I http://localhost:8001/docs

# Proof the backend is exposing the API contract by fetching the generated OpenAPI document
curl -s http://localhost:8001/openapi.json | head -c 300 && echo

~~~


## Step 04 - Prepare the Kubernetes target environments

~~~bash
# Check that the cluster is reachable and at least one node is ready.
$ kubectl get nodes -o wide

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

# Verify that all required namespaces now exist:
$ kubectl get namespaces
~~~