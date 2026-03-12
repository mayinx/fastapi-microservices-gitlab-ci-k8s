# FastAPI Microservices on Kubernetes with GitLab CI, DockerHub, and k3s

Portfolio-oriented DevOps exam project based on an upstream FastAPI microservices application. The project demonstrates local runtime validation, GitLab CI smoke testing, Docker image publication to DockerHub, Kubernetes manifest generation from Docker Compose, and successful deployment to a local single-node k3s cluster.

## Project goal

Take an existing microservices-style FastAPI application and move it through a realistic DevOps delivery path:

- validate the application locally with Docker Compose
- prepare CI execution via a local GitLab shell runner
- convert the Compose setup into Kubernetes manifests
- patch and adapt the generated manifests for Kubernetes
- publish application images to DockerHub
- deploy and verify the application in a Kubernetes namespace on local k3s

## Stack

- **GitLab CI**
- **Docker Engine**
- **Docker Compose**
- **DockerHub**
- **Kubernetes**
- **k3s**
- **Kompose**
- **FastAPI**
- **kubectl**

## Application overview

The upstream application consists of 3 FastAPI-based services:

- `gateway` - public API gateway, routing, auth/authz
- `users` - user management and CRUD-style operations
- `orders` - authenticated order creation and retrieval

The gateway is the public entrypoint and communicates with `users` and `orders` internally.

## DevOps scope implemented

- Imported upstream GitHub repository into an own public GitLab project
- Reused local GitLab shell runner for CI smoke execution
- Validated local runtime with Docker Compose
- Created project-specific Kubernetes namespaces for `dev`, `qa`, `staging`, and `prod`
- Generated initial Kubernetes manifests from `docker-compose.yml` with Kompose
- Added missing internal Kubernetes Services for `users` and `orders`
- Published application images to a user-owned DockerHub namespace
- Patched Deployment manifests to use those images
- Removed broken Kompose-generated `/app` ConfigMap mounts that hid application code
- Successfully deployed the application into `fastapi-gitlab-dev`
- Verified gateway access through Kubernetes port-forwarding

## Final deployment flow

1. Upstream app imported into an own GitLab project
2. Local Compose runtime validated
3. Kubernetes namespaces prepared
4. Initial manifests generated with Kompose
5. Missing internal Services added
6. Local images published to DockerHub
7. Deployment manifests patched and hotfixed
8. Application deployed successfully to `fastapi-gitlab-dev`
9. Gateway verified via Kubernetes port-forward and HTTP check

## What works

- GitLab CI smoke pipeline runs successfully on the local shell runner
- Docker Compose runtime works locally
- Kubernetes namespaces for `dev`, `qa`, `staging`, `prod` exist
- `gateway`, `users`, and `orders` deploy successfully on local k3s
- Kubernetes internal service discovery works for `users` and `orders`
- Gateway is reachable through Kubernetes port-forwarding
- User-owned application images are available on DockerHub

## Key engineering fixes

This project included two realistic Kubernetes migration fixes:

- **Image source fix**  
  The first Kubernetes deployment failed because the generated Deployments referenced upstream image names that the local k3s cluster could not pull. The fix was to retag and publish the local images to a user-owned DockerHub namespace and patch the Deployment manifests accordingly.

- **Kompose volume-mount fix**  
  Kompose generated ConfigMap mounts onto `/app`, which hid application code already baked into the images. This caused Python import errors in `gateway` and `users`. The fix was to remove those `/app` ConfigMap mounts while keeping the generated env ConfigMaps.

## Evidence

Add or link screenshots / proof such as:

- successful GitLab CI smoke pipeline
- local Compose Swagger UI
- `kubectl get all -n fastapi-gitlab-dev`
- successful `curl -I http://localhost:9001/docs`
- DockerHub image repositories

## Documentation

- [`RUNBOOK.md`](./RUNBOOK.md) - clean happy-path operator guide
- [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) - full implementation and troubleshooting log

## Next steps

- extend GitLab CI from smoke checks to automated build / push / deploy
- package the final Kubernetes setup as Helm charts
- add environment promotion flow for `qa`, `staging`, and `prod`
- add manual production gate for `main`
- add probes and cleaner Kubernetes health validation




-----------



# PROJET GITLAB DATASCIENTEST


# Microservices, API Gateway, Authentification avec FastAPI

- Ce référentiel est composé d'un ensemble de petits microservices prenant en compte l'approche de la passerelle API
- Le nombre prévu de microservices était de deux, mais étant donné que les services
   ne doivent pas créer de dépendance les uns sur les autres pour empêcher le SPOF, également pour éviter les codes en double,
   j'ai décidé de mettre une passerelle api devant qui fait l'authentification JWT pour les deux services
   dont je suis inspiré par Netflix/Zuul
- Nous avons 3 services dont une passerelle.
- Seule la passerelle peut accéder aux microservices internes via le réseau interne (utilisateurs, commandes)

## Services

- gateway : Construite au-dessus de FastAPI, simple passerelle api dont le seul devoir est de rendre propre
   routage tout en gérant l'authentification et l'autorisation
- utilisateurs (a.k.a admin): conserve les informations de l'utilisateur dans sa propre fausse base de données (système de fichiers).
   Peut être exécuté de simples opérations CRUD via le service. Il y a aussi un autre
   point de terminaison pour la connexion, mais le client est extrait de la réponse réelle. Ainsi, le service passerelle
   gérera la réponse de connexion et générera le jeton jwt en conséquence.
- commandes : Les utilisateurs (abonnés - authentification) peuvent créer et consulter (leurs - autorisations) commandes.

## Exécuttion
- check ./gateway/.env => 2 URL de services sont définies sur la base de la conf de douze facteurs
- docker-composer --build
- visitez l'adresse => http://localhost:8001/docs

# Exemples de requêtes
- Il existe déjà 2 utilisateurs dans la base de données des utilisateurs
- obtenir un jeton api avec l'utilisateur administrateur
  ```
  curl --header "Content-Type: application/json" \
       --request POST \
       --data '{"username":"admin","password":"a"}' \
       http://localhost:8001/api/login
  ```
- Vous verrez quelque chose de similaire à ci-dessous
  ```
  {"access_token":"***","token_type":"bearer"}
  ```
- utiliser ce jeton pour faire des demandes au niveau administratif
  ```
  curl --header "Content-Type: application/json" \
       --header "Authorization: Bearer ***" \
       --request GET \
       http://localhost:8001/api/users
  ```
- Des essais similaires peuvent également être effectués avec l'utilisateur par défaut pour créer et afficher les commandes


##Diagramme
![ScreenShot](https://github.com/DataScientest/gitlab_devops_exams/blob/main/diagram.png)

##Documentation Page
![ScreenShot](https://github.com/DataScientest/gitlab_devops_exams/blob/main/docs.png)
