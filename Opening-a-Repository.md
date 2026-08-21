# Opening a Repository

## Repository Hub

The toolbar's **Repositories** button (shows the current repo's name, or "Repositories" when none is open) is the single place to open, clone, switch, or add a repository — there are no separate standalone Open/Clone buttons elsewhere in the toolbar. Clicking it opens the Repository Hub as a dialog; when no repository is open in the current window, the same hub is shown inline in the center panel instead.

At the top of the hub:

- **Open Folder** browses for a repository folder on disk and opens it.
- **Clone** opens the [Clone dialog](Cloning-a-Repository) to clone a remote repository and open it in one step.
- A **search box** filters the list below by name or path as you type.

Below that, previously opened, cloned, or initialized repositories are listed — click any entry to reopen it directly, without browsing for the folder again.

- GitEmUp remembers up to 20 repositories, most-recently-opened first.
- Reopening a repository that's already in the list just moves it back to the top — it doesn't create a duplicate entry.
- **Pin** a repo (the pin toggle on its row) to keep it at the top, in its own **Pinned** section, regardless of how recently it was opened.
- **Folders** — click a row's folder icon to file that repo under a name or nested path (e.g. `Work/ClientA`); unpinned repos are then grouped and shown as a collapsible folder tree instead of a flat list. Folder changes sync live across any other open GitEmUp windows.
- Hover a row for a **✕** button that removes it from the list without touching the repository on disk, and an option to open it in a **new window** instead of the current one.
- Each repository can only be open in one window at a time — clicking an already-open repo focuses that existing window rather than opening a duplicate. Open windows also show the repo name and current branch in their title, so several open repos are easy to tell apart in the taskbar or alt-tab list.
- If a listed folder has been moved, deleted, or is no longer a git repository, clicking it shows an error with a **Close & Remove** option to clean up the stale entry — or, if the folder still exists but is no longer a git repo, GitEmUp offers to initialize it instead (same flow as opening a non-git folder directly).

### Dashboard Chips

Each row also shows a quick, at-a-glance status of that repository without opening it: current branch (or "detached HEAD"), a dirty-file count if anything's uncommitted, an ahead/behind count against its upstream if it has diverged, and an unread pull request count if any watched PRs have new activity. Each piece loads independently, so a slow or unreachable PR host on one repository never blocks the (fast, local) git summary from showing on any row. A refresh icon on the row recomputes it on demand.

## What Gets Loaded

When you open a repository, GitEmUp reads:

| Item | Description |
|---|---|
| HEAD branch | The currently checked-out branch name |
| HEAD OID | The SHA of the current commit |
| Commit graph | Recent commits across all branches (limit configurable in Settings → Performance) |
| Branch list | All local and remote-tracking branches |
| Working tree status | Modified, staged, untracked, and conflicted files |

## Initializing a New Repository

If you open a folder that is **not** a git repository, GitEmUp offers to initialize it:

1. A dialog appears: **Initialize Repository**
2. Set the **default branch name** (pre-filled from Settings → Workflow, default: `main`)
3. Optionally check **Create an initial empty commit**
4. Click **Initialize** — GitEmUp runs `git init` and opens the new repository immediately

The folder does not need to be empty. GitEmUp initializes git in place and you can start staging and committing existing files right away.

> **No initial commit?** If you skip **Create an initial empty commit**, the repository opens with an "unborn" branch — the toolbar shows your chosen branch name with a **(no commits yet)** hint, and the Branches panel and commit graph stay empty until you make your first commit. This is normal git behavior (a branch only exists once it has a commit to point to), not an error.

## Detached HEAD State

If the repository you open is in a **detached HEAD** state (HEAD points to a commit SHA rather than a branch name), GitEmUp detects this automatically and shows a recovery dialog. See **Branches → Detached HEAD State** for details.

## Repository Info

Click the **ℹ️ info button** in the toolbar to see a summary panel with:

- Full repository path
- HEAD branch name and commit SHA
- Whether the repo is a bare repository
- Remote names and URLs
- Commit and contributor statistics

## Bare Repositories

GitEmUp can open bare repositories (those without a working directory, typically server-side mirrors). Most features that require a working directory (staging, content search with disk reads, export ZIP) will be unavailable for bare repos.

## Troubleshooting

**"Failed to open repository"** — Make sure the selected folder contains a `.git` directory. If it doesn't, GitEmUp will offer to initialize one.

**Opening a submodule directly.** An **initialized** submodule's directory has its own `.git` file (a redirect to the parent's `.git/modules/<name>` storage, the same mechanism worktrees use) and opens as a fully independent repository window like any other — it just starts in **detached HEAD** state, since a submodule always checks out a specific recorded commit rather than a branch. An **uninitialized** submodule has no `.git` at all yet (nothing has been cloned into it), so it opens the same as any other non-git folder — use the [Submodules panel or window](Submodules) to initialize it first. Note that a repository opened this way has no indication that it's a submodule of another project — that relationship is only visible from the parent repo's Submodules panel.
