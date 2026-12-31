# Private POD-Store review setup

The `Blue Ant Private POD-Store Review` workflow is a manual, read-only review path for the private `r30796106-collab/POD-Store` repository.

## One-time GitHub setup

1. In GitHub, create a **fine-grained personal access token**.
2. Set **Resource owner** to `r30796106-collab`.
3. Under repository access, select **Only select repositories** and choose only `POD-Store`.
4. Grant **Contents: Read-only**. Do not grant Contents write, Actions write, Administration, Secrets, or workflow permissions. GitHub's mandatory Metadata read permission is expected.
5. In the `Blue-ant` repository, open **Settings → Secrets and variables → Actions → New repository secret**.
6. Name the secret `CARTMITRA_POD_STORE_READ_TOKEN` and paste the token value. Never paste the token into ChatGPT, an issue, a commit, or a workflow file.

## Run

Open **Actions → Blue Ant Private POD-Store Review → Run workflow**, choose the branch/tag/commit to review (default `main`), and start the workflow. Download the `blue-ant-private-pod-store-review` artifact when the run completes.

## Security boundary

- The workflow is `workflow_dispatch` only; it does not run for pull requests or fork contributions.
- The private checkout is pinned to the single repository `r30796106-collab/POD-Store`.
- The fine-grained token should be scoped to that repository and Contents read-only.
- Checkout credentials are not persisted in either workspace.
- The packaged Blue Ant review runs the fixed read-only specialists. It does not execute target project code, run target tests, modify the target repository, or push commits.
- The artifact contains review findings and should be treated as private project information.
- The GitHub Actions workflow's own `GITHUB_TOKEN` has only `contents: read`.
