# Commit Graph

The **Commit Graph** is the central view of GitEmUp. It shows a visual history of all commits across all branches as a directed acyclic graph (DAG).

## Opening the Graph

The commit graph is visible in the main window's center panel. You can also open a **full-screen Graph Viewer** via **Explore → Open graph viewer** in the main toolbar.

## Reading the Graph

Each row in the graph represents one commit. The columns on the left show the branch topology:

- **Colored dots** — each branch has a unique color assigned automatically
- **Vertical lines** — represent branches running in parallel
- **Diagonal lines** — show where branches diverge or merge
- **Merge nodes** — commits with two incoming lines are merge commits

## Commit Information

Each row shows:

| Column | Content |
|---|---|
| Graph | Branch topology visualization |
| Tags | Tag labels attached to this commit — hideable via the toggle above the header |
| Refs | Branch and HEAD labels attached to this commit |
| Message | First line of the commit message |
| Author | Commit author name |
| SHA | Short commit hash (7 characters) — click to copy the full hash to clipboard; hideable via the toggle above the header |
| Date | Relative or absolute timestamp (configurable in Settings → Appearance) |

Tags and Refs are independently resizable columns, so long tag names no longer crowd out branch labels. Two small toggle buttons above the header (a tag icon and a hash icon) show/hide the Tags and SHA columns; the choice is remembered per browser. In the Refs column specifically, once too many branch/HEAD chips are attached to a commit to fit, a `+N` badge appears in place of the overflow — hover it to see the rest in a tooltip; the Tags column instead truncates and shows a native tooltip listing every tag on hover.

A **search box** (magnifying-glass icon, top-right of the header row) filters commits live by description or author (Find / Find Next, with a match count). Since history loads incrementally, searching can trigger a background load of more commits to look further back, with a confirmation first on large repositories.

## Selecting a Commit

Click any row to select it. The **Commit Detail Panel** opens on the right (or below) and shows:

- Full commit message
- Author and committer info
- Parent commit SHA(s)
- List of changed files with their diff status (Added, Modified, Deleted, Renamed)

Click any file in the list to open its **Diff Viewer** in a new window.

## Right-Click Context Menu

Right-clicking any commit row opens a context menu. Available actions depend on whether the commit is the current HEAD and whether it has already been pushed.

| Action | Available when | Description |
|---|---|---|
| Copy SHA | Always | Copies the full 40-character commit hash to the clipboard |
| Copy Commit Message | Always | Copies the commit summary line to the clipboard |
| Create Branch Here… | Always | Opens a dialog to create a new branch starting at this commit |
| Create Tag Here… | Always | Creates a lightweight or annotated tag at this commit |
| Checkout This Commit | Not HEAD | Checks out this commit, entering detached HEAD state |
| Cherry-pick | Not HEAD | Applies this commit's changes on top of the current HEAD and auto-commits |
| Revert Commit | Has a parent commit | Creates a new commit that undoes this commit's changes |
| Undo Last Commit | HEAD, not yet pushed | Soft-reset HEAD — removes the commit but keeps all file changes staged |
| Reset HEAD to Here › | Not HEAD | Moves HEAD to this commit — opens a submenu to choose the reset mode |

### Reset modes

The **Reset HEAD to Here** item opens a submenu with three modes:

| Mode | Staged changes (index) | Working tree (file changes) | Use when |
|---|---|---|---|
| Soft | Kept staged | Untouched | You want to amend or squash commits |
| Mixed | Unstaged | Untouched | You want to recommit with different staging |
| Hard | Cleared | **Discarded** | You want to completely discard all local changes |

> Hard reset discards uncommitted changes from the working tree, and GitEmUp shows a confirmation dialog before running one — but if there was anything uncommitted at the time, it's auto-stashed first, recoverable from the [Stashes panel](Stashes-and-Patch-Files) even though the reset itself isn't undoable. Soft and Mixed resets don't touch the working tree at all, and both can be undone afterward from [Undo & Recovery → Action History](Branches#undo--action-history). You can disable the hard-reset confirmation prompt in **Settings → Workflow → Confirm before hard reset**.

### Cherry-pick and revert conflicts

If cherry-pick or revert results in merge conflicts, GitEmUp leaves the conflicting files in the working tree and shows a notification banner. Resolve the conflicts in the Changes panel using the conflict resolver, then stage the resolved files and commit manually.

## Graph Viewer Window

The **Graph Viewer** (**Explore → Open graph viewer**) opens the commit graph in a dedicated, larger window. This is useful for repos with many branches where the embedded graph is too narrow.

The graph viewer also shows branch labels as chips next to their latest commit, making it easy to see where each branch currently points.

## Performance

GitEmUp loads up to **500 recent commits** by default. This limit is configurable in **Settings → Performance → Commit log limit**. Higher limits may slow the initial load on very large repositories.

Graph rendering is virtualized — only visible rows are rendered in the DOM — so scrolling through a large history remains smooth regardless of the limit.
