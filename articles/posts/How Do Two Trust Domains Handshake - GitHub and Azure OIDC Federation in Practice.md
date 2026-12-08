---
date: 2026-12-08
authors:
  - chris-bao
categories:
  - Security
title: How Do Two Trust Domains Handshake - GitHub and Azure OIDC Federation in Practice
---
## Background

Lately I have been building **azureai-hub.com**, a site where I collect and share Azure-based AI solution patterns I design in real projects.

The site itself is a static site on **Azure Static Web Apps (SWA)**. Each solution is an article. Besides text and code, those articles include lots of images—experiment screenshots, AI-generated infographics, and so on. If you bundle all of that into the repo, the deployment package gets huge and SWA costs go up.

So I moved images to **Azure Blob Storage** as an external image host. The site loads pictures over the network at runtime. That keeps the whole site under about **8 MB**, and deployment cost is effectively zero.

Maintaining that image host by hand gets old fast. I wired up an automated pipeline with **GitHub Actions**, **Azure Blob**, **Microsoft Entra ID**, and **OIDC** so uploads stay safe and boring in the good way.

The same pattern generalizes: trigger automation from GitHub Actions and reach into Azure services—you can stretch it to most “CI talks to Azure without long-lived secrets” ideas. Next, let us walk through how this one is built.

![[oidc-federation.jpg]]
## Why Security Matters Here

If you ignore security for a moment, uploading files to Azure Blob from a GitHub Actions pipeline is straightforward. Store something like a **connection string** in GitHub secrets, add a step that runs the Azure CLI, and you are done:

```bash
            az storage blob upload \
              --connection-string "$AZURE_STORAGE_CONNECTION_STRING" \
              --container-name "$AZURE_STORAGE_CONTAINER_NAME" \
              --file "$file_path" \
              --name "$blob_name" \
              --content-type "$content_type" \
              --overwrite true \
              --only-show-errors
```

Azure’s guidance is clear: **do not** park credentials like that in external systems. The simple path works, but it is not something I would ship. The design below exists for that reason—not to over-engineer, but to meet a real requirement with real value.

## Pipeline Architecture

Here is the safer end-to-end flow:

![[Pasted image 20261208110855.png]]

Let us break it down piece by piece.

##### OIDC and identity federation

This is the security foundation.

**OpenID Connect (OIDC)** sits on top of OAuth 2.0 and adds an identity layer. OAuth 2.0 is mostly about **authorization**. Tokens from a plain OAuth flow are usually **access tokens**—and the spec does not require them to carry stable user identity claims. OIDC adds rules: tokens meant for authentication are **ID tokens**, and they must include identity information you can validate.

Inside one trust domain, an app that holds a valid ID token can access services in that domain without re-proving who it is—like carrying a national ID at home.

When you cross into another domain, that ID may not be accepted. You need something the other side trusts—more like showing a passport, then getting a short-lived local credential. That pattern is **identity federation**.

OIDC supports federation: a workload first gets a token from an OIDC-capable issuer, then exchanges it (or follows a federated login path) for credentials in another trust domain.

In our setup, **GitHub** and **Azure** are two domains. A GitHub Actions job requests an OIDC token from GitHub, federates into **Entra ID**, and receives Azure-scoped credentials—enough to reach Blob Storage. Great, right?

OIDC and federation deserve a longer treatment on their own, especially for AI agent scenarios. I will come back to that in future posts; stay tuned.

##### Register the workload in Entra ID

Entra ID does not magically know your GitHub workflow exists. Register an app (or workload identity) there—the usual Entra basics. You will need the **client ID** for GitHub Actions login. Client ID is not a secret; storing it in GitHub is fine.

![[Pasted image 20261208132045.png]]

As noted, authentication should use **federated credentials**. GitHub Actions is a first-class external workload type in Entra. Configure the subject/issuer conditions to match your repo and environment. I am skipping screenshot-by-screenshot detail here to keep the article moving.

![[Pasted image 20261208132309.png]]

##### Azure Blob access with RBAC

A token alone is not enough. Azure still enforces **RBAC**. Assign a role such as **Storage Blob Data Contributor** to the app you registered so the workflow can upload blobs—for example images for this site.

![[Pasted image 20261208132729.png]]

With those pieces in place, we can look at the workflow YAML.

## GitHub Actions in Practice

The workflow has four logical steps. The skeleton looks like this:

```yml
name: Upload vault images to Azure Blob
on:
  push:
    branches:
      - master
      - main
permissions:
  contents: read
  id-token: write

jobs:
  upload:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Collect files to upload
        shell: bash
      - name: Azure login (OIDC)
      - name: Upload to Azure Blob Storage
```

The first two steps are simple: figure out which images in this commit need uploading. Steps three and four are where federation shows up.

Step three, **Azure login (OIDC)**, is GitHub and Entra ID exchanging tokens via OIDC. Because this is a common pattern, you can use a maintained action:

```yaml
      - name: Azure login (OIDC)
        if: steps.collect.outputs.count != '0'
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

Here we only need **tenant ID**, **subscription ID**, and **client ID**—identifiers, not long-lived secrets.

After login, the job session holds an Azure credential. Step four uploads with the CLI:

```bash
            az storage blob upload \
              --account-name "$AZURE_STORAGE_ACCOUNT_NAME" \
              --auth-mode login \
              --container-name "$AZURE_STORAGE_CONTAINER_NAME" \
              --file "$file_path" \
              --name "$blob_name" \
              --content-type "$content_type" \
              --overwrite true \
              --only-show-errors
```

Compared with the connection-string approach at the top, nothing here hard-codes a storage key—we use `--auth-mode login` and the session from `azure/login`. Smart design, right?

## Summary

To keep SWA deployments small, I host images on Azure Blob and upload changes with GitHub Actions. Instead of a **connection string** in the repo, **OIDC federation** lets GitHub and **Entra ID** exchange short-lived credentials; **RBAC** grants Blob write access. The pipeline only stores tenant ID, subscription ID, and client ID. OAuth 2.0 focuses on authorization; OIDC adds verifiable identity (**ID tokens**)—the glue for automated, cross-trust-domain access to Azure. You can reuse the same “GitHub → Azure without secrets” pattern for other CI jobs.