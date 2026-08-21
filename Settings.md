# Settings

Open the Settings dialog by clicking the **gear icon** at the right side of the main toolbar.

Settings are organized into seven tabs: **Identity**, **Auth**, **Tools**, **Appearance**, **Performance**, **Workflow**, and **Data**.

---

## Identity

Git records an **author name** and **author email** with every commit you create. GitEmUp lets you save multiple named identities (e.g. "Work (GitHub)", "Personal (GitLab)") and pick which one applies **per repository**, instead of a single global override.

### This Repository

If a repository is open, a dropdown at the top lets you choose which saved identity GitEmUp uses for commits here — or **System / global default**. Picking a saved identity writes `user.name`/`user.email` directly into that repository's local `.git/config`, so it also applies outside GitEmUp (e.g. committing from a terminal).

The commit message box in the Changes tab shows a small **"Commit signature: {name}"** line, reflecting whichever identity is currently in effect for the open repository.

### Saved Identities

| Row | Description |
|---|---|
| **System Default** | Pinned, always present. GitEmUp's own fallback identity — not written back to `~/.gitconfig`. Click the refresh icon to re-detect it from your global git config, or edit the Name/Email fields directly to override. Used by any repository whose picker above is set to "System / global default". |
| **Repository Config** | Pinned, shown only when a repository is open. A direct read/write view of *that repository's own* `user.name`/`user.email` in its local `.git/config`, independent of which saved identity is selected above. Click the refresh icon to re-read it after an external change (e.g. running `git config` in a terminal). |
| *(named identities)* | Click **+ Add Identity** to save a new label + name/email pair. Edit or remove any saved identity inline from this list. |

> Only whichever identity is actively selected for a given repository gets written into that repo's `.git/config` — the rest are just stored in GitEmUp's own settings until picked.

---

## Auth

Git/PR credentials are stored as reusable **credential profiles** rather than one-per-repository — save a username/token once under a label, then assign that profile to as many repositories as use it.

### This Repository's Credentials

If a repository is open, a dropdown at the top lets you pick which saved profile GitEmUp uses for HTTPS git operations (fetch/pull/push) and pull request access on **this repository** — or **No credentials**. If a saved profile's host matches this repo's remote, a "Suggested: {profile}" hint appears with a one-click **Use** link.

**Test connection** verifies the assigned profile can authenticate for git operations. **Check PR access** verifies it has enough permission to list, create, and merge pull requests — click it after assigning or editing a profile to confirm it works before opening the PR window. Azure DevOps additionally reports whether the `Code (Status)` scope is present, needed for policy/approval evaluation.

**Block merge when approvals are missing** — when checked (default), the merge dialog disables the Merge button if required approvals haven't been met. Uncheck to switch to warn-only mode. This setting is stored per repository.

### Credential Profiles

Below the repository picker, **Credential Profiles** lists every saved profile with inline edit/remove controls, and an **Add Profile** button to create a new one (label, username, password/token, and an optional host hint used for the suggestion above).

**What to use as a password:** Most modern git hosts have disabled plain-password authentication over HTTPS. Use a Personal Access Token (PAT) instead:

| Host | Where to create a PAT |
|---|---|
| GitHub | Settings → Developer settings → Personal access tokens |
| GitLab | User settings → Access tokens |
| Bitbucket | Personal settings → App passwords |
| Azure DevOps | User Settings → Personal Access Tokens |

See the [Pull Requests — Creating Tokens](Pull-Requests#creating-tokens--per-provider) guide for the exact scopes needed per provider.

Removing a profile that's currently assigned to a repository leaves that repository with no credentials until you assign another one — GitEmUp warns about this before removing.

**Cloning:** the Clone dialog offers the same profile picker inline, so you can assign a profile (or enter one-off credentials just for that clone) without visiting Settings first.

**Upgrading from an older version:** the first time GitEmUp starts after upgrading, any credentials and PR tokens that were stored the old, per-repository way are migrated automatically into profiles (named after the repository they came from) and assigned back to that same repository — nothing to redo by hand.

### Self-Hosted / Custom Providers

Pull request features (list/create/merge, checks, comments) work out of the box against github.com, gitlab.com, bitbucket.org, and dev.azure.com. If your team runs its own instance instead, add it here: **Host** (the hostname your repos' remotes actually use, e.g. `github.mycompany.com` — this is what GitEmUp matches against a repository's remote URL to pick the right provider automatically), a **kind** (GitHub Enterprise, self-hosted GitLab, Bitbucket Server, Azure DevOps Server, or Gitea), and the instance's **API base URL** (e.g. `https://github.mycompany.com/api/v3`). Azure DevOps Server additionally needs a **Collection** name, since its API is organized under one.

Credentials for a custom provider still come from a credential profile above, same as any other repository — this section only teaches GitEmUp how to *reach* the instance, not how to authenticate to it.

### Credential storage

Passwords and tokens are **AES-256-GCM encrypted** — never stored in plain text.

| File | Contents |
|---|---|
| `settings.json` | Git identity + credential profile labels/usernames/host hints, and which profile each repository is assigned |
| `gitemup_passwords.dat` | AES-256-GCM encrypted passwords, keyed by credential profile |
| `gitemup.key` | Per-installation encryption key (generated once) |

All files live in the app data directory:
- **macOS**: `~/Library/Application Support/com.gitemup.app/`
- **Windows**: `%APPDATA%\com.gitemup.app\`
- **Linux**: `~/.config/com.gitemup.app/`

> **If you delete `gitemup.key`**: existing encrypted passwords can no longer be decrypted. Re-enter credentials for affected profiles in this tab to generate new ones.

---

## Tools

Configure the external programs GitEmUp delegates to for operations that go beyond what libgit2 supports.

### Git executable path

GitEmUp uses the system `git` binary for: file history with rename tracking, conflict resolution (accept ours/theirs), and maintenance tools (gc, fsck, clean).

| Field | Description |
|---|---|
| **Git executable path** | Full path to the `git` binary (e.g. `/usr/bin/git`, `C:\Program Files\Git\bin\git.exe`). Leave empty to auto-detect from `PATH`. |

Click **Detect** to have GitEmUp auto-locate `git` and fill the field. The detected path is shown but can be overridden.

### Terminal application

The terminal app GitEmUp opens when you click the **Terminal** button in the toolbar.

| Field | Description |
|---|---|
| **Terminal application** | App name or executable path. |

Examples:
- macOS: `Terminal` (default), `iTerm`, `Warp`
- Windows: `wt` (Windows Terminal), `git-bash`, `cmd`
- Linux: `gnome-terminal`, `konsole`, `xterm`

Click **Detect** to auto-fill with the platform default.

### Command timeouts

How long GitEmUp waits for the external `git` process before giving up and reporting an error. Useful to increase on slow disks/networks or very large repositories where an operation can legitimately take longer than the default.

| Setting | Description | Default |
|---|---|---|
| **Git command timeout (s)** | Timeout for local git commands: applying patches, patch pre-checks, and conflict resolution (accept ours/theirs, restore). | 30 |
| **Git push timeout (s)** | Not currently used — tag push and remote tag delete now go through the same credentialed git engine as branch push/pull, which doesn't apply a timeout. Kept in case it's needed again later. | 60 |

> **Not yet exposed here:** a separate fetch stall-timeout (60s default) governs fetch/pull/clone specifically, guarding against a remote connection that stalls partway through. It exists as a persisted setting but currently has no Settings UI control — changing it requires editing `settings.json` directly.

---

## Appearance

Controls how GitEmUp looks and formats displayed data.

| Setting | Options | Default |
|---|---|---|
| **Theme** | Dark, Light, System (follows the OS light/dark setting and updates live if it changes) | Dark |
| **Language** | English, Español (Spanish is machine-translated; some error messages from git operations remain in English regardless of language) | English |
| **Font size** | Small (11px), Normal (13px), Large (15px) | Normal |
| **Date format** | Relative ("2 hours ago"), Absolute (ISO datetime) | Relative |
| **Toast duration (ms)** | How long notification toasts stay on screen before fading out | 4000 |
| **Toast position** | Screen corner where notification toasts appear: Bottom right, Bottom left, Top right, Top left. The newest toast always appears closest to that corner. | Bottom right |

Changes to font size, date format, and toast settings take effect immediately without restarting.

### Conflict colors

Customize the highlight colors used when resolving merge conflicts (see [Diff Viewer & Compare — Conflict Resolution](Diff-Viewer-and-Compare#conflict-resolution)):

| Row | Highlights |
|---|---|
| **Ours** | Your current branch's version of a conflicting section |
| **Theirs** | The incoming version of a conflicting section |
| **Separator** | The `=======` divider between them |

Each row has a native color picker plus a **reset to default** button, which clears the override and falls back to the current theme's colors.

---

## Performance

Adjust limits to balance memory use and responsiveness. Higher limits show more data per page but use more memory and may slow each page load in very large repositories.

| Setting | Description | Default |
|---|---|---|
| **Commit log limit** | How many commits are fetched per page in the main history graph. The graph loads more automatically as you scroll, so this controls page size, not a hard cap on total history shown. | 500 |
| **File history limit** | How many commits are fetched per page when viewing a file's history in the File Explorer (same load-more-on-scroll behavior). Also bounds how many commits are scanned when building the file tree's last-changed info. | 2000 |
| **Search results limit** | Maximum matching files returned per Content Search. Set to 0 for no limit. | 200 |
| **Search matches limit** | Maximum matched lines returned per Content Search. Set to 0 for no limit. | 2000 |
| **Diff context lines** | Lines of unchanged context shown around each change in diffs | 3 |
| **Max diff lines** | If a file's diff has more changed lines than this, GitEmUp shows a "too large to display" placeholder instead of rendering it, to avoid freezing on huge diffs. | 5000 |
| **Enable rename detection** | Shows a file renamed outside GitEmUp (or without `git mv`) as a single "Renamed" entry in the Changes tab instead of a separate delete + add. Off by default since it adds scan cost on repos with many changed files. | Off |
| **Rename similarity threshold** | Only shown when rename detection is enabled. How close two files' contents must be (%) to count as a rename, matching git's own default. | 50 |
| **Dangling commit scan limit** | Maximum number of unreachable commits shown by the [Undo & Recovery](Branches#recovering-branches-deleted-outside-gitemup) window's dangling-commit scan, newest first. A repository with a long history can have thousands of unreachable commits — raising this limit is your call, and can make that scan noticeably slower. | 200 |

> A search with either limit set to 0 still has to scan every file to confirm there are no more matches — a query that matches nothing scans the whole repo regardless of the limits, so "no limit" can take a while on a large repository.

### Pull request watching

| Setting | Description | Default |
|---|---|---|
| **Check interval** | How often GitEmUp checks watched repositories/PRs in the background for new comments, new PRs, or status changes. Options range from every 1 to every 60 minutes. A change takes effect from the next background check, not immediately. | 3 minutes |

See [Pull Requests → Watching & Notifications](Pull-Requests#watching--notifications) for what triggers a notification and where to start/stop watching.

---

## Workflow

Behavioral preferences that affect how git operations work.

| Setting | Description | Default |
|---|---|---|
| **Default branch name** | Branch name used when initializing a new repository | `main` |
| **Confirm before discarding changes** | Show a confirmation dialog before discarding unstaged changes | On |
| **Confirm before hard reset** | Show a warning dialog before executing a hard reset from the commit graph context menu | On |
| **Confirm before force push** | Show a warning dialog before force-pushing the current branch | On |
| **Confirm before deleting a branch** | Show a confirmation dialog before deleting a local branch | On |
| **Deleted branch history limit** | How many recently deleted branches (per repository) GitEmUp keeps around for [Restore](Branches#recovering-a-deleted-branch) — oldest entries drop off past this limit. Set to 0 to disable tracking | 50 |
| **Confirm before deleting a tag** | Show a confirmation dialog before deleting a tag (local or local+remote) | On |
| **Confirm before dropping a stash** | Show a confirmation dialog before dropping a stash | On |
| **View stash diff on click** | When checked, clicking a stash in the left sidebar's Stashes panel opens its diff viewer immediately. When unchecked, clicking does nothing — use the right-click menu's "View Diff" instead. | On |
| **Select HEAD commit when opening, cloning, or initializing a repository** | Automatically selects and scrolls to the HEAD commit in the History tab whenever a repository is opened, cloned, or initialized. If HEAD isn't on the first loaded page, GitEmUp loads more pages in the background (without asking) to find it. Off by default since it adds a background load you may not need. | Off |
| **Watch repositories for changes made outside GitEmUp** | Watches the open repository's `.git` directory and working tree, and refreshes automatically when something changes it — a commit, checkout, `git add` or fetch run in a terminal, or a file saved in another editor. Views holding unsaved input (a draft commit message, an amend in progress, an open conflict resolver, the Assist wizard) are never refreshed underneath you: those changes wait behind a **"repository changed"** button in the tab strip instead, which also covers refreshing the commit graph. Ignored files (`.gitignore`, `.git/info/exclude`) don't trigger anything. On Linux, a very large working tree can exceed the system's `fs.inotify.max_user_watches` limit — GitEmUp then watches `.git` only and says so in that button's tooltip. Turn this off if a repository generates more filesystem activity than you want tracked. | On |
| **Default reset mode** | Marks the matching option with "(default)" in the Reset submenu of the commit graph (Soft / Mixed / Hard) — a label only, it doesn't reorder or auto-trigger the destructive Hard option | Soft |
| **Conflict resolution mode** | Default view when opening a conflicted file — Raw markers, Per section, or 3-way merge. Can still be switched per-file from the conflict toolbar regardless of this default. See [Diff Viewer & Compare — Conflict Resolution](Diff-Viewer-and-Compare#conflict-resolution). | Per section |

---

## Watches

Not to be confused with the Workflow tab's filesystem-watching preference above — this is about **notifications**: repositories and pull requests you've asked GitEmUp to poll and alert you about (via a bell/watch toggle elsewhere in the app), managed globally here in one place instead of repo by repo.

**Watched Repositories** lists every repository currently being watched, regardless of which one is open right now, with a per-row remove button and an **Unwatch All** action. **Watched Pull Requests** does the same for individually-watched PRs (name and PR number per row). Both removal actions ask for confirmation first.

---

## Data

Manage cached data GitEmUp keeps outside the repositories themselves.

### Stats

Lists every repository with a cached [Stats](Stats) result — name and the date it was generated. Each row has a **Clear stats** button to drop just that repository's cache, plus a **Clear all stats** button to drop every cached repository's stats in one action. Both ask for confirmation first.

Clearing a repo's stats doesn't remove it from the Repositories list — its Stats tab just goes back to the "not generated yet" state and recomputes the next time you open it or click Refresh there.

---

## About

Click the **GitEmUp** name label at the left of the toolbar to open the About dialog, which shows:

- Application version
- Tech stack (Tauri 2 + React 19 + Rust)
