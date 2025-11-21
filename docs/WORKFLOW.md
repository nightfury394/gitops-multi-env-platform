# GitOps Workflow

This document describes the development and promotion workflow for the `sample-api` application.

## The GitOps Pipeline

The GitOps pipeline is simple and powerful. All changes to the application configuration are made through Git.

1.  **Change**: A developer makes a change to the application's configuration in a Git branch.
2.  **Commit & Push**: The change is committed and pushed to the Git repository.
3.  **Sync**: Argo CD detects the change in the repository and automatically syncs the application to the new state.

## Example: A Developer Makes a Change to the Dev Environment

Let's say a developer wants to increase the number of replicas for the `sample-api` in the `dev` environment.

1.  **Edit the Overlay**: The developer edits the `apps/sample-api/overlays/dev/patch-resources.yaml` file to change the `replicas` field:

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: sample-api
    spec:
      replicas: 2 # Changed from 1 to 2
    ```

2.  **Commit and Push**: The developer commits the change and pushes it to the `main` branch (or a feature branch that gets merged to `main`).

    ```bash
    git add apps/sample-api/overlays/dev/patch-resources.yaml
    git commit -m "feat(dev): increase sample-api replicas to 2"
    git push origin main
    ```

3.  **Argo CD Syncs**: Argo CD, which is monitoring the `main` branch, detects the commit. Within a few minutes, it will automatically apply the change to the `dev` environment, and the number of `sample-api` pods will be scaled to 2.

## Promoting Changes from Dev to Prod

There are several ways to promote changes from `dev` to `prod`. The best approach depends on your branching strategy.

### Option 1: Cherry-Picking Commits

If you are using a single `main` branch for both `dev` and `prod`, you can cherry-pick the commit that made the change to the `dev` environment and apply it to the `prod` overlay.

### Option 2: Using Separate Branches

A more robust approach is to use separate branches for each environment. For example, you could have a `dev` branch and a `prod` branch.

1.  Changes are first made to the `dev` branch.
2.  Once the changes are tested and verified in the `dev` environment, the `dev` branch is merged into the `prod` branch.
3.  Argo CD applications for `prod` would be configured to track the `prod` branch.

This repository is configured to use a single branch (`HEAD`, which is typically `main`), but you can easily adapt it to a multi-branch strategy by changing the `targetRevision` in the Argo CD Application manifests.

### Option 3: Copying Configuration

For simple changes, you can manually copy the configuration from the `dev` overlay to the `prod` overlay. For example, to promote the replica change from the previous example, you would edit `apps/sample-api/overlays/prod/patch-resources.yaml` and update the `replicas` field there.

This approach is less automated but can be effective for small teams or simple applications.
