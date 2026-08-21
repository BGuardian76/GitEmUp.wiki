# Basic Workflow

This page walks through the typical daily Git workflow using GitEmUp.

## The Core Loop

```
Pull latest changes
    ↓
Create or switch to a branch
    ↓
Edit files in your editor
    ↓
Stage changes
    ↓
Review diff
    ↓
Write commit message & commit
    ↓
Push to remote
```

## Step 1 — Pull the Latest Changes

Before starting work, make sure your local branch is up to date:

1. Click the **Fetch** button in the Remote Actions toolbar (top right) to download new commits from the remote without merging.
2. If your branch is behind its upstream, click **Pull** to merge or rebase the remote changes.

> Use the **prune** option during fetch to remove remote-tracking branches that no longer exist on the remote.

## Step 2 — Switch or Create a Branch

In the **Branches** panel (left sidebar):

- Click an existing branch to check it out.
- Right-click a branch for more options: merge, rename, delete, compare.
- Click **+** to create a new branch from any ref (HEAD, another branch, or a specific commit SHA).

## Step 3 — Edit Files

Use your preferred editor (VS Code, Neovim, etc.) to edit files. GitEmUp does not include a built-in text editor — it focuses on Git operations.

## Step 4 — Stage Changes

In the **Changes** tab (center panel):

1. Review the list of modified, added, and deleted files.
2. Click a file to see its diff on the right.
3. Click the **+** icon next to a file to stage it, or click **Stage All**.
4. Use **−** to unstage a file.
5. You can also **Discard** changes to revert a file to its last committed state.

## Step 5 — Review the Diff

Click any staged or unstaged file to open the diff viewer. Switch between:

- **Simple** — shows only the changed hunks
- **Full** — shows the entire file with context
- **Side-by-side** — left column (old) and right column (new)

## Step 6 — Commit

1. Type your commit message in the text area at the bottom of the Changes panel.
2. Click **Commit** to create the commit.

> **Tip:** Write commit messages in the imperative mood: "Add feature X" rather than "Added feature X."

## Step 7 — Push

Click **Push** in the Remote Actions toolbar. If the branch has no upstream yet, use **Push & Set Upstream** to publish it to the remote for the first time.

## Stashing Work in Progress

If you need to switch branches with uncommitted changes:

1. Click **Stash** to temporarily save your working tree changes.
2. Switch branches and do your work.
3. Come back to your original branch and click **Pop Stash** to restore.
