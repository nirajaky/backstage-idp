# Section 5: CI/CD with GitHub Actions and Argo CD

## Part 1: GitHub Actions

### 43. Configure GitHub Actions Triggers

GitHub Actions automates CI/CD workflows. We define workflow triggers inside `.github/workflows/ci.yml`.

Common triggers:
- `push` – Runs when code is pushed.
- `pull_request` – Runs when a pull request is created or updated.
- `workflow_dispatch` – Allows manual execution.

**Example:**

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

  workflow_dispatch:
```

### 44. Handle Sensitive Data Using GitHub Secrets

Never hardcode passwords, access tokens, or credentials in workflow files.

Store sensitive values in:

**GitHub → Repository → Settings → Secrets and variables → Actions**

Access secrets inside workflows:

```yaml
env:
  REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
```

Use secrets directly in steps when required:

```yaml
- name: Login to Docker Registry
  run: |
    echo "${{ secrets.REGISTRY_TOKEN }}" | \
    docker login ghcr.io -u USERNAME --password-stdin
```

**Important:** Never print secrets in workflow logs or commit them to Git.

### 45–46. Generate Dynamic Docker Image Tags

Instead of using a fixed Docker image tag like `latest`, use GitHub context variables to generate unique tags.

Common variables:
- `github.repository` – Repository name.
- `github.sha` – Full commit SHA.
- `github.ref_name` – Branch or tag name.

**Example:**

```yaml
env:
  IMAGE: ghcr.io/${{ github.repository }}
  TAG: ${{ github.sha }}
```

Build and push the Docker image:

```bash
docker build -t "$IMAGE:$TAG" .
docker push "$IMAGE:$TAG"
```

This helps identify which Git commit produced a particular Docker image.

### 47. Generate a Short Commit Hash

A full Git commit SHA is long. We can use its first seven characters as a shorter Docker image tag.

```bash
SHORT_SHA="${GITHUB_SHA::7}"

echo "short_sha=$SHORT_SHA" >> "$GITHUB_OUTPUT"
```

Use the output in later workflow steps:

```yaml
- name: Build Docker Image
  run: docker build -t myapp:${{ steps.tag.outputs.short_sha }} .
```

### 48–49. Configure Self-Hosted GitHub Actions Runners

A GitHub Actions Runner executes workflow jobs.

Two types of runners:

- **GitHub-hosted runner:** Managed by GitHub.
- **Self-hosted runner:** Runs on your own machine, VM, or server.

Register a self-hosted runner through:

`GitHub → Repository → Settings → Actions → Runners → New self-hosted runner`

GitHub provides the registration commands for your operating system.

You can assign labels to identify runners and target them in workflows.

**Example:**

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, my-runner-label]
```

This ensures the job runs on a matching self-hosted runner.

---

## Part 2: Argo CD CLI Integration

### 50. Install Argo CD CLI

Argo CD CLI allows us to interact with Argo CD from the terminal or CI/CD pipelines.

Verify installation:

```bash
argocd version --client
```

### 51. Log in to Argo CD Using CLI

Authenticate with the Argo CD server using credentials stored in GitHub Secrets.

```bash
argocd login "$ARGOCD_SERVER" \
  --username "$ARGOCD_USERNAME" \
  --password "$ARGOCD_PASSWORD" \
  --insecure \
  --grpc-web
```

Required GitHub Secrets:

- `ARGOCD_SERVER`
- `ARGOCD_USERNAME`
- `ARGOCD_PASSWORD`

> Note: `--insecure` skips TLS certificate verification. Prefer properly configured TLS certificates in production.

### 52. Synchronize Applications Using Argo CD CLI

After authentication, trigger application synchronization.

```bash
argocd app sync "$ARGOCD_APP"
```

Check application status:

```bash
argocd app get "$ARGOCD_APP"
```

The sync command applies the desired configuration from the configured Git repository to Kubernetes.

---

## Part 3: Build and Deploy Automation

### 53–57. Create CD Workflow and Share Values Between Jobs

A CI/CD pipeline can be divided into multiple jobs.

**Build Job:**
- Checkout source code.
- Build the Docker image.
- Generate an image tag.
- Push the image to a container registry.

**Deploy Job:**
- Receive the image tag from the build job.
- Update deployment configuration.
- Trigger Argo CD synchronization.

Jobs can share values using GitHub Actions outputs.

**Example:**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      image_tag: ${{ steps.tag.outputs.value }}

    steps:
      - name: Generate Image Tag
        id: tag
        run: |
          echo "value=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

  deploy:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Use Image Tag
        run: |
          echo "Deploy tag: ${{ needs.build.outputs.image_tag }}"
```

Important concepts:

- `steps` – Individual tasks inside a job.
- `id` – Identifies a workflow step.
- `GITHUB_OUTPUT` – Passes values between steps.
- `outputs` – Exposes step values at job level.
- `needs` – Defines job dependencies.

Here, the deploy job waits for the build job to complete and receives its image tag.

### 58–59. Update Kubernetes YAML and Push Changes to GitHub

After building and pushing the Docker image, update the Kubernetes Deployment manifest with the new image tag.

**Example Deployment image:**

```yaml
spec:
  template:
    spec:
      containers:
        - name: python-app
          image: ghcr.io/username/python-app:IMAGE_TAG
```

A pipeline can update the image dynamically:

```bash
sed -i "s|IMAGE_TAG|$IMAGE_TAG|g" deployment.yaml
```

Commit and push the updated configuration:

```bash
git config user.name "github-actions[bot]"
git config user.email "41898282+github-actions[bot]@users.noreply.github.com"

git add deployment.yaml
git commit -m "Update application image tag"
git push origin main
```

**Important:** Configure GitHub Actions permissions to allow repository writes:

```yaml
permissions:
  contents: write
```

Only commit the intended manifest changes. Avoid committing credentials or unrelated files.

### 60. Trigger Argo CD Synchronization from CD Pipeline

Once the updated Kubernetes configuration is pushed to GitHub, Argo CD detects the changes in the repository.

We can also trigger synchronization directly from GitHub Actions using the Argo CD CLI.

```bash
argocd app sync "$ARGOCD_APP"
```

Check deployment status:

```bash
argocd app get "$ARGOCD_APP"
```

This allows the CD pipeline to trigger deployment after updating the Git repository.

**Note:** If Argo CD Auto-Sync is enabled, it can deploy changes automatically without requiring an explicit `argocd app sync` command.

---

## Quick Revision: Important Commands

| Task | Command |
|---|---|
| Check out repository | `actions/checkout@v4` |
| Build Docker image | `docker build -t IMAGE:TAG .` |
| Push Docker image | `docker push IMAGE:TAG` |
| Generate short SHA | `${GITHUB_SHA::7}` |
| Pass step output | `echo "key=value" >> "$GITHUB_OUTPUT"` |
| Check Argo CD CLI | `argocd version --client` |
| Login to Argo CD | `argocd login SERVER` |
| Sync application | `argocd app sync APP_NAME` |
| Check application | `argocd app get APP_NAME` |
| Update YAML image | `sed -i "s|OLD|NEW|g" deployment.yaml` |
| Commit changes | `git commit -m "Update image"` |
| Push changes | `git push origin main` |

## Overall CI/CD + GitOps Workflow

```text
Developer pushes code
        |
        v
   GitHub Repository
        |
        v
   GitHub Actions
        |
        v
   Build Docker Image
        |
        v
   Push Image to Registry
        |
        v
   Update Kubernetes YAML
   with new image tag
        |
        v
   Push YAML changes to GitHub
        |
        v
      Argo CD
        |
        v
   Sync with Kubernetes
        |
        v
   Application Deployed
```

## Key Takeaways

- **GitHub Actions:** Automates CI/CD workflows.
- **GitHub Secrets:** Securely stores credentials and tokens.
- **Dynamic Image Tags:** Identifies images using Git commit SHA.
- **Self-hosted Runner:** Executes workflows on your own infrastructure.
- **Argo CD CLI:** Allows CI/CD pipelines to interact with Argo CD.
- **GITHUB_OUTPUT:** Shares values between workflow steps.
- **Job Outputs:** Shares values between different jobs.
- **GitOps:** Git remains the source of truth for deployment configuration.

**Remember:** CI builds and pushes the Docker image, while CD updates deployment configuration and Argo CD synchronizes the desired state with Kubernetes.