# Section 3: Kubernetes and Helm Deployment

## Part 1: Kubernetes

Kubernetes is a container orchestration platform used to deploy, manage, scale, and monitor containerized applications.

It helps manage application containers across multiple nodes and provides features such as service discovery, load balancing, self-healing, and automated deployment.

### 23. Deploy a Local Kubernetes Cluster Using Docker Containers

Before deploying an application, we need a Kubernetes cluster.

For local development and testing, we can use **Kind (Kubernetes IN Docker)**. Kind creates Kubernetes clusters using Docker containers as nodes.

**Create a local cluster:**

```bash
kind create cluster --name local-cluster
```

**List available clusters:**

```bash
kind get clusters
```

**Verify cluster information:**

```bash
kubectl cluster-info --context kind-local-cluster
```

> **Note:** Other tools for creating local Kubernetes clusters include Minikube and k3d. Their commands and configurations may differ.

### 24. Access Your Local Kubernetes Cluster

Once the cluster is created, we need to configure and verify access using `kubectl`.

`kubectl` is the command-line tool used to communicate with and manage Kubernetes clusters.

**List available Kubernetes contexts:**

```bash
kubectl config get-contexts
```

**Switch to the local cluster:**

```bash
kubectl config use-context kind-local-cluster
```

**List cluster nodes:**

```bash
kubectl get nodes
```

**List Kubernetes namespaces:**

```bash
kubectl get namespaces
```

A namespace provides logical separation for Kubernetes resources within a cluster.

### 25. Configure an Ingress Controller

An Ingress Controller manages external HTTP and HTTPS access to applications running inside a Kubernetes cluster.

For example, we can use the **NGINX Ingress Controller** to route incoming requests to the appropriate Kubernetes Service.

**Install the Ingress Controller:**

```bash
kubectl apply -f <ingress-controller-manifest-url>
```

**Verify Ingress Controller pods:**

```bash
kubectl get pods -n ingress-nginx
```

**Check Ingress Controller services:**

```bash
kubectl get services -n ingress-nginx
```

> **Note:** The installation manifest and configuration depend on the Kubernetes environment. For Kind, additional port mappings or configuration may be required to access Ingress from the local machine.

### 26. Deploy Your Application to Kubernetes

To deploy an application, we define its configuration in a Kubernetes Deployment YAML file.

A Deployment manages application Pods and ensures that the desired number of replicas are running.

**Apply the Deployment manifest:**

```bash
kubectl apply -f <deployment-file>.yaml
```

**List deployments:**

```bash
kubectl get deployments
```

**List running Pods:**

```bash
kubectl get pods
```

**Get detailed Deployment information:**

```bash
kubectl describe deployment <deployment-name>
```

### 27. Create Kubernetes Services

A Kubernetes Service provides a stable network endpoint to access a group of Pods.

Pods can be created, deleted, or replaced dynamically. A Service provides a consistent way to communicate with them.

**Apply the Service manifest:**

```bash
kubectl apply -f <service-file>.yaml
```

**List available Services:**

```bash
kubectl get services
```

**Get detailed Service information:**

```bash
kubectl describe service <service-name>
```

Common Kubernetes Service types:

- **ClusterIP:** Exposes an application internally within the cluster. This is the default Service type.
- **NodePort:** Exposes an application through a port on each cluster node.
- **LoadBalancer:** Exposes an application through an external load balancer supported by the environment.

### 28 & 30. Expose Your Application Using Ingress

Ingress allows external HTTP and HTTPS traffic to reach applications running inside the Kubernetes cluster.

It supports host-based and path-based routing.

For example:

- `api.example.com/users` → User Service
- `api.example.com/orders` → Order Service

**Apply the Ingress manifest:**

```bash
kubectl apply -f <ingress-file>.yaml
```

**List Ingress resources:**

```bash
kubectl get ingress
```

**Get detailed Ingress information:**

```bash
kubectl describe ingress <ingress-name>
```

**Troubleshooting Ingress:**

If the application is not accessible, verify that the Ingress Controller, application Pods, Services, and Ingress resources are running correctly.

```bash
kubectl get pods,services,ingress --all-namespaces
```

**Important:** Ingress is only the routing configuration. An Ingress Controller must also be installed and running to process those routing rules.

### 29. Useful Kubernetes Commands (Bonus)

These commands are useful for debugging and monitoring Kubernetes resources.

**List common resources in the current namespace:**

```bash
kubectl get all
```

**Check Kubernetes events:**

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Check application logs:**

```bash
kubectl logs <pod-name>
```

**Follow logs continuously:**

```bash
kubectl logs -f <pod-name>
```

**Get detailed Pod information:**

```bash
kubectl describe pod <pod-name>
```

These commands help identify issues such as application crashes, image pull failures, configuration problems, and networking issues.

### 31. Delete Kubernetes Deployments Before Installing Helm

Before moving to Helm, we can remove the Kubernetes resources created using individual YAML manifests.

**Delete resources using the original manifest files:**

```bash
kubectl delete -f <manifest-file>.yaml
```

Alternatively, delete individual resources:

```bash
kubectl delete deployment <deployment-name>
kubectl delete service <service-name>
kubectl delete ingress <ingress-name>
```

Verify that the resources have been removed:

```bash
kubectl get all
```

---

## Part 2: Helm

### What Is Helm?

Helm is a package manager for Kubernetes.

Instead of manually managing multiple Kubernetes YAML files, Helm allows us to package application configurations into reusable charts.

A Helm Chart contains templates, configuration values, and metadata required to deploy an application.

**Why use Helm?**

- Simplifies Kubernetes application deployment.
- Avoids maintaining multiple duplicated YAML files.
- Supports environment-specific configurations.
- Makes application upgrades easier.
- Supports rollback to previous releases.
- Allows applications to be packaged and reused.

### 32. Install Helm

Helm must be installed on the local machine before creating or deploying charts.

**Verify Helm installation:**

```bash
helm version
```

The installation process depends on the operating system and package manager.

### 33. Create a Helm Chart for Your Application

Helm provides a command to generate a basic chart structure.

**Create a new Helm Chart:**

```bash
helm create <chart-name>
```

For example:

```bash
helm create user-service
```

This generates a directory containing the default Helm Chart structure.
 
**Inspect the generated files:**

```bash
ls user-service
```

Important Helm Chart files:

| File/Directory | Purpose |
|---|---|
| `Chart.yaml` | Chart name, version, and metadata |
| `values.yaml` | Default configuration values |
| `templates/` | Kubernetes YAML templates |
| `charts/` | Dependencies of the chart |
| `templates/deployment.yaml` | Application Deployment template |
| `templates/service.yaml` | Application Service template |
| `templates/ingress.yaml` | Ingress configuration template |

### 34. Understand Helm Values Files

The `values.yaml` file contains default configuration values used by the Helm templates.

Instead of hardcoding values in Kubernetes YAML files, we can define configurable parameters in `values.yaml`.

For example:

```yaml
replicaCount: 2

image:
  repository: user-service
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8080
```

The templates reference these values dynamically.

For example, a Deployment template can use:

```yaml
replicas: {{ .Values.replicaCount }}
```

This makes it easier to customize deployments without modifying the template files.

**View the values file:**

```bash
cat user-service/values.yaml
```

**Validate the Helm Chart:**

```bash
helm lint user-service
```

Helm supports separate values files for different environments, such as:

- `values-dev.yaml`
- `values-qa.yaml`
- `values-prod.yaml`

### 35. Deploy Your Helm Chart to Kubernetes

Once the chart is ready, we can deploy it using Helm.

**Install the Helm Chart:**

```bash
helm install <release-name> <chart-name>
```

Example:

```bash
helm install user-release ./user-service
```

Here:
- `user-release` is the Helm release name.
- `./user-service` is the chart directory.

**List installed Helm releases:**

```bash
helm list
```

**Verify Kubernetes Pods:**

```bash
kubectl get pods
```

**Upgrade an existing Helm release:**

Whenever we modify the chart or its configuration, we can upgrade the existing release.

```bash
helm upgrade <release-name> <chart-name>
```

Example:

```bash
helm upgrade user-release ./user-service
```

**Deploy using a custom values file:**

```bash
helm upgrade --install user-release ./user-service -f values-dev.yaml
```

### 36. Delete Your Helm Release Before Deploying Argo CD

Before moving to Argo CD, we can uninstall the Helm release created in the previous step.

**Uninstall the Helm release:**

```bash
helm uninstall <release-name>
```

Example:

```bash
helm uninstall user-release
```

**Verify installed releases:**

```bash
helm list
```

> **Note:** Uninstalling a Helm release removes the resources managed by that release, but persistent data and certain retained resources may remain.

---

## Part 3: Argo CD

### 37. Deploy Argo CD

### What Is Argo CD?

Argo CD is a **GitOps continuous delivery tool for Kubernetes**.

It automates application deployment by continuously comparing the desired Kubernetes configuration stored in a Git repository with the actual state running inside the Kubernetes cluster.

Instead of manually running deployment commands whenever application configuration changes, Argo CD can monitor a Git repository and synchronize the Kubernetes cluster with the desired configuration.

**How Argo CD works:**

1. Developers push application changes to Git.
2. The CI pipeline builds and pushes the Docker image to a container registry.
3. Kubernetes deployment configuration is updated in Git, including the required image tag.
4. Argo CD monitors the Git repository.
5. Argo CD detects configuration differences between Git and the cluster.
6. Argo CD synchronizes the changes and updates the Kubernetes resources.

**Install and configure Argo CD:**

The exact installation process depends on the method used in the lesson.

After installation, verify the Argo CD resources.

**Check namespaces:**

```bash
kubectl get namespaces
```

**Check Argo CD Pods:**

```bash
kubectl get pods -n argocd
```

**Check Argo CD Services:**

```bash
kubectl get services -n argocd
```

### Helm vs Argo CD

| Feature | Helm | Argo CD |
|---|---|---|
| Primary purpose | Kubernetes package manager | GitOps continuous delivery |
| Deployment | Installs and manages Helm charts | Synchronizes Git configuration with Kubernetes |
| Configuration | Helm Charts and values files | Git repositories and Kubernetes manifests/Helm Charts |
| Automation | Usually command-driven or pipeline-driven | Automated reconciliation and synchronization |
| Rollback | Supports Helm release rollback | Supports Git-based rollback and synchronization |
| GitOps | Not inherently GitOps | Designed for GitOps |

**Important:** Helm and Argo CD are not competitors. They can work together. Argo CD can deploy and manage Helm Charts directly from a Git repository.

---

## Quick Revision: Important Commands

### Kubernetes

| Task | Command |
|---|---|
| Create Kind cluster | `kind create cluster --name local-cluster` |
| List clusters | `kind get clusters` |
| List contexts | `kubectl config get-contexts` |
| Switch context | `kubectl config use-context kind-local-cluster` |
| List nodes | `kubectl get nodes` |
| List Pods | `kubectl get pods` |
| List Deployments | `kubectl get deployments` |
| List Services | `kubectl get services` |
| List Ingress | `kubectl get ingress` |
| Apply YAML | `kubectl apply -f file.yaml` |
| Delete YAML resources | `kubectl delete -f file.yaml` |
| Check logs | `kubectl logs <pod-name>` |
| Describe resource | `kubectl describe <resource> <name>` |

### Helm

| Task | Command |
|---|---|
| Check version | `helm version` |
| Create chart | `helm create <chart-name>` |
| Validate chart | `helm lint <chart-name>` |
| Install chart | `helm install <release> <chart>` |
| List releases | `helm list` |
| Upgrade release | `helm upgrade <release> <chart>` |
| Install or upgrade | `helm upgrade --install <release> <chart>` |
| Uninstall release | `helm uninstall <release>` |

### Argo CD

| Task | Command |
|---|---|
| Check namespace | `kubectl get namespaces` |
| Check Argo CD Pods | `kubectl get pods -n argocd` |
| Check Argo CD Services | `kubectl get services -n argocd` |

---

## Key Takeaways

- **Kubernetes:** Manages and orchestrates containerized applications.
- **Kind:** Creates local Kubernetes clusters using Docker containers.
- **kubectl:** Command-line tool for interacting with Kubernetes.
- **Deployment:** Manages application Pods and replicas.
- **Service:** Provides stable networking and access to Pods.
- **Ingress:** Manages external HTTP/HTTPS routing to applications.
- **Helm:** Packages Kubernetes resources into reusable charts.
- **values.yaml:** Stores configurable deployment parameters.
- **Argo CD:** Automates Kubernetes deployments using GitOps.

**Overall deployment flow:**

Developer → Git Repository → CI Pipeline → Docker Image → Container Registry → Kubernetes Deployment

With Argo CD:

Git Repository (desired deployment configuration) → Argo CD → Kubernetes Cluster