# Stashes & Patch Files

## What is a stash?

A stash is a temporary save of your uncommitted work. It lets you set aside changes in progress without committing them — for example, when you need to quickly switch to another branch to fix a bug, but you're not ready to commit what you're working on.

When you pop or apply the stash later, the changes come back exactly as they were. Stashes are global to the repository, so a stash created on branch A can be applied on branch B.

---

## Stashes panel

The **Stashes** panel is in the left sidebar, below Tags. It shows all stashes in the repository, ordered from newest to oldest, with a timestamp relative to now.

A **search box** at the top of the panel filters the list by message as you type.

**Click** any stash to open a diff viewer showing exactly what changes it contains. This can be turned off in Settings → Workflow ("View stash diff on click") if you'd rather clicking do nothing and only use the right-click menu — useful if you tend to click stashes accidentally while scrolling.

**Right-click** a stash for the context menu.

---

## Creating a stash

Click the **+ New** button in the Stashes panel header. An optional message field appears — type something descriptive (e.g. `WIP: refactoring login flow`) or leave it blank. Press **Stash** or hit Enter.

The stash captures all staged and unstaged changes, as well as untracked files. Your working tree is then clean.

> You can also stash automatically when switching branches if GitEmUp detects a conflict — see [Branching & Merging](Branches).

---

## Pop, Apply, and Drop

Right-click a stash to see these options:

| Action | What it does |
|--------|-------------|
| **Pop** | Restores the stash changes to the working tree and removes the stash entry |
| **Apply** | Restores the stash changes but keeps the stash entry (useful to apply the same changes to multiple branches) |
| **Drop** | Deletes the stash entry without applying it — recoverable afterward from [Undo & Recovery → Action History](Branches#undo--action-history) |

After Pop or Apply, the restored changes appear in the **Changes** tab as unstaged modifications, ready to stage and commit.

---

## View Diff

Right-click a stash → **View Diff** to open a full diff viewer window showing every file changed in that stash, with added/removed lines highlighted.

This includes **untracked files** (new files that were not yet tracked by git when the stash was created). They appear as fully-added files in the diff.

---

## Export stash as a patch file

A patch file is a text file containing a unified diff — it describes exactly which lines were added and removed. Patch files can be shared with teammates, attached to tickets, archived, or imported into any repository.

**To export:**
1. Right-click a stash in the panel
2. Choose **Export as Patch…**
3. A save dialog opens — choose a destination and filename
4. Click Save

The exported `.patch` file is a plain text unified diff compatible with standard `git apply` and `patch` tools on all platforms. Untracked files that were stashed are included in the patch as new-file additions.

---

## Import a patch file

Importing a patch applies the changes in a `.patch` file to your current working tree without committing. The changes appear in the **Changes** tab as unstaged modifications — you can review, stage, and commit them as normal.

**To import:**
1. Use **Import/Export → Apply patch file** in the main toolbar
2. A file open dialog appears — select a `.patch` or `.diff` file
3. GitEmUp opens a **Patch Preview** modal before applying anything

### Patch Preview modal

The preview shows:
- A list of every file the patch touches, with the number of added and deleted lines
- A per-file error message if a file is missing in the current working tree
- An overall status badge:
  - **Applies cleanly** — the patch can be applied as-is
  - **3-way merge available** — the patch conflicts with the current state but git can resolve it using a three-way merge
  - **Cannot apply** — the patch cannot be applied even with 3-way merge

**Buttons at the bottom:**

| Button | Appears when | Action |
|---|---|---|
| **Apply** | `Applies cleanly` | Applies the patch directly |
| **Apply (3-way merge)** | `3-way merge available` | Applies with `git apply --3way`; may leave conflict markers to resolve manually |
| **Cancel** | Always | Closes the modal without touching the working tree |

> **Tip:** Importing a patch is non-destructive — it only modifies tracked files in the working tree. Nothing is committed or staged automatically.

---

## Cross-platform notes

Export and import use the system git binary and the native file dialog on each OS, so paths with spaces work correctly on macOS, Windows, and Linux.
