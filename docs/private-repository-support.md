# Private repository support for Blue Ant

Blue Ant's GitHub Actions audit workflows can inspect a private repository using a dedicated, least-privilege GitHub fine-grained personal access token (PAT).

## One-time setup

1. In GitHub, open the account settings for the repository owner and create a **fine-grained personal access token**.
2. Set the resource owner to `r30796106-collab`.
3. Under repository access, select **Only select repositories** and select only the private repositories Blue Ant is expected to inspect (for example, `POD-Store`). Do not grant access to every repository unless that is deliberately required.
4. Grant **Contents: Read-only**. GitHub automatically provides the required Metadata read access. Do not grant Contents write, Actions write, Administration, or other permissions for this read-only audit use case.
5. In the `Blue-ant` repository, open **Settings → Secrets and variables → Actions → New repository secret**.
6. Create a secret named `BLUE_ANT_WORKER_TOKEN` and paste the token value.

The token is used only as the checkout credential for the target repository. Both audit workflows set `persist-credentials: false`; the token is not passed to Blue Ant's specialist processes or target code. The default `GITHUB_TOKEN` remains the fallback for public repositories.

## Workflows

- **Blue Ant ChatGPT Control Bridge**: accepts its existing owner-authored issue command, validates the target repository against the existing owner allowlist, then checks out that repository read-only.
- **Blue Ant Sub-bot Review**: accepts a target repository only under `r30796106-collab`, then runs the fixed read-only specialists.

The secret must be configured by a repository administrator. Adding a token to chat or granting verbal permission does not create the GitHub Actions secret.

## Security boundary

The credential should be scoped to only the private repositories needed for audit. The workflow permissions remain read-only for repository contents. The specialists inspect checked-out files; they do not receive the PAT, execute target code, or write to the target repository.
