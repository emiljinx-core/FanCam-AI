# Azure Container Apps deployment (no card)

This deploys the FastAPI backend to **Azure for Students** using Azure Container Apps. The frontend is deployed separately to GitHub Pages by `.github/workflows/deploy-frontend.yml`.

The result is:

```text
Frontend: https://emiljinx-core.github.io/FanCam-AI/
Backend:  https://fancam-api.thankfulmeadow-6d5521b8.southeastasia.azurecontainerapps.io
```

## Why this works without a card

- Azure for Students via GitHub Student Developer Pack: no credit card, $100 yearly credit.
- A direct Azure for Students signup with a school/college email is an alternative.
- Container Apps Consumption plan: first 180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests each month are free per subscription.
- The app scales to zero when idle, so it only consumes resources while handling requests.
- With `2 vCPU / 4 GiB`, the free grant is roughly **25 active hours per month**.

## 1. Get the Azure subscription

1. Open https://github.com/settings/education/benefits.
2. Find **Microsoft Azure** and choose **Get started** / **Redeem**.
3. Sign in with the Microsoft account linked to GitHub. A personal Gmail/Microsoft account is acceptable for this route.
4. Complete any MFA prompt. Do **not** add a card.
5. Open https://portal.azure.com → **Subscriptions** and confirm **Azure for Students** is **Enabled**.
6. Alternative: open https://azure.microsoft.com/en-us/free/students/ and sign up with a school/college email; no card is needed.
7. Install Azure CLI: https://learn.microsoft.com/cli/azure/install-azure-cli
8. Install Docker Desktop: https://www.docker.com/products/docker-desktop/

## 2. Log in and set variables

Run these in PowerShell from the repository root:

```powershell
az login --use-device-code
```

Complete the sign-in in the browser with the same Microsoft account and finish MFA. This avoids the `AADSTS50076` error seen with the default interactive login flow.

Select the **Azure for Students** subscription if you have more than one:

```powershell
az account list --output table
az account set --subscription "<Azure for Students subscription name or id>"
```

Set your deployment names:

```powershell
$RG   = "fancam-rg"
$LOC  = "southeastasia"
$ACR  = "fancamregistry<yourname>"   # lowercase letters/numbers only, globally unique
$APP  = "fancam-api"
$ENV  = "fancam-env"
$IMAGE = "$ACR.azurecr.io/fancam-api:v2"
```

`southeastasia` matches the working deployment. Use the Azure region closest to you if different. Use a new tag such as `:v2` when redeploying changed code; reusing `:latest` can leave the old image cached.

Create the resource group:

```powershell
az group create --name $RG --location $LOC
```

Register the providers required by Container Registry and Container Apps:

```powershell
az provider register --namespace Microsoft.ContainerRegistry --wait
az provider register --namespace Microsoft.App --wait
az provider register --namespace Microsoft.OperationalInsights --wait
```

## 3. Build and push the backend image

Create a free-tier-eligible Container Registry with admin access:

```powershell
az acr create --resource-group $RG --name $ACR --sku Standard --admin-enabled true
az acr login --name $ACR
```

Build and push from the repository root (the `Dockerfile` is at the root):

```powershell
docker build -t $IMAGE .
docker push $IMAGE
```

Get the registry credentials:

```powershell
$ACR_USER = az acr credential show --name $ACR --query username -o tsv
$ACR_PASS = az acr credential show --name $ACR --query "passwords[0].value" -o tsv
```

## 4. Create the Container App

```powershell
az containerapp env create `
  --name $ENV `
  --resource-group $RG `
  --location $LOC `
  --logs-destination none

az containerapp create `
  --name $APP `
  --resource-group $RG `
  --environment $ENV `
  --image $IMAGE `
  --ingress external `
  --target-port 8000 `
  --cpu 2 `
  --memory 4Gi `
  --registry-server "$ACR.azurecr.io" `
  --registry-username $ACR_USER `
  --registry-password $ACR_PASS
```

## 5. Add environment variables and Resend secrets

If the contact form is configured, add the Resend values as secrets:

```powershell
az containerapp secret set `
  --name $APP `
  --resource-group $RG `
  --secrets `
    resend-key="re_your_key" `
    contact-to="you@example.com" `
    contact-from="onboarding@resend.dev"
```

Then apply all runtime settings:

```powershell
az containerapp update `
  --name $APP `
  --resource-group $RG `
  --min-replicas 0 `
  --max-replicas 2 `
  --set-env-vars `
    FORCE_CPU=true `
    CORS_EXTRA_ORIGINS=https://emiljinx-core.github.io `
    RESEND_API_KEY=secretref:resend-key `
    CONTACT_EMAIL_TO=secretref:contact-to `
    CONTACT_EMAIL_FROM=secretref:contact-from
```

If you do not have Resend yet, omit the three `secretref` lines. Video processing will still work; only the contact form will fail.

## 6. Get the permanent backend URL

```powershell
az containerapp show `
  --name $APP `
  --resource-group $RG `
  --query properties.configuration.ingress.fqdn `
  -o tsv
```

It will look like:

```text
fancam-api.<something>.<region>.azurecontainerapps.io
```

The API URL is:

```text
https://fancam-api.<something>.<region>.azurecontainerapps.io
```

Verify it:

```powershell
Invoke-RestMethod "https://<your-api-fqdn>/api/health"
```

## 7. Connect the frontend to the backend

The frontend needs the API URL at build time.

Option A — GitHub CLI:

```powershell
gh variable set VITE_API_BASE_URL `
  --body "https://<your-api-fqdn>" `
  --repo emiljinx-core/FanCam-AI
```

Option B — GitHub website:

1. Open the repository.
2. Go to **Settings → Secrets and variables → Actions**.
3. Open the **Variables** tab.
4. Click **New repository variable**.
5. Name: `VITE_API_BASE_URL`
6. Value: `https://<your-api-fqdn>`
7. Save.

Also make sure GitHub Pages is set to deploy from GitHub Actions:

1. Repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

Then push any commit to `main` (or run the workflow manually) and the frontend will redeploy with the API URL baked in.

## 8. Set a budget alert

In the Azure portal:

1. Go to **Cost Management + Billing → Budgets**.
2. Create a budget for `$1` per month covering the resource group.
3. Set alerts at 50%, 80%, and 100%.

Azure for Students has no card, so when the $100 credit is exhausted the subscription is disabled rather than charged. The alert just gives warning before that happens.

## 9. Verify the final links

- Frontend: https://emiljinx-core.github.io/FanCam-AI/
- Health: `https://<your-api-fqdn>/api/health`
- Contact test: submit the form on `/contact`
- Legal pages: `/privacy` and `/terms`

## Important behaviour

- The first API request after idle can be slow because the container must wake.
- Uploads, previews and rendered videos live in the container filesystem and are lost on restart. Users should download results immediately.
- If the LinkedIn post exceeds the free monthly grant, usage draws from the $100 student credit. Set `max-replicas 1` or lower traffic if needed.
- To stop all charges immediately:

```powershell
az containerapp update --name $APP --resource-group $RG --min-replicas 0 --max-replicas 0
```
