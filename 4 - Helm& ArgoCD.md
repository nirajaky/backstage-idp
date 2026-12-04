# Section 4: Helm and Argo CD GitOps

## 32. Install Helm

**Helm** is a package manager for Kubernetes. It uses Charts to package, deploy, upgrade, and manage Kubernetes applications.

Verify installation:

```bash
helm version
```

## 33. Create a Helm Chart

A Helm Chart packages Kubernetes manifests and configuration into a reusable structure.

Create a chart:

```bash
helm create python-app
```

View chart files:

```bash
ls python-app
```

Important files:
- `Chart.yaml` – Chart metadata and version.
- `values.yaml` – Default configuration.
- `templates/` – Kubernetes YAML templates.

## 34. Configure Values Files

`values.yaml` contains default deployment configurations such as replicas, image, service, and Ingress.

Use separate files for different environments:

- `values-dev.yaml`
- `values-prod.yaml`

Validate the chart:

```bash
helm lint python-app
```

## 35. Deploy Helm Chart to Kubernetes

Install the chart:

```bash
helm install python-release ./python-app
```

Install with custom values:

```bash
helm install python-release ./python-app -f values-dev.yaml
```

Check releases and Pods:

```bash
helm list
kubectl get pods
```

Upgrade an existing release:

```bash
helm upgrade python-release ./python-app -f values-dev.yaml
```

## 36. Uninstall Helm Release Before Using Argo CD

Remove the manually deployed application before switching to Argo CD to avoid managing the same resources through two deployment workflows.

```bash
helm uninstall python-release
helm list
```

## 37. Deploy Argo CD Using Helm

Add the official Argo CD Helm repository:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
```

Update repositories:

```bash
helm repo update
```

List Helm repositories:

```bash
helm repo list
```

Create a namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD using its Helm Chart and custom values:

```bash
helm install argocd argo/argo-cd \
  -n argocd \
  -f argocd-values.yaml
```

Check Argo CD Pods:

```bash
kubectl get pods -n argocd
```

## 38. Access and Log in to Argo CD

For local access, forward the Argo CD server port:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

`https://localhost:8080`

Get the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Default username:

```text
admin
```

Log in using the Argo CD CLI:

```bash
argocd login localhost:8080 --insecure
```

## 39–40. Push Changes to GitHub and Connect Argo CD

Push your Kubernetes manifests or Helm Chart to GitHub.

```bash
git add .
git commit -m "Add Kubernetes deployment configuration"
git push origin main
```

Connect the GitHub repository to Argo CD.

Repository URL example:

```text
https://github.com/username/python-app.git
```

Argo CD can access private repositories using configured credentials.

## 41. Deploy Application Using Argo CD

Create an Argo CD Application using the Git repository.

Important configuration:

- **Repository URL:** GitHub repository URL.
- **Path:** Directory containing Kubernetes manifests or Helm Chart.
- **Revision:** Git branch, such as `main`.
- **Destination:** Kubernetes cluster.
- **Namespace:** Target application namespace.

Create an application using YAML:

```bash
kubectl apply -f argocd-application.yaml
```

Check applications:

```bash
kubectl get applications -n argocd
```

Check application details:

```bash
kubectl describe application python-app -n argocd
```

Sync using Argo CD CLI:

```bash
argocd app sync python-app
```

Check synchronization status:

```bash
argocd app get python-app
```

**GitOps workflow:**

1. Developer pushes changes to GitHub.
2. CI pipeline builds and pushes the Docker image.
3. Deployment configuration in Git is updated with the new image tag.
4. Argo CD detects changes in Git.
5. Argo CD synchronizes the desired state with Kubernetes.
6. Application gets deployed or updated.

> Note: Automatic synchronization must be enabled in the Argo CD Application configuration. Otherwise, synchronization needs to be triggered manually.

## 42. Delete Applications from Argo CD

Delete an Argo CD Application:

```bash
argocd app delete python-app
```

Alternatively:

```bash
kubectl delete application python-app -n argocd
```

**Important:**
- Deleting an Argo CD Application with cascading deletion can also delete the Kubernetes resources it manages.
- Non-cascading deletion removes the Argo CD Application without deleting the managed resources.
- Always check deletion options before proceeding.

---

## Quick Revision

| Tool / Command | Purpose |
|---|---|
| `helm create` | Create a Helm Chart |
| `helm install` | Deploy an application |
| `helm upgrade` | Update an existing release |
| `helm uninstall` | Remove a Helm release |
| `helm repo add` | Add a Helm repository |
| `kubectl port-forward` | Access Argo CD locally |
| `argocd login` | Authenticate with Argo CD CLI |
| `argocd app sync` | Synchronize application |
| `argocd app get` | Check application status |
| `argocd app delete` | Delete Argo CD Application |

## Key Takeaways

- **Helm:** Packages and deploys Kubernetes applications using reusable Charts.
- **values.yaml:** Stores configurable deployment settings.
- **Argo CD:** Implements GitOps-based continuous delivery.
- **GitHub:** Stores the desired Kubernetes deployment configuration.
- **Sync:** Ensures the Kubernetes cluster matches the desired state in Git.
- **Auto-Sync:** Automatically applies detected Git changes to Kubernetes.