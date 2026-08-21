# Branches

The **Branches** panel is one of the collapsible panels in the left sidebar (alongside **Tags**, **Stashes**, **Contributors**, and **Tools**). It lists all local branches and remote-tracking branches and is the main interface for branch management in GitEmUp. Click the **BRANCHES** header to collapse or expand the panel.

A **search box** at the top of the panel filters branches by name as you type; any folder containing a match auto-expands so results aren't hidden inside a collapsed group.

## Branch List

Branches are grouped into sections:

- **Local** — branches on your machine
- **Remotes** — remote-tracking branches (e.g. `origin/main`)
- **Recently Deleted** — branches deleted through GitEmUp, shown collapsed by default, each with a **Restore** action (see [Recovering a Deleted Branch](#recovering-a-deleted-branch) below)
- **Merged/Removed** — commits reachable from history but whose branch no longer exists locally, shown collapsed by default as a reference of branches git has already discarded (this section and the search box hide each other — Merged/Removed and Recently Deleted are both skipped while a search is active)

Branch names containing `/` (e.g. `feature/login-flow`) are grouped into a collapsible folder tree, same as a file browser — `feature/login-flow` and `feature/signup` both nest under one `feature` folder. Chains of single-child folders are merged into one row (e.g. `a/b/c` collapses to a single `a/b/c` label if `b` has no other children).

The currently checked-out branch is marked with a **●** indicator and highlighted.

Each branch shows:
- Branch name
- Ahead/behind count relative to its upstream (e.g. `↑2 ↓1`)
- Color chip matching the branch's color in the commit graph — right-click a branch → **Set Branch Color** opens a native color picker directly in the context menu (with a hex readout and a reset-to-default button), no separate dialog needed

## Checking Out a Branch

Click a branch name to check it out. GitEmUp will switch your working tree to that branch.

If you have **uncommitted changes**, a conflict dialog will appear offering:
- **Stash & checkout** — stash your changes, switch branch, then pop the stash
- **Force checkout** — discard uncommitted changes and switch (destructive)
- **Cancel** — abort the checkout

## Creating a Branch

Click the **+ New** button in the **Branches** panel header to open the Create Branch dialog:

1. Enter a branch name.
2. Choose the starting point: current HEAD, another local branch, a remote branch, or a specific commit SHA.
3. Optionally check **Checkout after creation**.
4. Click **Create**.

## Fast-Forward

If a local branch is behind its upstream (e.g. `origin/develop` has new commits), a **fast-forward** button (⚡) appears next to it. Clicking it advances the local branch pointer to match the remote without creating a merge commit — only works when there are no diverging local commits.

## Merging

Right-click any branch and choose **Merge into current** to merge it into your active branch. A dialog lets you choose:

| Strategy | Description |
|---|---|
| Fast-Forward | Only moves the pointer; no merge commit created |
| Merge commit | Always creates a merge commit, preserving history |

If there are conflicts, GitEmUp will display the conflicted files in the Changes panel and open the Conflict Resolver for each file.

## Assist Wizard

Right-click any branch other than the one currently checked out and choose **Assist…** for a guided walkthrough of the ways to combine it with your current branch, titled `Assist: '<source>' → '<target>'`. Each option explains what it will actually do before you commit to it:

| Option | What it does |
|---|---|
| **Merge** | Hands off to the regular [Merging](#merging) dialog. |
| **Rebase** | Replays your current branch's commits on top of the other branch's tip, one at a time, each as a brand-new commit — for a clean linear history instead of a merge commit. Best for private/unpushed work, since it rewrites commit hashes. If your branch appears to already be pushed, the wizard warns that a rebase will require a force-push afterward. A conflicting commit pauses the rebase for resolution without undoing commits already reapplied before it — see [Diff Viewer & Compare — Mid-conflict rebase](Diff-Viewer-and-Compare#mid-conflict-rebase). |
| **Cherry-pick** | Pick specific commits from the other branch (checkboxes, applied in order) to bring onto your current branch individually, rather than the whole branch. Each applied commit keeps its original message but gets a new hash — a copy, not a move — and the source branch is never touched. If one commit conflicts, commits already applied before it stay applied while you resolve just that one. |
| **Just compare** | Opens [Compare Branches](#comparing-branches) without changing anything. |

## Interactive Rebase

A more hands-on alternative to the Assist Wizard's plain **Rebase**, for rewriting history rather than just replaying it unchanged. Two entry points:

- From the Assist Wizard: choose **Rebase**, then **Interactive…** instead of confirming the plain rebase.
- Right-click any commit in the commit graph → **Rebase Interactively from Here…**, using that commit's parent as the rebase base (hidden when the commit's range to HEAD would cross a merge commit, which interactive rebase can't handle).

Either opens a detached **Interactive Rebase** window listing every commit in range, each with an action you can change per-commit:

| Action | Effect |
|---|---|
| **Pick** | Keep the commit as-is (the default for every commit) |
| **Reword** | Keep the commit's changes, edit its message |
| **Edit** | Pause the rebase right after this commit is applied, so you can amend it or make further changes before continuing |
| **Squash** | Combine into the previous commit, keeping both messages for editing |
| **Fixup** | Combine into the previous commit, discarding this commit's message |
| **Drop** | Remove the commit entirely |

Drag rows to reorder commits before starting. Once you click **Start**, GitEmUp works through the list in order; an **Edit** breakpoint or a merge conflict pauses the rebase and shows the main window's Staging panel with a banner explaining what to do — resolve there, then continue from the same banner. The detached window itself updates to reflect completion (or that it was aborted) once you finish from the main window, even if you've closed or navigated away from it in the meantime.

Like the plain Rebase option, this rewrites commit hashes — best for private/unpushed work, and requires a force-push afterward if the branch was already pushed.

## Renaming a Branch

Right-click any local branch → **Rename…** to open the Rename dialog. The current name is pre-filled — edit it and press **Enter** or click **Rename** to confirm. Press **Escape** or click **Cancel** to abort.

> **If the branch has a remote upstream:** GitEmUp shows a warning that only the local branch is renamed. The remote branch keeps its original name. If you want the remote to match, push the renamed branch under its new name and delete the old remote branch separately.

Remote tracking branches (shown under **Remotes**) cannot be renamed — they reflect the name used on the remote server.

## Deleting a Branch

Right-click a local branch → **Delete**. If the branch has unmerged commits, GitEmUp refuses the plain delete and offers a **Force Delete** escalation instead, so an unmerged branch's commits are never lost silently. Remote branches can be deleted after pushing the deletion.

## Cleaning Up Merged Branches

The **✨ sparkles icon** in the Branches panel header opens **Clean up merged branches** — a batch action for clearing out local branches that are already fully merged into another branch, rather than deleting them one at a time. Pick a **target branch** (defaults to the currently checked-out one) and check off which of the branches already merged into it to delete, then confirm. Every branch deleted this way is recorded the same as a single delete, so they're all recoverable from [Recently Deleted](#recovering-a-deleted-branch) afterward.

## Recovering a Deleted Branch

Every time you delete a local branch through GitEmUp, it records the branch's name and the commit it pointed to before removing it. That record shows up in the **Recently Deleted** section of the Branches panel (collapsed by default — click to expand).

To restore one:

1. Expand **Recently Deleted** and find the branch.
2. Click the restore (↺) icon next to it.
3. Confirm the name in the dialog and click **Restore** — GitEmUp recreates the branch pointing at the exact commit it had when deleted.

If a branch with that name already exists by the time you restore (e.g. you recreated it in the meantime), the dialog flags the collision and lets you pick a different name instead of failing or silently overwriting anything.

**Scope and limits:**
- Only tracks branches deleted **through GitEmUp** — branches removed via the `git` CLI or another tool outside the app won't appear here.
- History is kept **per repository**, capped at a configurable number of entries (Settings → Workflow → *Deleted branch history limit*, default 50) — the oldest entries drop off once the cap is reached.
- An entry disappears from the list on its own if the underlying commit is eventually garbage-collected by git (rare, and generally only after a long period with no other branch/tag keeping it reachable).

## Recovering Branches Deleted Outside GitEmUp

The **Recently Deleted** section above only tracks branches deleted *through* GitEmUp. For a branch deleted some other way (the `git` CLI, another tool, before you started using GitEmUp), open the **Undo & Recovery** window via **Repository → Undo & Recovery** in the main toolbar.

It offers two independent scan methods, either or both at once:

| Method | Finds | Trade-off |
|---|---|---|
| **Scan reflog** | Branches you had checked out recently, by parsing HEAD's reflog — gives a real branch name | Only covers branches checked out locally within git's reflog retention window (~90 days by default) |
| **Scan dangling commits** | Any commit no longer reachable from any branch/tag (`git fsck --unreachable`) — catches branches never checked out, or whose reflog already expired | No branch name (you name it yourself on restore); can be slow and noisy on a repository with a long history, so results are capped by the [Dangling commit scan limit](Settings#performance) setting |

Check one or both boxes and click **Start Scan**. Results merge into one list (deduplicated — if both methods find the same commit, the reflog's name wins) showing the commit message, author, relative date, short SHA, and which method found it. Click the restore icon on any row to recreate that branch, same **Restore** dialog and name-collision handling as Recently Deleted.

Already-tracked commits (ones showing in Recently Deleted) are filtered out of scan results automatically, so you won't see duplicates across the two features.

The **Undo & Recovery** window has two more tabs alongside the recovery scan above.

## Reflog Tab

Browses HEAD's raw reflog directly — every place it has pointed recently: commits, checkouts, resets, merges, rebases, pulls, cherry-picks. Each row shows the action, commit message, committer, and date.

- Click the **eye** icon to preview that commit in a diff window without touching anything.
- Click the **reset** icon to reset HEAD straight back to it — same Soft/Mixed/Hard choice as [resetting from the commit graph](Commit-Graph), with the same hard-reset confirmation.

## Undo / Action History

Tracks three destructive operations so you can reverse them: resetting to a commit (soft or mixed only), dropping a stash, and force-pushing. Each entry shows a plain-language description and an **Undo** button, newest first.

| Action | What Undo does |
|---|---|
| **Reset (soft/mixed)** | Resets back to where HEAD was before — moving the index back to match too, for a mixed reset |
| **Stash drop** | Restores the stash to the top of the stash list (`stash@{0}`); its original position among any other stashes isn't reconstructed |
| **Force push** | Force-pushes the remote branch back to the commit it was at before |

**What's deliberately not covered:**

- **Hard reset** discards the working tree with nothing left to reverse it from, so it isn't recorded here at all. Instead, GitEmUp auto-stashes any uncommitted changes right before a hard reset runs — a toast confirms it — recoverable from the [Stashes panel](Stashes-and-Patch-Files) instead of Action History.
- **Discarding changes** (edits that were never committed) have no git object to point back to, so they're not reversible this way — same as plain git.

History is kept **per repository**, capped at the same configurable limit as [Recently Deleted branches](#recovering-a-deleted-branch) (Settings → Workflow → *Deleted branch history limit*). An entry disappears from the list on its own if the commit it points to is no longer resolvable (e.g. eventually garbage-collected).

**Undoing out of order:** Reset and Force Push entries are tied to a specific branch (shown in its own column) and to the exact state that action left things in. If something has changed since — a newer reset or force push to the same branch, a new commit, or switching to a different branch entirely — undoing an older entry is blocked with an explanation instead of silently jumping back past whatever happened after it. In practice this means undoing several entries for the same branch has to go newest-first, same as a normal undo stack; the button greys out (and explains why) once it's no longer the newest for its branch, or once you've switched away from that branch. Stash drop has no such restriction — each dropped stash is independent of the others.

## Comparing Branches

**Repository → Compare Branches** in the main toolbar opens a dedicated window for comparing any two branches directly, independent of the commit graph or a pull request.

- Pick a **Base** and **Target** branch from the two dropdowns. A **swap** button (⇄) exchanges them in one click.
- Once both are picked, an ahead/behind indicator shows how many commits each side has that the other doesn't — or a "tracking · in sync" note if they're identical.
- Two diff modes, as radio buttons below the branch pickers:
  | Mode | Shows |
  |---|---|
  | **Merge-base (3-dot)** | Only what Target actually adds since it diverged from Base — matches what a merge or pull request would bring in. This is the default. |
  | **Direct (2-dot)** | Raw file differences between the two tips, including unrelated changes made on either side after diverging. |
- The file list on the left works like any other diff view in GitEmUp — click a file to see its diff on the right.
- Right-click anywhere in the window → **Export as Patch…** to save the full Base→Target diff (respecting whichever mode is selected) as a `.patch` file — see [Diff Viewer & Compare — Export as Patch](Diff-Viewer-and-Compare#export-as-patch).

## Branch History Window

Right-click any branch → **Branch History** to open a dedicated window showing that branch's full commit log with graph, author, date, and file changes per commit.

A **Compare** panel alongside the commit log shows:

- Commits in the selected branch not in the current branch (ahead)
- Commits in the current branch not in the selected branch (behind)
- Files that differ between the two branch tips

---

## Detached HEAD State

A **detached HEAD** means your repository's HEAD points directly to a commit SHA rather than a branch name. This happens when you:

- Check out a specific commit (not a branch) from the graph context menu
- Check out a tag
- Run `git checkout <SHA>` in the terminal

### How GitEmUp detects it

When you open a repository or switch state, GitEmUp checks whether HEAD resolves to a branch. If it resolves to a bare SHA, a **Detached HEAD** dialog appears automatically.

### Recovery options

The dialog offers three choices:

| Option | Description |
|---|---|
| **Create a branch here** | Enter a new branch name — GitEmUp creates it pointing to the current HEAD commit and checks it out |
| **Checkout a branch** | Pick an existing local branch to return to (your current position in history is lost unless you created a branch) |
| **Stay detached** | Dismiss the dialog and continue with HEAD detached — commits you make will not belong to any branch |

> **Warning:** If you choose "Stay detached" and make commits, those commits are at risk of being garbage-collected when you later switch to a branch. Create a branch before committing in detached HEAD state.
