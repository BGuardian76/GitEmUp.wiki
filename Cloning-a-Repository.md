# Cloning a Repository

## Opening the Clone Dialog

Click the toolbar's **Repositories** button to open the [Repository Hub](Opening-a-Repository#repository-hub), then click **Clone**.

## Filling in the Fields

| Field | Description |
|---|---|
| **URL** | The remote repository URL (HTTPS or SSH) |
| **Destination** | Local folder where the repository will be cloned |
| **Credentials** | (Optional, HTTPS only) Pick a saved [credential profile](Settings#auth), or enter one-off credentials just for this clone |

## Shallow Clone and Submodules

Two optional checkboxes below the main fields:

- **Shallow clone** fetches only the last *N* commits of history (depth is configurable) instead of the whole repository — much faster for large repositories, at the cost of features that need full history (blame, older commits, some merge/rebase operations) being limited until you fetch more.
- **Clone submodules recursively** additionally fetches and checks out every [submodule](Submodules) the repository declares, and any of theirs, nested — matching `git clone --recurse-submodules`. A submodule that can't be fetched (private, unreachable, deleted) doesn't fail the whole clone; it's left "Not initialized" and reported afterward, fixable manually from the [Submodules panel](Submodules).

## URL Formats

GitEmUp supports standard Git remote URL formats:

```
# HTTPS
https://github.com/user/repo.git

# SSH
git@github.com:user/repo.git

# Local path
/path/to/bare/repo.git
```

## Authentication

For **public repositories**, no credentials are needed.

For **private repositories** over HTTPS, the Clone dialog shows a credential picker:

1. Pick an existing **credential profile** — if one's host matches the URL you entered, it's suggested automatically. Choosing a profile assigns it to the newly cloned repository, so future fetch/pull/push operations don't prompt you again.
2. Or, if you don't want to save anything, choose **Enter credentials just for this clone** and enter a username and password/**Personal Access Token (PAT)** one-off.
   - GitHub: Settings → Developer settings → Personal access tokens
   - GitLab: User settings → Access tokens
3. See [Settings → Auth](Settings#auth) for how credential profiles work and how to manage them outside the Clone dialog.

For **SSH**, ensure your SSH key is loaded in your system's SSH agent before using GitEmUp. SSH key management is handled by your OS/agent, not by GitEmUp.

## After Cloning

Once the clone completes, GitEmUp automatically opens the new repository and loads the default branch (usually `main` or `master`).

> **Tip:** Clone progress is shown in real time. Large repositories may take a moment depending on network speed.
