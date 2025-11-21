# Rollback Strategy

With GitOps, rollbacks are as simple as reverting a commit. Because Git is the single source of truth for your application's state, you can roll back to a previous state by simply reverting the Git commit that introduced the change.

## How to Rollback

Let's say you've pushed a change that caused an issue in production. Here's how you would roll back:

1.  **Identify the Problematic Commit**: Use `git log` to find the commit that introduced the change.

    ```bash
    git log --oneline
    ```

2.  **Revert the Commit**: Use `git revert` to create a new commit that undoes the changes from the problematic commit.

    ```bash
    git revert <commit-hash>
    ```

    This will open a text editor to allow you to edit the commit message for the revert. Once you save and close the editor, a new commit will be created.

3.  **Push the Revert Commit**: Push the revert commit to the repository.

    ```bash
    git push origin main
    ```

## How Argo CD Handles the Rollback

Argo CD is constantly monitoring your Git repository. When it sees the new revert commit, it will detect that the desired state in the repository has changed.

Argo CD will then automatically sync the application to the state defined in the reverted commit. This means that the changes that caused the issue will be undone in the Kubernetes cluster.

## No More `kubectl` Edits

The key takeaway is that you **do not need to use `kubectl` to perform a rollback**. All changes, including rollbacks, are handled through Git. This provides a clear audit trail of all changes to your application and ensures that the state of your cluster always matches the state defined in your repository.
