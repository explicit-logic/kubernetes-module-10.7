# Module 10 - Container Orchestration with Kubernetes

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Deploy Microservices with Helmfile

**Technologies used:** Kubernetes, Helm, Helmfile

**Project Description:**

- Deploy Microservices with Helm
- Deploy Microservices with Helmfile

---

### Prerequisites

- A running Kubernetes cluster (e.g., DigitalOcean)
- `kubectl` configured and connected to your cluster
- [Helm](https://helm.sh/docs/intro/install/) installed (v3+)
- [Helmfile](https://github.com/helmfile/helmfile) installed (for Option 2)

### Previous Steps

| Step | Description | Repository |
|------|-------------|------------|
| 1 | Deploy a Microservices Application on Kubernetes with Production & Security Best Practices | [kubernetes-module-10.5](https://github.com/explicit-logic/kubernetes-module-10.5) |
| 2 | Create Helm Chart for Microservices | [kubernetes-module-10.6](https://github.com/explicit-logic/kubernetes-module-10.6) |

### Project Structure

```
.
├── charts/
│   ├── microservice/       # Reusable Helm chart for all microservices
│   └── redis/              # Helm chart for Redis
├── values/                 # Per-service value overrides
│   ├── ad-service-values.yaml
│   ├── cart-service-values.yaml
│   ├── checkout-service-values.yaml
│   ├── currency-service-values.yaml
│   ├── email-service-values.yaml
│   ├── frontend-service-values.yaml
│   ├── payment-service-values.yaml
│   ├── productcatalog-service-values.yaml
│   ├── recommendation-service-values.yaml
│   ├── redis-values.yaml
│   └── shipping-service-values.yaml
├── helmfile.yaml           # Declarative Helmfile configuration
├── install.sh              # Manual Helm install script
└── uninstall.sh            # Manual Helm uninstall script
```

---

### Option 1: Deploy Microservices with Helm

This approach uses shell scripts that run individual `helm install` commands for each service.

#### Install

```sh
chmod u+x install.sh
./install.sh
```

![Install script output](./images/install-script.png)

#### Uninstall

```sh
chmod u+x uninstall.sh
./uninstall.sh
```

![Uninstall script output](./images/uninstall-script.png)

---

### Option 2: Deploy Microservices with Helmfile

Helmfile provides a declarative way to manage multiple Helm releases in a single file. See [helmfile.yaml](./helmfile.yaml) for the full configuration.

#### 1. Install Helmfile

**macOS:**
```sh
brew install helmfile
```

**Linux:**
```sh
# Download the latest release from https://github.com/helmfile/helmfile/releases
```

#### 2. Deploy all releases

```sh
helmfile sync
```

![Helmfile sync output](./images/helmfile-sync.png)

#### 3. Verify deployment

```sh
helmfile list
kubectl get pod
```

![Deployment status](./images/status.png)

#### 4. Access the application

Get the external IP of the frontend service:

```sh
kubectl get svc
```

![Service list](./images/svc.png)

Then navigate to `http://<EXTERNAL-IP>` in your browser.

![Application running](./images/app.png)

#### 5. Clean up

```sh
helmfile destroy
```

![Helmfile destroy output](./images/destroy.png)
