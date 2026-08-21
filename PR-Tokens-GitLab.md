# GitLab — Creating a PR Token

GitEmUp uses a single token for both git HTTPS authentication and merge request (pull request) management. No separate token is needed.

---

## Creating a Personal Access Token

1. Sign in to **gitlab.com** (or your self-hosted instance)
2. Click your avatar in the top-right → **Edit profile**
3. In the left sidebar, click **Access tokens**
4. Click **Add new token**
5. Give it a name (e.g. `GitEmUp`) and set an expiry date if required by your organisation
6. Under **Select scopes**, tick **`api`**
7. Click **Create personal access token** and copy the value immediately (GitLab only shows it once)
8. Paste the token into GitEmUp's credential field for this repository

---

## Why `api` and not `read_api`

| Scope | Covers |
|---|---|
| `read_api` | Read-only access — can list MRs and comments, but **cannot** merge or post comments |
| `api` | Full access — list, create, merge, comment, and read approval data |

GitEmUp requires `api` because it needs to merge MRs and post comments. `read_api` will pass the initial permission check but will fail when you try to merge.

---

## Approval Data (GitLab EE / Ultimate only)

The GitLab approval API (`/merge_requests/{iid}/approvals`) is only available on **Premium** and **Ultimate** plans. On the free Community Edition, GitEmUp will show the MR without approval counts. The merge button is not blocked in that case.

---

## Verifying the Token

After entering the token in GitEmUp, go to **Settings → Auth → Check PR access** to confirm that the token has the right scopes before opening the PR window.
