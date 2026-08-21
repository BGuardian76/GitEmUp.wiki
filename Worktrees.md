# Worktrees

A **linked worktree** checks out a second branch into its own folder, backed by the *same* underlying repository — same object database, same remotes, same reflog. There's no second clone, no fetching, and no need to stash your current work just to look at another branch. Use it when you want to build/test one branch while continuing to edit another, or review a branch in its own window without disturbing what you're already doing.

Worktrees are exposed two ways in GitEmUp: the **Worktrees** panel in the left sidebar for everyday add/open/remove, and a separate **Worktrees** window (Repository menu → **Worktrees**) for fuller management, including cleaning up stale entries.

---

## Worktrees Panel

The **Worktrees** panel sits near the top of the left sidebar, right below Branches. Click the **WORKTREES** header to collapse or expand it. Each row shows the branch checked out in that worktree (or the short commit hash if it's on a detached HEAD), with small icons for **locked** and **has uncommitted changes** when either applies.

- **Click a row** to open that worktree in its own repository window — a full app shell, independent of the window you clicked from.
- **Right-click a row** for Open, Lock/Unlock, and Remove.
- **`+ New`** in the panel header opens the Add Worktree dialog.

---

## Adding a Worktree

1. Choose **New Branch** (creates a fresh branch off the current HEAD and checks it out in the new worktree) or **Existing Branch** (checks out one of your existing local branches — git refuses to check out a branch that's already checked out elsewhere, including in the main working directory).
2. Pick a **location**: browse for a parent folder, then optionally edit the suggested folder name.
3. Click **Add Worktree**.

> **Note:** a branch can only be checked out in one worktree (or the main repository) at a time. If you try to add a worktree for a branch that's already checked out somewhere, the add fails with an error naming the conflict.

---

## Removing a Worktree

Removing a worktree deletes its folder from disk. The branch itself and its commits are unaffected — they stay in the repository, just no longer checked out anywhere.

If the worktree has **uncommitted changes** or is **locked**, GitEmUp asks for confirmation before discarding them. A clean, unlocked worktree is removed immediately.

---

## Locking a Worktree

Locking a worktree marks it as protected against accidental removal — useful for a worktree on removable/network storage, or one you want a reminder not to clean up casually. A locked worktree still refuses removal even with the confirmation dialog's normal flow; you need to unlock it first, or explicitly confirm through the "locked" warning.

---

## Worktrees Window

Open it from the **Repository** menu → **Worktrees**. It shows every linked worktree in a table (branch, path, dirty status) with inline lock/unlock and remove actions, plus an **Add Worktree** button.

If a worktree's folder was deleted outside GitEmUp (e.g. `rm -rf` from a terminal), it shows up in a separate **Stale** section at the bottom — its administrative registration under `.git/worktrees/` still exists even though the directory doesn't. Click **Prune** to clear that registration without touching anything else.
