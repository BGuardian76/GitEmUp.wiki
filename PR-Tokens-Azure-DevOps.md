# Azure DevOps — Creating a PR Token

GitEmUp uses a single Personal Access Token (PAT) for both git HTTPS authentication and pull request management.

---

## Creating a Personal Access Token

1. Sign in to **dev.azure.com**
2. Click your avatar in the top-right → **Personal access tokens**
3. Click **New Token**
4. Give it a name (e.g. `GitEmUp`) and set an expiry date
5. Under **Organization**, choose whether the token applies to a specific organisation or all accessible organisations (see below)
6. Under **Scopes**, click **Custom defined** and expand the **Code** section:
   - Tick **Read & write** — required for git auth, listing PRs, creating PRs, and merging
   - Tick **Status** — required for reading branch policy evaluation results (optional but recommended)
7. Click **Create** and copy the token immediately (Azure only shows it once)
8. Paste the token into GitEmUp's credential field for this repository

---

## Scope Summary

| Scope | What it unlocks in GitEmUp |
|---|---|
| Code: Read & write | Git push/pull, list PRs, create PRs, merge, post comments, read reviewer votes |
| Code: Status | Branch policy evaluation results — whether required policies (build, work item, min reviewers) have passed |

If you skip `Code (Status)`, GitEmUp will still show reviewer votes from the PR payload, but it will not be able to read the full policy evaluation results. The merge button will not be blocked by policy state in that case.

---

## Organisation Scope — Specific vs All Organisations

| Setting | When to use |
|---|---|
| **Specific organisation** | You work with a single Azure DevOps org — more restrictive, preferred |
| **All accessible organisations** | You have repositories across multiple orgs and want one token to cover all of them |

GitEmUp stores one token per repository, so you can use different tokens for different orgs.

---

## Verifying the Token

After entering the token in GitEmUp, go to **Settings → Auth → Check PR access**. The check will probe both the git repository endpoint and (if `Code (Status)` is present) the policy evaluations endpoint, and report any missing scopes.
