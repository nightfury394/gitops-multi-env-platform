# Setup Guide

This document provides the steps to set up the GitOps platform on a Kubernetes cluster.

## Prerequisites

*   A Kubernetes cluster
*   `kubectl` configured to connect to your cluster
*   A GitHub repository forked from this one.

## 1. Install Argo CD

The `infra/argocd/install` directory contains the manifest to install Argo CD.

```bash
# Create the namespace for Argo CD
kubectl create namespace argocd

# Apply the installation manifest
kubectl apply -n argocd -f infra/argocd/install/argocd-install.yaml
```

This will install Argo CD in the `argocd` namespace.

## 2. Access the Argo CD UI

By default, the Argo CD API server is not exposed with an external IP. To access it, you can use port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

The UI will be available at `https://localhost:8080`.

The initial password for the `admin` user is stored in a secret. You can retrieve it with the following command:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## 3. Connect Your Git Repository

Before applying the project and application manifests, you need to update the `repoURL` in the following files to point to your forked repository:

*   `infra/argocd/projects/project-dev.yaml`
*   `infra/argocd/projects/project-prod.yaml`
*   `infra/argocd/apps/dev/sample-api-dev-app.yaml`
*   `infra/argocd/apps/prod/sample-api-prod-app.yaml`
*   `clusters/dev/argocd-root-app.yaml`
*   `clusters/prod/argocd-root-app.yaml`

Replace `https://github.com/your-repo/gitops-multi-env-platform.git` with the URL of your repository.

## 4. Apply the Argo CD Projects

Next, apply the Argo CD project manifests. These projects provide a way to group applications and restrict what can be deployed and where.

```bash
kubectl apply -f infra/argocd/projects/
```

## 5. Deploy the Applications

You can deploy the applications using the "app of apps" pattern. This will deploy the root application, which in turn will deploy all the applications defined in the `infra/argocd/apps` directory.

### Deploy to Dev

```bash
kubectl apply -f clusters/dev/argocd-root-app.yaml
```

### Deploy to Prod

```bash
kubectl apply -f clusters/prod/argocd-root-app.yaml
```

Once applied, you should see the `root-dev` and `root-prod` applications in the Argo CD UI. These applications will then deploy the `sample-api-dev` and `sample-api-prod` applications, respectively.
