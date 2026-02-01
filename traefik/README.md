# Prerequisites
* **Certificates:** Valid SSL/TLS certificates must be present in the `certs/` directory.

  * Required files: `.crt` and `.key` (mapped via Docker Secrets).

* **Network:** The `traefik_traefik_proxy overlay network must be available. This is created automatically when deploying this stack, but external services must attach to it to be discovered.

# Configuration
Traefik uses static and dynamic configurations.
  Static configuration handles the core process settings. It can be either using: 
- Static file configuration
- "Command" in your compose file.

Dynamic configuration dictates how requests are processed. It can be either using:
- dynamic file configuration
- Labels (Docker, Kubernetes)


## 1. Static Configuration
The Static configuration defines the startup parameters of the Traefik process. These settings cannot be changed without restarting the service.
### [EntryPoints](https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/)
we define two primary entry points for traffic:
* **web (:80):** Configured to automatically redirect all traffic to `websecure` (HTTPS).
* **websecure (:443):** Handles all secure traffic.
* **HTTP/2:** Enabled with a custom max concurrent stream limit.
* **Transport:** Custom `readTimeout` and `idleTimeout` are set to **5 minutes** to prevent premature disconnection of long-lived requests.



### [Observability (Logs & Metrics)](https://doc.traefik.io/traefik/observability/logs/)

* **[General Logs](https://doc.traefik.io/traefik/observability/logs/):** Set to `INFO` level in `common` format.
* **[Access Logs](https://doc.traefik.io/traefik/observability/access-logs/):** Enabled in `common` format for auditing incoming requests.
* **[Metrics](https://doc.traefik.io/traefik/observability/metrics/prometheus/):** Prometheus metrics are enabled for integration with our monitoring stack.

### [Providers](https://doc.traefik.io/traefik/providers/overview/)

Traefik is configured to discover configurations from two sources:

* **[Docker Swarm](https://doc.traefik.io/traefik/providers/docker/):** Listens to the `/var/run/docker.sock` to auto-discover services running on the `traefik_traefik_proxy` network.
* **[File Provider](https://doc.traefik.io/traefik/providers/file/):** Watches the `/etc/traefik/dynamic` directory for changes to dynamic configuration files.

### [API & Dashboard](https://doc.traefik.io/traefik/operations/dashboard/)

* The API and Dashboard are enabled but set to `insecure: false`, meaning they are not exposed directly on a port but must be routed via a secure Router (configured in the Dynamic section).

---

## 2. Dynamic Configuration

*Defined in: `config/dynamic/main.yaml*`

The dynamic configuration handles routing, middlewares, and security settings. These can be hot-reloaded without restarting Traefik.

### [TLS Options & Hardening](https://www.google.com/search?q=https://doc.traefik.io/traefik/https/tls/%23tls-options)

We enforce strict security policies for HTTPS connections:

* **Min Version:** TLS 1.3.
* **Cipher Suites:** Whitelisted to modern, secure suites only (e.g., `TLS_AES_128_GCM_SHA256`).
* **Session Tickets:** Disabled for security.

### [Routers & Services](https://doc.traefik.io/traefik/routing/routers/)

* **Dashboard Router:** The Traefik dashboard is exposed at `Host(dashboard.lab.local)` over the `websecure` entrypoint.
* **Internal Service:** The dashboard routes to the internal `api@internal` service.

### [Middlewares](https://doc.traefik.io/traefik/middlewares/overview/)

* **[BasicAuth](https://doc.traefik.io/traefik/middlewares/http/basicauth/):** The dashboard is protected by a `dashboard-auth` middleware containing the hashed credentials for the `admin` user.

---

## 3. Deployment (Docker Swarm)

*Defined in: `compose.yaml*`

The service is deployed as a global agent on the cluster manager nodes.

### [Swarm Mode Settings](https://www.google.com/search?q=https://doc.traefik.io/traefik/providers/docker/%23docker-swarm-mode)

* **Placement:** Constrained to `node.role == manager` to ensure access to the Docker socket.
* **Mode:** `global` (one instance per manager node).
* **Networking:** Uses `host` mode for ports 80/443 to bypass the Swarm routing mesh for maximum performance and preservation of client IPs.

### [Secrets & Configs](https://docs.docker.com/engine/swarm/secrets/)

* **Configs:** `static.yaml` and `main.yaml` are mounted as Docker Configs to ensure immutability.
* **Secrets:** `local.crt` and `local.key` are mounted as Docker Secrets for secure TLS termination.

## Usage

### Deploy

```bash
docker stack deploy -c compose.yaml traefik
```

### Add a Service

To expose a service, two conditions must be met:
1. **Labels:** Add the appropriate Traefik labels to the deploy block.
2. **Network:** The service **must** be connected to the `traefik_traefik_proxy` network (external).

```yaml
services:
  my-app:
    networks:
      - traefik_traefik_proxy
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.my-app.rule=Host(`app.lab.local`)"
        - "traefik.http.routers.my-app.entrypoints=websecure"
        - "traefik.http.routers.my-app.tls=true"
        - "traefik.http.services.my-app.loadbalancer.server.port=80"

networks:
  traefik_traefik_proxy:
    external: true
```
