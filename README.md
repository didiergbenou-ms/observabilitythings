# Observability Things

Personal observability blog built with Astro.

## What this repo includes

- Astro blog site
- Markdown-based posts
- Dockerfile for container image build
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

## Build and push container image to GHCR

From your Mac mini:

```bash
echo "$GH_TOKEN" | docker login ghcr.io -u didiergbenou-ms --password-stdin
docker buildx build --platform linux/arm64 -t ghcr.io/didiergbenou-ms/observabilitythings:latest --push .
```

If you also want amd64 compatibility:

```bash
docker buildx build --platform linux/arm64,linux/amd64 -t ghcr.io/didiergbenou-ms/observabilitythings:latest --push .
```

## Deploy to your Mac mini Kubernetes cluster

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/observabilitythings -n observabilitythings
kubectl get svc observabilitythings -n observabilitythings
```

The service is exposed with NodePort `30080`.

Open:

`http://<your-mac-mini-lan-ip>:30080`

## Updating the site

1. Edit content in `src/content/blog/`
2. Push changes to GitHub
3. Build and push a new container image
4. Restart deployment:

```bash
kubectl rollout restart deployment/observabilitythings -n observabilitythings
```

## Optional site URL override

For canonical URLs, set:

```bash
SITE_URL=https://your-domain.example
```

before building.
