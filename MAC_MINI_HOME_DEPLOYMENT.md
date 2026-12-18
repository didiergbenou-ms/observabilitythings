# Run Observability Things on an Intel Mac mini with Podman (Beginner Guide)

This guide is written for beginners and uses **Podman instead of Docker**.

---

## What this setup does (big picture)

You will:

1. Run Podman on your Mac mini (inside a Linux VM managed by Podman).
2. Run a local Kubernetes cluster using **Minikube + Podman driver**.
3. Build your blog container image with Podman.
4. Push that image to GitHub Container Registry (GHCR).
5. Deploy the image to Kubernetes using the manifest in this repo.

Think of it as:

**Code -> Podman image -> GHCR -> Kubernetes pods -> Website URL**

---

## Why Podman on macOS needs a machine

Containers rely on Linux kernel features.  
macOS is not Linux, so Podman runs containers inside a lightweight Linux VM called a **Podman machine**.

That is expected and normal.

---

## 1) Install tools

### Why this step is needed

You need:

- `git` to clone the repository
- `podman` to build/push container images
- `minikube` to create a local Kubernetes cluster
- `kubectl` to manage Kubernetes resources
- `gh` to authenticate and get a GitHub token easily
- `node` (optional) only if you want to run local `npm` checks

### Commands

Because you are on **Intel + Monterey**, use this **no-Homebrew path**.

Check architecture (should show `x86_64`):

```bash
uname -m
```

Install Apple Command Line Tools:

```bash
xcode-select --install
```

Why: installs required system tooling and usually includes `git`.

Verify:

```bash
git --version
```

Install Podman from the official installer:

1. Open `https://github.com/podman-container-tools/podman/releases/latest`
2. Download the **macOS amd64 `.pkg`** file
3. Run the installer

Verify:

```bash
podman --version
```

Install Minikube (manual binary install):

```bash
sudo mkdir -p /usr/local/bin
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
rm minikube-darwin-amd64
minikube version
```

Install kubectl (manual binary install):

```bash
sudo mkdir -p /usr/local/bin
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

Install GitHub CLI (`gh`) from the official installer:

1. Open `https://github.com/cli/cli/releases/latest`
2. Download `gh_*_macOS_amd64.pkg`
3. Run the installer

Verify:

```bash
gh --version
```

Optional: install Node.js 22+ for local `npm` checks

1. Open `https://nodejs.org/en/download`
2. Download macOS Intel installer
3. Install and verify:

```bash
node -v
npm -v
```

---

## 2) Create and start Podman machine

### Why this step is needed

On macOS, Podman needs a Linux VM to run containers.  
Without starting this machine, Podman build/push commands fail.

### Commands

Create the machine (first time only):

```bash
podman machine init --cpus 4 --memory 4096 --disk-size 30
```

Start the machine:

```bash
podman machine start
```

Optional but useful (sets default connection):

```bash
podman system connection default podman-machine-default-root
```

Verify:

```bash
podman info
```

Expected: no error, and Podman shows machine/host details.

---

## 3) Start Kubernetes using Minikube + Podman

### Why this step is needed

Your `k8s/deployment.yaml` is Kubernetes config.  
You need a running Kubernetes cluster locally to apply it.

### Commands

Start Minikube with Podman:

```bash
minikube start --driver=podman --container-runtime=cri-o
```

Verify cluster:

```bash
kubectl get nodes
minikube status
```

Expected:

- node is `Ready`
- Minikube components are `Running`

---

## 4) Get the project code

### Why this step is needed

Podman builds images from local files (`Dockerfile`, app code, dependencies).  
So you need a local clone of the repo.

### Commands

```bash
git clone https://github.com/didiergbenou-ms/observabilitythings.git
cd observabilitythings
```

Optional sanity check (recommended):

```bash
npm install
npm run build
```

Why this helps: it catches app/content issues before you troubleshoot Kubernetes.

---

## 5) Authenticate to GitHub + GHCR

### Why this step is needed

You will push images to `ghcr.io`.  
Podman must authenticate before it can push there.

### Commands

Login to GitHub CLI if needed:

```bash
gh auth login
```

Get token and login Podman to GHCR:

```bash
export GH_TOKEN="$(gh auth token)"
echo "$GH_TOKEN" | podman login ghcr.io -u didiergbenou-ms --password-stdin
```

Expected: `Login Succeeded`.

---

## 6) Build and push image with Podman (Intel default)

### Why this step is needed

Kubernetes runs images, not source code directly.  
You must build an image and push it where Kubernetes can pull it.

### Commands

Build image:

```bash
podman build -t ghcr.io/didiergbenou-ms/observabilitythings:latest .
```

Push image:

```bash
podman push ghcr.io/didiergbenou-ms/observabilitythings:latest
```

Verify pushed image exists:

```bash
podman pull ghcr.io/didiergbenou-ms/observabilitythings:latest
```

If the pull succeeds without errors, the image is available from GHCR.

---

## 7) Make sure Kubernetes can pull your image

### Why this step is needed

If the cluster cannot pull from GHCR, pods fail with `ImagePullBackOff`.

Your deployment uses:

`ghcr.io/didiergbenou-ms/observabilitythings:latest`

### Option A (simplest): make package public

In GitHub:

1. Open your profile
2. Go to **Packages**
3. Open `observabilitythings`
4. Set visibility to **Public**

Why: no Kubernetes image-pull secret required.

### Option B: keep package private

Create namespace + pull secret:

```bash
kubectl create namespace observabilitythings --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret docker-registry ghcr-creds \
  --docker-server=ghcr.io \
  --docker-username=didiergbenou-ms \
  --docker-password="$GH_TOKEN" \
  -n observabilitythings
```

Then patch deployment to use the secret:

```bash
kubectl patch deployment observabilitythings -n observabilitythings --type merge -p \
'{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"ghcr-creds"}]}}}}'
```

---

## 8) Deploy to Kubernetes

### Why this step is needed

This creates runtime resources from your manifest:

- Namespace
- Deployment (pods)
- Service (network access)

### Commands

```bash
kubectl apply -f k8s/deployment.yaml
```

Watch rollout:

```bash
kubectl rollout status deployment/observabilitythings -n observabilitythings
kubectl get pods -n observabilitythings
kubectl get svc observabilitythings -n observabilitythings
```

Expected:

- rollout successful
- pods in `Running`
- service type is `NodePort`

---

## 9) Open the website

### Why this step is needed

With Minikube on macOS, the easiest reliable access path is via `minikube service`.

### Command

```bash
minikube service observabilitythings -n observabilitythings --url
```

This prints a URL (for example `http://127.0.0.1:57xxx`).  
Open that URL in your browser.

> If the command keeps running, leave that terminal open while testing.

Alternative:

```bash
echo "http://$(minikube ip):30080"
```

Use the printed URL if it is reachable on your setup.

---

## 10) Update workflow (new posts, style changes, etc.)

### Why this is required

Kubernetes pods do not auto-read your changed files.  
You must publish a new image and restart pods.

### Steps

1. Edit blog content/code.
2. Rebuild and push image.
3. Restart deployment.

Commands:

```bash
podman build -t ghcr.io/didiergbenou-ms/observabilitythings:latest .
podman push ghcr.io/didiergbenou-ms/observabilitythings:latest
kubectl rollout restart deployment/observabilitythings -n observabilitythings
kubectl rollout status deployment/observabilitythings -n observabilitythings
```

---

## 11) Troubleshooting

### Check cluster and pods quickly

```bash
minikube status
kubectl get nodes
kubectl get pods -n observabilitythings -o wide
kubectl get events -n observabilitythings --sort-by=.metadata.creationTimestamp
```

### If image pull fails (`ImagePullBackOff` / `ErrImagePull`)

Check:

- Is GHCR package public, or did you create pull secret?
- Is image name exactly `ghcr.io/didiergbenou-ms/observabilitythings:latest`?
- Did push succeed?

Inspect pod:

```bash
kubectl describe pod -n observabilitythings <pod-name>
```

### If pods crash (`CrashLoopBackOff`)

Read logs:

```bash
kubectl logs -n observabilitythings <pod-name>
```

### If site is not reachable

Run:

```bash
kubectl get svc observabilitythings -n observabilitythings
minikube service observabilitythings -n observabilitythings --url
```

Use the URL from `minikube service --url`.

### If Podman commands fail

Restart machine:

```bash
podman machine stop
podman machine start
podman info
```

---

## 12) Optional hardening after first success

When comfortable, improve reliability:

- Stop using only `latest`; use version tags (`v1`, `v2`, etc.)
- Add HTTPS + domain (via ingress/reverse proxy)
- Add uptime monitoring
- Add CI/CD to build/push automatically on git push

---

## Fast path (once everything is installed)

```bash
cd observabilitythings
podman machine start
minikube start --driver=podman --container-runtime=cri-o
export GH_TOKEN="$(gh auth token)"
echo "$GH_TOKEN" | podman login ghcr.io -u didiergbenou-ms --password-stdin
podman build -t ghcr.io/didiergbenou-ms/observabilitythings:latest .
podman push ghcr.io/didiergbenou-ms/observabilitythings:latest
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/observabilitythings -n observabilitythings
minikube service observabilitythings -n observabilitythings --url
```
