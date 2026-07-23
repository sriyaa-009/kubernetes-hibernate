# Kubernetes Multi-Tier Deployment

A hands-on learning project deploying a containerized, multi-tier web application on Kubernetes, covering service networking, Ingress-based routing, DNS-based service discovery, and persistent storage.

> **Attribution:** This project is based on the "vprofile" DevOps tutorial project (originally by hkhcoder). It was completed as a hands-on exercise to learn Kubernetes deployment and networking concepts — not designed from scratch. Configuration files and structure follow the tutorial; this repo documents what was built and learned while working through it.

---

## Architecture

The application is split into five containerized tiers, each deployed as a separate Kubernetes Deployment and exposed via its own Service:

| Tier | Technology | Purpose |
|---|---|---|
| Web | Nginx | Reverse proxy / static front end |
| App | Java (Tomcat) | Application server |
| Database | MySQL | Persistent data store |
| Cache | Memcached | In-memory caching layer |
| Message Queue | RabbitMQ | Asynchronous messaging between services |

**Traffic flow:** Ingress → Web (Nginx) → App (Java) → DB / Cache / MQ

---

## Kubernetes Concepts Used

- **Deployments** — one per tier (app, db, memcache, rabbitmq), each managing pod replicas and container specs.
- **Services (ClusterIP)** — internal-only networking, exposing each tier to the others by name (e.g., `vprodb`, `vpromc`, `vpromq01`) instead of by pod IP.
- **Ingress (Nginx Ingress Controller)** — host-based Layer 7 routing, routing external traffic on `vprofile.hkhinfoteck.xyz` to the internal app service on port 8080.
- **DNS-based service discovery** — init containers use `nslookup` against Kubernetes' internal DNS (`<service>.<namespace>.svc.cluster.local`) to block app startup until the database and cache services are reachable, avoiding race conditions on boot.
- **PersistentVolumeClaim (PVC)** — a 3Gi `ReadWriteOnce` volume backing the MySQL data directory, so database data survives pod restarts.
- **Secrets** — database and RabbitMQ credentials stored as base64-encoded Kubernetes Secrets rather than hardcoded in plaintext, injected into containers via environment variables.
- **Init containers** — used both for dependency-readiness checks (`vproapp`) and one-time cleanup tasks (removing a stray `lost+found` directory from the MySQL volume before the DB container starts).

---

## Repository Structure

```
Docker-files/
├── web/          # Nginx Dockerfile + config
├── app/          # Java app Dockerfile (includes a multistage build variant)
└── db/           # MySQL Dockerfile + DB backup/seed SQL

kubedefs/
├── appdeploy.yaml     # App tier Deployment
├── appservice.yaml    # App tier Service (ClusterIP)
├── appingress.yaml    # Ingress rule (host-based routing)
├── dbdeploy.yaml      # MySQL Deployment
├── dbservice.yaml     # MySQL Service
├── dbpvc.yaml         # Persistent volume claim for MySQL data
├── mcdep.yaml         # Memcached Deployment
├── mcservice.yaml     # Memcached Service
├── rmqdeploy.yaml     # RabbitMQ Deployment
├── rmqservice.yaml    # RabbitMQ Service
└── secret.yaml        # DB and RabbitMQ credentials (Kubernetes Secret)

docker-compose.yml     # Local multi-container setup (non-Kubernetes alternative)
```

---

## What I Learned

- How Kubernetes Services abstract away pod IPs, letting containers reliably reach each other by stable DNS names even as pods are recreated.
- How Ingress controllers handle host-based routing at Layer 7, separate from the Layer 4 routing that Services handle.
- Why init containers matter in multi-tier deployments — without dependency checks, the app tier can crash-loop trying to reach a database that isn't ready yet.
- The difference between ephemeral pod storage and persistent storage via PVCs, and why stateful components like databases need the latter.
- Basic Kubernetes Secret management as a safer alternative to hardcoding credentials in deployment manifests.

---

## Running It

**Prerequisites:** a running Kubernetes cluster (e.g., Minikube) and an Nginx Ingress Controller installed.

```bash
# Apply all manifests
kubectl apply -f kubedefs/

# Check that all pods are running
kubectl get pods

# Check services
kubectl get svc
```

Update the `host` field in `appingress.yaml` to match your own domain or local hosts-file entry before applying.

---

## Tech Stack

Kubernetes, Docker, Nginx, MySQL, RabbitMQ, Memcached, Java (Tomcat)
