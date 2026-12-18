# Observability Things

Personal observability blog built with Astro.

## What this repo includes

- Astro blog site
- Markdown-based posts in `src/content/blog/`
- Dockerfile for image build
- Kubernetes manifest in `k8s/deployment.yaml`
- GitHub Actions for CI and AKS deployments

## Local development

```bash
npm install
npm run dev
```

Site runs on `http://localhost:4321`.

## Build for production

```bash
npm run build
npm run preview
```

## CI/CD workflows

- `.github/workflows/ci.yml`
  - Runs on pull requests and pushes to `master`
  - Executes `npm ci` and `npm run build`
- `.github/workflows/deploy-aks.yml`
  - Runs on push to `master` when app/deployment files change
  - Builds container image in ACR (`az acr build`)
  - Deploys to AKS and waits for rollout success

## One-time GitHub setup for AKS deployment

### 1) Create repository variables

Add these in **GitHub > Settings > Secrets and variables > Actions > Variables**:

- `ACR_NAME` (example: `obsblogacr52348`)
- `AKS_RESOURCE_GROUP` (example: `observabilitythings-aks-rg`)
- `AKS_CLUSTER_NAME` (example: `observabilitythings-aks`)

### 2) Create production environment secrets (OIDC login inputs)

Add these in **GitHub > Settings > Environments > production > Environment secrets**:

- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`

### 3) Configure Azure OIDC (best practice: no long-lived cloud secret)

Create a Microsoft Entra application/service principal and add a federated credential with:

- **Issuer**: `https://token.actions.githubusercontent.com`
- **Subject**: `repo:<OWNER>/<REPO>:environment:production`
- **Audience**: `api://AzureADTokenExchange`

> If your org has a custom GitHub OIDC subject template, use the exact subject emitted in the
> `azure/login` step logs (it can include numeric owner/repo IDs).

Then grant this service principal:

- `AcrPush` on the ACR resource
- `Azure Kubernetes Service RBAC Cluster Admin` on the AKS resource

### 4) (Recommended) Protect production deployments

Create a `production` environment in GitHub and add required reviewers before deployment.

## Manual fallback deployment

```bash
az acr build --registry <ACR_NAME> --image observabilitythings:<TAG> .
az aks get-credentials --resource-group <AKS_RESOURCE_GROUP> --name <AKS_CLUSTER_NAME> --overwrite-existing
kubectl apply -f k8s/deployment.yaml
kubectl -n observabilitythings set image deployment/observabilitythings blog=<ACR_NAME>.azurecr.io/observabilitythings:<TAG>
kubectl rollout status deployment/observabilitythings -n observabilitythings
```
