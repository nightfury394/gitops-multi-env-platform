# GitOps Multi-Env Platform

This repository demonstrates a modern GitOps workflow for managing applications across multiple environments (`dev` and `prod`) using Argo CD and Kustomize. It is designed to be a production-inspired setup that an SRE or DevOps engineer would use to manage Kubernetes application configurations.

## What is GitOps?

GitOps is a way of implementing Continuous Delivery for cloud-native applications. It works by using Git as a single source of truth for declarative infrastructure and applications. With GitOps, the desired state of your system is stored in Git, and an automated process ensures that the production environment matches the state specified in the repository.

## What this Repository Demonstrates

*   **Multi-Environment Management**: The same application (`sample-api`) is deployed to both `dev` and `prod` environments with different configurations.
*   **Kustomize for Configuration Management**: We use Kustomize to manage environment-specific configurations. A `base` configuration is shared, and `overlays` are used to patch the base for each environment.
*   **Argo CD for Continuous Delivery**: Argo CD is used to automatically sync the application state from this Git repository to the Kubernetes clusters.
*   **App of Apps Pattern**: The `clusters` directory demonstrates the "app of apps" pattern, where a root Argo CD application manages the deployment of other applications.

## How Dev vs. Prod Differ

The `dev` and `prod` environments are defined as Kustomize overlays in the `apps/sample-api/overlays` directory. Here are some of the key differences:

| Feature           | Dev                               | Prod                              |
| ----------------- | --------------------------------- | --------------------------------- |
| Replicas          | 1                                 | 3                                 |
| CPU/Memory        | Lower requests/limits             | Higher requests/limits            |
| Logging           | `debug`                           | `info`                            |
| Horizontal Scaling | 1-2 replicas                      | 3-5 replicas                      |

## How Argo CD + Kustomize are Used Together

1.  **Kustomize** is used to define the desired state of the `sample-api` application for each environment. It "kustomizes" the base configuration with environment-specific patches.
2.  **Argo CD** monitors this Git repository.
3.  When a change is pushed to the repository, Argo CD detects the change and automatically syncs the application to the state defined in the Kustomize overlays.
4.  The `sample-api-{dev,prod}-app.yaml` files in `infra/argocd/apps` tell Argo CD where to find the Kustomize configurations for each application.

This setup provides a powerful and automated way to manage application deployments, with Git as the single source of truth.
<img width="7720" height="4620" alt="obraz" src="https://github.com/user-attachments/assets/18f179e6-d855-49ad-b311-2e9fbfded63e" />
