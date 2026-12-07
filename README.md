# Containerized Infrastructure Provisioning API

A containerized Python REST API that simulates infrastructure machine provisioning.

**Related repositories**

- [GitOps deployment configuration](https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps)
- [Docker Hub image](https://hub.docker.com/r/ilaygueta/ilay-infrastructure-api)
- [Terraform AWS builder](https://github.com/IlayGueta/DevopsProject-infrastructure-Terraform) — separate infrastructure exercise.

The application is built with Flask, validates machine data with Pydantic, stores machine records in a JSON file, and can run locally, inside a Docker container, or inside Kubernetes using Helm.

---

## Features

- Runs as a persistent web service
- Listens on port `5000`
- Returns JSON responses
- Provides a health-check endpoint
- Displays all provisioned machines
- Creates new machines through an HTTP `POST` request
- Validates machine name, operating system, CPU, and RAM
- Prevents duplicate machine names
- Simulates infrastructure provisioning
- Can be built and executed as a Docker image
- Public Docker image available through Docker Hub
- Kubernetes deployment using Helm
- Configurable replica count
- Configurable Kubernetes resource requests and limits
- Kubernetes readiness and liveness health probes
- Internal Kubernetes Service
- NGINX Ingress support
- Jenkins CI pipeline with Trivy, SonarQube and a smoke test
- GitOps delivery through Argo CD
- Environment-specific Helm values
- Helm upgrade and rollback support for standalone Helm releases

---

## Technologies

- Python 3.12
- Flask
- Pydantic
- Docker
- Docker Hub
- Kubernetes
- Helm
- NGINX Ingress Controller
- Jenkins
- Trivy
- SonarQube
- Argo CD
- Git

---

## Project Structure

```text
.
├── app.py
├── Dockerfile
├── Jenkinsfile
├── Jenkinsfile.docker
├── .dockerignore
├── .gitignore
├── requirements.txt
├── README.md
│
├── chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-dev.yaml
│   ├── values-qa.yaml
│   ├── values-prd.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       └── NOTES.txt
│
├── configs/
│   └── instances.json
│
├── logs/
│
├── scripts/
│   └── install_nginx.sh
│
└── src/
    ├── automation.py
    ├── constants.py
    ├── exceptions.py
    ├── infra_simulator.py
    └── machine.py
```

### Main Files

- `app.py` — Flask application and REST API endpoints
- `src/automation.py` — machine creation, validation flow, storage, and provisioning logic
- `src/machine.py` — Pydantic model and machine validation
- `src/infra_simulator.py` — infrastructure provisioning simulation
- `configs/instances.json` — stores created machine records
- `scripts/install_nginx.sh` — installation simulation script
- `Dockerfile` — instructions for building the Docker image
- `.dockerignore` — excludes unnecessary files from the Docker build context
- `chart/Chart.yaml` — Helm chart metadata
- `Jenkinsfile` — active Kubernetes-agent CI and GitOps publishing pipeline
- `Jenkinsfile.docker` — separate Docker pipeline using a Jenkins shared library
- `chart/values.yaml` — shared Helm defaults
- `chart/values-dev.yaml`, `chart/values-qa.yaml`, `chart/values-prd.yaml` — environment-specific overrides
- `chart/templates/deployment.yaml` — Kubernetes Deployment
- `chart/templates/service.yaml` — Kubernetes Service
- `chart/templates/ingress.yaml` — Kubernetes Ingress
- `chart/templates/_helpers.tpl` — reusable Helm template helper
- `chart/templates/NOTES.txt` — usage information displayed by Helm after deployment

---

## API Endpoints

### Application Information

```http
GET /
```

Example response:

```json
{
  "application": "Infrastructure Provisioning API",
  "message": "The containerized infrastructure application is running!",
  "endpoints": {
    "health": "GET /health",
    "get_machines": "GET /machines",
    "create_machine": "POST /machines"
  }
}
```

### Health Check

```http
GET /health
```

Example response:

```json
{
  "status": "healthy"
}
```

### Get All Machines

```http
GET /machines
```

Example response:

```json
{
  "machines": [
    {
      "name": "web01",
      "os": "ubuntu",
      "cpu": "2vcpu",
      "ram": "4gb"
    }
  ]
}
```

### Create a Machine

```http
POST /machines
```

Request body:

```json
{
  "name": "web01",
  "os": "ubuntu",
  "cpu": "2vcpu",
  "ram": "4gb"
}
```

Successful response:

```json
{
  "message": "Machine created successfully",
  "machine": {
    "name": "web01",
    "os": "ubuntu",
    "cpu": "2vcpu",
    "ram": "4gb"
  }
}
```

Possible HTTP status codes:

- `201 Created` — machine created successfully
- `400 Bad Request` — missing or invalid data
- `409 Conflict` — machine name already exists
- `500 Internal Server Error` — unexpected application error

---

## Allowed Machine Values

### Operating Systems

```text
ubuntu
centos
```

### CPU

Use the format:

```text
2vcpu
```

Supported values depend on the validation rules defined in the project.

### RAM

Use the format:

```text
4gb
```

Supported values depend on the validation rules defined in the project.

---

## Run Locally Without Docker

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

On Windows, the Python launcher can also be used:

```powershell
py app.py
```

Open the application:

```text
http://localhost:5000
```

---

## Build the Docker Image

From the project root directory, run:

```bash
docker build -t ilay-infrastructure-api .
```

Verify that the image was created:

```bash
docker images
```

---

## Run the Docker Container

Run the container in detached mode:

```bash
docker run -d \
  --name ilay-app \
  --rm \
  -p 5000:5000 \
  ilay-infrastructure-api
```

PowerShell single-line version:

```powershell
docker run -d --name ilay-app --rm -p 5000:5000 ilay-infrastructure-api
```

Open:

```text
http://localhost:5000
```

---

## Test the API

### Browser

```text
http://localhost:5000
http://localhost:5000/health
http://localhost:5000/machines
```

### PowerShell — Create a Machine

```powershell
$body = @{
    name = "web01"
    os   = "ubuntu"
    cpu  = "2vcpu"
    ram  = "4gb"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://127.0.0.1:5000/machines" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

### curl

```bash
curl -X POST http://localhost:5000/machines \
  -H "Content-Type: application/json" \
  -d '{
    "name": "web01",
    "os": "ubuntu",
    "cpu": "2vcpu",
    "ram": "4gb"
  }'
```

---

## Container Management

Show running containers:

```bash
docker ps
```

View application logs:

```bash
docker logs ilay-app
```

Follow logs continuously:

```bash
docker logs -f ilay-app
```

Stop the container:

```bash
docker stop ilay-app
```

Because the container is started with `--rm`, it is removed automatically after it stops. The Docker image remains available locally.

---

## Data Persistence

Machine records are stored in:

```text
configs/instances.json
```

By default, changes made inside a running Docker container are removed when the container is deleted.

For persistent Docker storage, mount the configuration directory as a bind mount.

### PowerShell

```powershell
docker run -d `
  --name ilay-app `
  --rm `
  -p 5000:5000 `
  -v "${PWD}/configs:/home/app/configs" `
  ilay-infrastructure-api
```

### Linux / Git Bash

```bash
docker run -d \
  --name ilay-app \
  --rm \
  -p 5000:5000 \
  -v "$(pwd)/configs:/home/app/configs" \
  ilay-infrastructure-api
```

### Kubernetes Note

The current Helm deployment does not configure persistent Kubernetes storage.

The application stores machine data locally inside each Pod. For this reason, the default Helm configuration uses one replica.

Data written inside a Pod may be lost if that Pod is deleted or replaced. QA and PRD demonstrate two and three replicas in their manifests, but are not deployed. Separate Pods do not share their JSON files; production use would require a suitable shared data store and coordinated writes.

---

## Docker Hub

The application image is publicly available on Docker Hub:

```text
ilaygueta/ilay-infrastructure-api:1.0.0
```

Pull the image:

```bash
docker pull ilaygueta/ilay-infrastructure-api:1.0.0
```

Run it:

```bash
docker run -d -p 5000:5000 ilaygueta/ilay-infrastructure-api:1.0.0
```

The public Docker Hub image also allows Kubernetes nodes to pull the application image automatically during Helm deployment.

---

# Kubernetes Deployment with Helm

The application includes a Helm chart under:

```text
chart/
```

The chart defines the following Kubernetes resources and settings:

- Kubernetes Deployment
- Kubernetes Service
- Kubernetes Ingress
- Readiness probe
- Liveness probe
- Resource requests and limits

---

## Prerequisites

Before rendering or installing the chart, make sure the following are available:

- Docker
- Kubernetes cluster
- `kubectl`
- Helm
- NGINX Ingress Controller

Verify that Kubernetes is running:

```bash
kubectl get nodes
```

---

## Helm Configuration

Default Helm values are defined in:

```text
chart/values.yaml
```

Shared defaults (the active DEV Ingress host is overridden by `values-dev.yaml`):

```yaml
replicaCount: 1

image:
  repository: ilaygueta/ilay-infrastructure-api
  tag: "1.0.0"
  pullPolicy: IfNotPresent

app:
  port: 5000

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: nginx
  host: infrastructure.local
  path: /
  pathType: Prefix

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

The Flask application listens inside the container on:

```text
5000
```

The Kubernetes Service exposes:

```text
80
```

and forwards traffic to the application on port `5000`.

The traffic flow is:

```text
Client -> NGINX Ingress Controller (Host / Path rules)
       -> Application Service :80 -> Pod / Flask :5000
```

---

## Environment-specific configuration

Helm automatically loads `chart/values.yaml`. Passing an environment file with `-f` overrides the corresponding defaults, and CLI values supplied with `--set` or `--set-string` have higher priority. The Jenkins pipeline explicitly selects `values-dev.yaml` and sets the image tag to the build number.

| Setting | DEV | QA | PRD |
| --- | --- | --- | --- |
| Helm values override | `chart/values-dev.yaml` | `chart/values-qa.yaml` | `chart/values-prd.yaml` |
| Resource name and application label | `ilay-infrastructure-api` | `ilay-infrastructure-api-qa` | `ilay-infrastructure-api-prd` |
| Replicas | 1 | 2 | 3 |
| CPU request / limit per container | 100m / 500m | 150m / 600m | 200m / 1000m |
| Memory request / limit per container | 128Mi / 256Mi | 192Mi / 384Mi | 256Mi / 512Mi |
| Ingress host | `dev.infrastructure.local` | `qa.infrastructure.local` | `prd.infrastructure.local` |
| Manifest updates | Jenkins | Manual rendering | Manual rendering |
| Argo CD deployment | Active (`hr`) | Not configured | Not configured |

QA and PRD settings demonstrate environment separation; they are not capacity recommendations or tested production configurations. The release name is independent of the values file and is used by `_helpers.tpl` to generate consistent resource names and labels.

---

## Jenkins CI and GitOps delivery

```mermaid
flowchart LR
    A[Application repository] --> B[Jenkins CI]
    B -->|Versioned image| C[Docker Hub]
    B -->|Render DEV manifest| D[GitOps main branch]
    D --> E[Argo CD]
    E --> F[Kubernetes hr namespace]
    C -->|Pull image| F
```

The active `Jenkinsfile` uses a Kubernetes-based agent. After checkout, it builds the Docker image in parallel with a Trivy filesystem scan and SonarQube analysis. A smoke test checks `/health` before the image is pushed to Docker Hub with the Jenkins build number as its tag. Jenkins uses managed credentials for authentication.

The Deploy stage clones the GitOps repository, renders the chart and commits the changed DEV manifest to `main`:

```sh
helm template "$APP_NAME" ./chart \
  -f ./chart/values-dev.yaml \
  --namespace hr \
  --set-string image.repository="$IMAGE_REPO" \
  --set-string image.tag="$IMAGE_TAG" \
  > "gitops/systems/hr/dev/$APP_NAME.yaml"
```

`helm template` only generates YAML. Argo CD discovers the DEV manifest, creates the namespace if required and reconciles the Deployment, Service and Ingress. The pipeline does not update QA or PRD; their manifests were rendered separately using their own values files and release names. See the [GitOps README](https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps) for application synchronization and Git-based rollback.

---

## Validate the Helm Chart

Before deploying, validate the chart:

```bash
helm lint ./chart
helm lint ./chart -f ./chart/values-dev.yaml
helm lint ./chart -f ./chart/values-qa.yaml
helm lint ./chart -f ./chart/values-prd.yaml
```

Render the Kubernetes manifests without installing them:

```bash
helm template ilay-infrastructure-api ./chart -f ./chart/values-dev.yaml
helm template ilay-infrastructure-api-qa ./chart -f ./chart/values-qa.yaml
helm template ilay-infrastructure-api-prd ./chart -f ./chart/values-prd.yaml
```

A successful lint should report:

```text
1 chart(s) linted, 0 chart(s) failed
```

---

## NGINX Ingress Controller

The existing lab uses the NGINX controller with IngressClass `nginx` (`nginx.org/ingress-controller`). Verify the existing installation before attempting to install another controller:

```powershell
kubectl get pods,svc -n nginx-ingress
kubectl get ingressclass
```

The controller is exposed through Service `nginx-ingress-controller`, type NodePort, with port `80` and NodePort `31080`. A controller must already be installed for the Ingress rules to take effect.

---

## Install the Application (standalone Helm exercise)

The following direct Helm install, upgrade, rollback and uninstall commands are for a separate test release, not the Argo CD-managed DEV deployment. Use a separate test cluster or an isolated namespace and a distinct ingress host to avoid conflicts. For GitOps-managed DEV, change the source configuration, run Jenkins and let Argo CD synchronize the manifest.

For the standalone exercise, deploy the application:

```bash
helm install ilay-infrastructure-api-demo ./chart --set ingress.host=demo.infrastructure.local
```

Verify the Kubernetes resources:

```bash
kubectl get pods,svc,ingress
```

The application Pod should reach:

```text
READY 1/1
STATUS Running
```

---

## Health Checks

The Kubernetes Deployment uses both readiness and liveness probes.

Both probes use:

```text
/health
```

on the application port:

```text
5000
```

### Readiness Probe

Determines whether the application is ready to receive traffic.

If the probe fails, Kubernetes stops sending Service traffic to the Pod until it becomes ready again.

### Liveness Probe

Determines whether the application is still healthy.

If the application repeatedly fails the liveness check, Kubernetes can restart the container.

---

## Access Through Ingress

The active DEV Ingress uses `dev.infrastructure.local`, overridden by `chart/values-dev.yaml`. The shared default in `values.yaml` remains `infrastructure.local`. The standalone Helm example above uses `demo.infrastructure.local` to avoid conflicting with DEV.

For a standalone Helm release, the host can be customized using `--set ingress.host=myapp.example.com`. For DEV managed by Argo CD, edit the environment values in Git and run Jenkins instead.

---

## Local DEV access

The local lab uses the NGINX Ingress Controller in namespace `nginx-ingress`. Its Service, `nginx-ingress-controller`, is a NodePort Service exposing HTTP on Service port `80` and NodePort `31080`. The application has its own ClusterIP Service in `hr` (port `80` to container port `5000`).

To test actual Ingress routing without changing local DNS, keep this command running in one terminal:

```powershell
kubectl -n nginx-ingress port-forward svc/nginx-ingress-controller 8083:80
```

In another terminal (Windows PowerShell):

```powershell
curl.exe --fail -H "Host: dev.infrastructure.local" http://localhost:8083/health
```

The explicit HTTP Host header selects the DEV Ingress rule. Browser access using the hostname requires local name resolution and a reachable Ingress endpoint; the port-forward test does not validate DNS or direct NodePort reachability.

To bypass the Ingress and test the application Service directly, run:

```powershell
kubectl -n hr port-forward svc/ilay-infrastructure-api 8082:80
```

Then, from another terminal:

```powershell
curl.exe --fail http://localhost:8082/health
curl.exe --fail http://localhost:8082/machines
```

---

## Customize the Deployment

The Helm chart can be customized without modifying the Kubernetes templates. The following examples apply to the standalone Helm exercise only.

For example, change the replica count:

```bash
helm upgrade ilay-infrastructure-api-demo ./chart \
  --set replicaCount=2 --set ingress.host=demo.infrastructure.local
```

Verify the Pods:

```bash
kubectl get pods
```

Values can also be overridden using another values file:

```bash
helm upgrade ilay-infrastructure-api-demo ./chart -f ./chart/values-qa.yaml --set ingress.host=demo.infrastructure.local
```

---

## Helm Upgrade

For the standalone release only, apply new configuration after editing `values.yaml` (retain its separate host):

```bash
helm upgrade ilay-infrastructure-api-demo ./chart --set ingress.host=demo.infrastructure.local
```

View release history:

```bash
helm history ilay-infrastructure-api-demo
```

---

## Helm Rollback

For the standalone release, roll back to a previous Helm revision. GitOps-managed deployments instead roll back by restoring a previous manifest in Git:

```bash
helm rollback ilay-infrastructure-api-demo <revision>
```

Example:

```bash
helm rollback ilay-infrastructure-api-demo 1
```

Verify the deployment afterward:

```bash
kubectl get pods,svc,ingress
```

---

## Helm Notes

After installation or upgrade, Helm displays deployment information from:

```text
chart/templates/NOTES.txt
```

The release notes include useful commands for checking the deployment and accessing the application.

They can also be displayed later with:

```bash
helm get notes ilay-infrastructure-api-demo
```

---

## Uninstall the Helm Release

Remove the application:

```bash
helm uninstall ilay-infrastructure-api-demo
```

Do not uninstall the shared NGINX controller when removing this standalone release; other applications may depend on it.

---

## Notes

- The application binds to `0.0.0.0` so it can be accessed outside the container.
- `EXPOSE 5000` documents the application container port.
- Docker port publishing is performed at runtime with `-p 5000:5000`.
- Kubernetes exposes the application internally through a `ClusterIP` Service on port `80`.
- The Service forwards traffic to the Flask application on port `5000`.
- NGINX Ingress routes external HTTP traffic to the Kubernetes Service.
- The Docker image used by Kubernetes is hosted publicly on Docker Hub.
- Flask's built-in server is suitable for development and project demonstrations.
- For a production deployment, use a production WSGI server such as Gunicorn.
- Kubernetes persistent storage is not configured in the current version.

---

## Validation

Verified in the local lab on 7 December 2026:

- Helm lint and template rendering succeeded for the three environment values files.
- QA and PRD manifests were rendered and pushed to Git; the Jenkins pipeline completed successfully and published the updated DEV manifest with `dev.infrastructure.local`.
- The DEV `/health` endpoint responded through the NGINX Ingress Controller port-forward with the matching HTTP Host header.

QA and PRD were not deployed or runtime-tested. Local hostname resolution was not verified.

---

## 👨‍💻 Author

Ilay Gueta

- GitHub: @IlayGueta
- Project: DevopsProject-containerized-infrastructure-app