# Observability Things

Personal observability blog built with Astro.

## Detailed deployment guide for Mac mini home setup

Follow the full step-by-step guide here:

- [MAC_MINI_HOME_DEPLOYMENT.md](./MAC_MINI_HOME_DEPLOYMENT.md)

## What this repo includes

- Astro blog site
- Markdown-based posts
- Dockerfile for container image build (works with Podman too)
- Kubernetes manifest for a home Mac mini cluster

## Local development

```bash
npm install
npm run dev
```

Site will run on `http://localhost:4321`.

## Build for production

```bash
npm run build
npm run preview
```

## Publish to GitHub (`didiergbenou-ms/observabilitythings`)

From this folder:

```bash
git init
git add .
git commit -m "Initial observability blog"
gh repo create didiergbenou-ms/observabilitythings --public --source=. --remote=origin --push
```

## Build and push container image to GHCR (Podman)

From your Mac mini:

```bash
echo "$GH_TOKEN" | podman login ghcr.io -u didiergbenou-ms --password-stdin
podman build -t ghcr.io/didiergbenou-ms/observabilitythings:latest .
podman push ghcr.io/didiergbenou-ms/observabilitythings:latest
```

## Start local Kubernetes with Minikube + Podman

```bash
podman machine start
minikube start --driver=podman --container-runtime=cri-o
```

## Deploy to your Mac mini Kubernetes cluster

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/observabilitythings -n observabilitythings
kubectl get svc observabilitythings -n observabilitythings
```

Get a reachable URL with:

```bash
minikube service observabilitythings -n observabilitythings --url
```

## Updating the site

1. Edit content in `src/content/blog/`
2. Push changes to GitHub
3. Build and push a new container image
4. Restart deployment:

```bash
podman build -t ghcr.io/didiergbenou-ms/observabilitythings:latest .
podman push ghcr.io/didiergbenou-ms/observabilitythings:latest
kubectl rollout restart deployment/observabilitythings -n observabilitythings
```

## Optional site URL override

For canonical URLs, set:

```bash
SITE_URL=https://your-domain.example
```

before building.
