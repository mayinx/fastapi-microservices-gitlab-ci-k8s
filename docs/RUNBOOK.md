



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