# GitHub — Creating a PR Token

GitEmUp uses a single token for both git HTTPS authentication and pull request management. No separate token is needed.

---

## Option A — Classic PAT (simplest)

1. Go to **github.com → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Click **Generate new token (classic)**
3. Give it a name (e.g. `GitEmUp`)
4. Under **Select scopes**, tick **`repo`** — this covers all git and PR operations including reading reviews and merging
5. Click **Generate token** and copy the value immediately (GitHub only shows it once)
6. Paste the token into GitEmUp's credential field for this repository

The `repo` scope includes read/write access to code, pull requests, and review data. No additional scopes are needed.

---

## Option B — Fine-grained PAT (more restrictive)

Fine-grained tokens are scoped to specific repositories, which limits the blast radius if a token is leaked.

1. Go to **github.com → Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Click **Generate new token**
3. Under **Repository access**, choose the specific repository (or all repositories)
4. Under **Repository permissions**, set:
   - **Contents**: Read and write (for git push/pull)
   - **Pull requests**: Read and write (for listing, creating, merging, and commenting)
   - **Metadata**: Read-only (required by GitHub for all fine-grained tokens)
5. Click **Generate token** and copy the value

> Fine-grained tokens may require approval from your organisation before they become active, depending on your org's policy.

---

## Verifying the Token

After entering the token in GitEmUp, go to **Settings → Auth → Check PR access** to confirm that the token has the right scopes before opening the PR window.
