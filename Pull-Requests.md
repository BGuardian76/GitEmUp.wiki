# Pull Requests

GitEmUp can list, create, merge, and comment on pull requests directly from the toolbar's **Collaborate** menu — without leaving the app or opening a browser.

---

## Supported Services

Pull request management is available for repositories hosted on:

| Service | Notes |
|---|---|
| **GitHub** | `github.com` — classic PATs and fine-grained PATs |
| **GitLab** | `gitlab.com` — personal access tokens |
| **Bitbucket** | `bitbucket.org` — app passwords |
| **Azure DevOps** | `dev.azure.com` / `visualstudio.com` — personal access tokens |

The **Collaborate** menu's Pull Requests item only appears when GitEmUp detects one of these services from the repository's remote URL. Repositories with no remote, a local remote, or a self-hosted instance that can't be identified will not show it.

---

## Opening the Pull Requests Window

Use **Collaborate → Pull requests** in the main toolbar to open the Pull Requests window as a separate panel.

When the window opens, GitEmUp immediately checks whether the stored credentials have enough permission to manage pull requests. There are two outcomes:

- **Check passes** — the PR list loads automatically.
- **Check fails** — a token prompt is shown explaining what is missing and where to create a new token.

---

## Token Requirements

GitEmUp uses whichever [credential profile](Settings#auth) is assigned to the repository — the same profile used for HTTPS git operations. No separate configuration is needed if the token has sufficient scope.

If the assigned profile's token is read-only, GitEmUp will ask you to update it (or assign a different profile) with write access:

| Service | Required scope / permission | Additional for approvals |
|---|---|---|
| **GitHub** classic PAT | `repo` | Already included |
| **GitHub** fine-grained PAT | `Pull requests: Read and write` | Already included |
| **GitLab** | `api` | Already included (EE/Ultimate only) |
| **Bitbucket** | App password with `Pull requests: write` | Already included |
| **Azure DevOps** | `Code (Read & write)` | Add `Code (Status)` for policy evaluations |

The token is stored encrypted, keyed to the credential profile rather than the repository — assigning that profile to another repository reuses the same stored token. It is never stored in the repository itself.

See **Settings → Auth → Check PR access** to verify that your assigned profile has the right permissions without having to open a PR first.

---

## Creating Tokens — Per Provider

### GitHub

1. Go to **github.com → Settings → Developer settings → Personal access tokens**
2. Choose **Tokens (classic)** and click **Generate new token**
3. Select the `repo` scope (covers all PR operations including read/write and reviews)
4. Alternatively, use a **Fine-grained token**: set `Pull requests: Read and write` under Repository permissions
5. The same token works for both git HTTPS auth and PR management — no separate token needed

→ Full walkthrough: [PR Tokens — GitHub](PR-Tokens-GitHub)

### GitLab

1. Go to **gitlab.com → User settings → Access tokens** (top-right avatar menu)
2. Click **Add new token**
3. Select the `api` scope — this covers all PR (merge request) operations including approvals
4. `read_api` is not enough; merge and comment operations require `api`
5. The same token works for both git HTTPS auth and PR management

→ Full walkthrough: [PR Tokens — GitLab](PR-Tokens-GitLab)

### Bitbucket

1. Go to **bitbucket.org → Personal settings → App passwords** (avatar menu → Personal settings)
2. Click **Create app password**
3. Select: **Repositories: Read** and **Pull requests: Write**
4. Note: Bitbucket App Passwords require your **username** alongside the password — GitEmUp will ask for both
5. The same app password works for both git HTTPS auth and PR management

→ Full walkthrough: [PR Tokens — Bitbucket](PR-Tokens-Bitbucket)

### Azure DevOps

1. Go to **dev.azure.com → User Settings → Personal Access Tokens** (top-right)
2. Click **New Token** and set the organization scope
3. Under **Code**, select **Read & write** — this covers git auth and basic PR operations (list, create, merge)
4. To enable **approval/policy evaluation** visibility, also enable **Code: Status**
5. If you skip `Code (Status)`, GitEmUp will still show reviewer votes but cannot read policy evaluation results
6. Use **Settings → Auth → Check PR access** to confirm which scopes are active

→ Full walkthrough: [PR Tokens — Azure DevOps](PR-Tokens-Azure-DevOps)

---

## Listing Pull Requests

The PR list shows three tabs:

- **Open** — pull requests currently open for review
- **Closed** — merged and declined/abandoned pull requests
- **All** — open and closed combined, sorted by last updated

Each row shows the PR number, title, author, base ← head branches, age, and comment count. Click any row to open the detail view.

### View modes

Two toggle buttons sit between the tab bar and the New PR button:

- **List** (≡) — flat chronological list (default)
- **Group by author** (⊞) — PRs grouped under collapsible sections, one per contributor, sorted alphabetically. Click a section header to collapse or expand it.

The view mode is independent of the selected tab — you can combine any tab with either view.

---

## PR Detail

The detail view shows:

- Title, number, and state badge (Open / Merged / Closed)
- Author, branch direction (`base ← head`), and creation date
- **Approval status bar** (when approval data is available)
- Description body, rendered as **markdown** (headings, lists, tables, task lists, code blocks, links, and sanitized inline HTML)
- Comments thread, each comment also rendered as markdown
- A **watch bell** — see [Watching & Notifications](#watching--notifications)
- A link to open the PR in the browser

### Approval Status Bar

When the PR has approval data, a status bar appears below the meta row showing:

- **Approval count** — `X/Y approved`, coloured green when all required approvals are met
- **Review state** — Approved / Changes requested / Pending review
- **Blocking checks** — any issues preventing merge (conflicts, branch policy violations, blocking issues)
- **Not mergeable** indicator — when the provider reports the PR cannot be merged

The bar is only shown for providers that return approval data (GitHub, GitLab, Bitbucket, Azure DevOps). It does not appear for Gitea, Gogs, or unrecognised remotes.

### Posting a Comment

Type in the comment box at the bottom of the detail view and click **Comment**. The thread refreshes immediately after posting.

### Merging

Click **Merge** (visible on open, non-draft PRs) to open the merge dialog.

---

## Merge Strategies

| Strategy | Description | GitHub | GitLab | Bitbucket | Azure DevOps |
|---|---|---|---|---|---|
| **Merge commit** | Preserves all commits with a merge commit | ✓ | ✓ | ✓ | ✓ |
| **Squash** | Combines all commits into one | ✓ | ✓ | ✓ | ✓ |
| **Rebase** | Replays commits on top of the base branch | ✓ | — | — | ✓ |

Unsupported strategies for the current service are shown greyed out in the dialog.

### Merge Pre-flight

Before allowing a merge, GitEmUp checks:

- **Approvals** — if the PR has required approvals and they haven't been met, a banner is shown and the merge buttons are disabled
- **Mergeability** — if the provider reports the PR cannot be merged (e.g. conflicts), the merge buttons are disabled with an explanation

By default GitEmUp **hard-blocks** merging when approvals are missing. You can change this to a warn-only mode per repository in **Settings → Auth → Block merge when approvals are missing**. When unchecked, the warning banner still appears but the buttons remain active.

> **Note:** Approval requirements are enforced by the provider regardless of GitEmUp's setting. If you disable the block and force a merge, the provider API may still reject it.

---

## Creating a Pull Request

Click **New PR** in the top-right corner of the PR list.

Fill in:

- **Title** — short summary of the changes
- **Description** — optional longer explanation
- **From (head)** — the branch containing your changes (defaults to the current branch)
- **Into (base)** — the target branch (e.g. `main`)
- **Draft** — creates the PR as a draft if checked

Click **Create pull request**. GitEmUp opens the detail view for the newly created PR.

---

## Watching & Notifications

GitEmUp can check watched repositories and pull requests in the background and notify you of changes, without the Pull Requests window needing to be open.

### Starting a watch

- **Watch a whole repository** — click the bell icon in the top-right of the Pull Requests window to watch all of that repository's open PRs.
- **Watch a single PR** — click the bell icon in a PR's detail view, next to the external-link icon.

Click the same bell again to stop watching.

### What triggers a notification

For a watched repository, GitEmUp reports:

- **New pull request** — a PR that wasn't there on the previous check (the very first check after you start watching just establishes a baseline; it won't fire for PRs that already existed)
- **New comments** — the comment count on a PR increased
- **Status changed** — an open PR is no longer open (merged, closed, or abandoned)

For an individually watched PR, GitEmUp additionally reports:

- **Review changed** — the review/approval state changed
- **Mergeability changed** — the PR newly reports a conflict that would block merging

### Notification bell

A **bell icon** in the main toolbar shows a small badge when there's something unread. Click it for a popover listing every notification, across every repository — not scoped to whichever repo happens to be open, since the point is to catch updates on repos you aren't currently looking at. Each entry shows the repo name, PR number, and a short description; click one to open (or focus) that PR's detail window, which also dismisses it. A **Clear all** button empties the list; GitEmUp keeps at most the 50 most recent entries.

Next to the bell, a small countdown shows time until the next background check. The check interval is configurable in **Settings → Performance → Pull request watching → Check interval** (default: every 3 minutes).

---

## Notes

- GitEmUp loads up to 50 pull requests per tab. Pagination is not yet supported.
- GitLab calls these **Merge Requests** internally; GitEmUp normalises the terminology to Pull Requests throughout the UI.
- Azure DevOps comment count is not shown in the list view (the API requires a separate call per PR to retrieve it).
- Self-hosted instances of Gitea and Gogs are not yet supported.
