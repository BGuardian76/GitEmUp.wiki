# Staging & Commits

The **Changes** tab in the center panel is where you prepare and create commits. It shows the current working tree status and lets you stage, unstage, and review changes file by file.

## Status Icons

Each file in the Changes list has a status indicator:

| Icon | Status | Meaning |
|---|---|---|
| `M` | Modified | File exists in both HEAD and working tree, but content differs |
| `A` | Added | New file staged for the first time |
| `D` | Deleted | File removed from working tree or index |
| `R` | Renamed | File was moved/renamed |
| `?` | Untracked | New file not yet added to git |
| `C` | Conflicted | Merge conflict needs resolution |

## Staging Files

Files are shown in two sections: **Staged** (ready to commit) and **Unstaged** (changed but not yet staged).

- Click **+** next to a file to stage it.
- Click **−** next to a staged file to unstage it.
- Click **Stage All** / **Unstage All** for bulk operations.

## Staging Individual Hunks

The diff pane's left edge carries a small button on the first line of every changed block. In the **unstaged** view it reads **+** and stages just that block; in the **staged** view (the diff shown for a file in the STAGED section) it reads **−** and takes just that block back out. Everything else in the file is left exactly as it was, so one file can hold a staged change and an unstaged one at the same time — which is how you split a mixed edit into separate, coherent commits.

Both work the same way in Full and Side-by-side mode.

Not offered for binary files, files past the diff-size limit, conflicted files, or deletions — a deletion has no partial form, so those stay whole-file only. A file that mixes LF and CRLF line endings is also excluded, because a single file can't be rewritten without guessing which convention to use for the lines you didn't touch; whole-file staging still works there.

## Viewing Diffs

Click any file in the list to open its diff in the panel on the right. The diff viewer shows:

- **Red lines** (−) — removed content
- **Green lines** (+) — added content
- **Gray lines** — context (unchanged lines around the change)

Switch between **Simple**, **Full**, and **Side-by-side** modes using the buttons at the top of the diff panel. The number of context lines shown is configurable in **Settings → Performance → Diff context lines**.

Right-click a file → **Export as Patch…** to save just that file's diff to a `.patch` file — see [Diff Viewer & Compare — Export as Patch](Diff-Viewer-and-Compare#export-as-patch) for the other contexts this works from (whole commits, branch comparisons).

## Discarding Changes

To revert a file to its last committed state:

1. Right-click the file in the Unstaged section.
2. Choose **Discard changes**.

By default, GitEmUp shows a confirmation dialog before discarding. You can disable this in **Settings → Workflow → Confirm before discarding changes**.

> ⚠️ Discarding changes is irreversible — they cannot be recovered from git.

## Deleting Untracked Files

Right-click an untracked file → **Delete file** to permanently remove it from disk. This action is also irreversible.

## .gitignore

Right-click any untracked or newly added file → **Add to .gitignore** to append an ignore rule for that exact path to the root `.gitignore`. If the path is already listed it is silently skipped. You can also open the full **[.gitignore Manager](Gitignore-Manager)** from the toolbar to edit ignore rules and `.git/info/exclude` in detail.

## Writing a Commit Message

The commit message box is at the bottom of the Changes panel, with a **"Commit signature: {name}"** line beneath it showing which identity the commit will be authored as — see [Settings → Identity](Settings#identity) to save and pick between multiple identities per repository. GitEmUp enforces basic conventions:

- The first line is the **subject** (keep it under ~72 characters).
- Leave a blank line, then add an optional longer **body** for details.

Your in-progress message (and the Tags field below it) is preserved if you switch to the **History** tab and back — it only clears after a successful commit, or if you type over it.

## Tagging a Commit on Creation

Below the commit message there is a **Tags** field. Enter one or more lightweight tag names separated by colons (`:`) to apply them to the new commit immediately after it is created.

Example: `v2.1.0:release-q3`

- Tags are **validated before the commit** — if a name already exists, a warning appears and you can choose to skip duplicates or cancel
- Works in both **Commit** and **Commit & Push** flows
- The field clears automatically after a successful commit

You can also create tags from the commit graph (right-click any commit → **Create Tag Here…**) or from the [Tags panel](Tags).

## Creating a Commit

Once you have staged files and a commit message, click **Commit** to create the commit. The commit graph updates immediately.

## Amending the Last Commit

Tick **Amend last commit** above the message box to replace the most recent commit instead of adding a new one — git's `commit --amend`. The message box fills with that commit's existing message, ready to edit; unticking the box restores whatever you had typed before.

Two things it covers:

- **Forgot a file** — stage it, tick Amend, and commit. The file joins the existing commit rather than creating a follow-up one.
- **Typo in the message** — tick Amend, fix the text, and commit with nothing staged. Amending needs only a message, so the usual "stage something first" rule doesn't apply here.

The original **author is preserved** and only the committer is updated, matching git — amending someone else's commit doesn't quietly reassign authorship to you. The parent commit is untouched, so only the tip of the branch changes.

**Amend & Push** stays available as long as the commit you're amending hasn't reached the remote yet — the rewritten commit is still a plain fast-forward there, so it pushes like any other. Once the commit *has* been pushed, that button drops away and a confirmation explains that amending replaces it and the remote will keep the old version until you **Force Push** (in the Remote Actions overflow menu). Force pushing is kept deliberately behind its own confirmation rather than folded into a one-click button.

Amend is unavailable during a merge, rebase, or cherry-pick, and while the repository has no commits yet.

## Soft Reset (Undo Last Commit)

Click the **Soft Reset** button (↩) to undo the most recent commit while keeping all its changes as unstaged modifications. Useful when you committed too early.

## Stash

- **Stash** — saves all uncommitted changes (staged and unstaged) and reverts your working tree to HEAD. Useful when switching branches mid-work.
- **Pop Stash** — restores the most recently stashed changes back to your working tree.

For full stash support — creating named stashes, applying without dropping, exporting to patch files, and importing patch files — see [Stashes & Patch Files](Stashes-and-Patch-Files).

## Merge Conflicts

When a merge conflict exists, conflicted files appear in a dedicated **Conflicted** section. For each conflicted file you can:

| Action | Description |
|---|---|
| Accept Ours | Keep the version from your branch |
| Accept Theirs | Keep the incoming version |
| Open Resolver | Launch the conflict resolver (Raw markers, Per section, or 3-way merge — see [Diff Viewer & Compare — Conflict Resolution](Diff-Viewer-and-Compare#conflict-resolution)) for manual resolution |

The commit message box pre-fills with a default merge message for the whole duration of the merge (not only once every conflict is resolved): a title line (`Merge branch '<source>' into '<target>'`, with a "with conflicts" note if any occurred) followed by a `Conflicts:` list of the affected files.

After resolving all conflicts, stage the resolved files and commit to complete the merge. **Abort Merge** discards the in-progress merge and all conflict resolutions made so far — it now asks for confirmation before doing so.

> Resolving conflicts mid-**rebase** works the same way, with **Continue Rebase** / **Abort Rebase** in place of committing directly — see [Diff Viewer & Compare — Mid-conflict rebase](Diff-Viewer-and-Compare#mid-conflict-rebase).

### Conflict resolver improvements

- **Dedicated window feedback** — when you save a resolution in the separate conflict window, a green banner confirms the file has been staged. You can then close the window safely.
- **Restore as Conflicted** — if you resolve a file, unstage it, and then right-click → **Discard file changes**, GitEmUp detects you are mid-merge and offers **Restore as Conflicted** instead. This puts the file back in the Conflicts section with the original conflict markers so you can re-resolve it from scratch.
