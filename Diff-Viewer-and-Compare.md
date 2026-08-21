# Diff Viewer & Compare

GitEmUp has a rich diff viewer used in multiple contexts: reviewing changes before committing, inspecting historical commits, comparing file versions, and resolving merge conflicts.

---

## Diff Viewer Modes

The diff viewer offers three display modes, selectable via buttons at the top:

| Mode | Icon | Description |
|---|---|---|
| Simple | document | Shows only changed hunks with a few context lines |
| Full | code | Loads the complete file with all context lines (may be slow for large files) |
| Side-by-side | columns | Two-column view — old content on the left, new on the right |

The number of **context lines** shown around each change (Simple and Side-by-side modes) is configurable in **Settings → Performance → Diff context lines** (default: 3).

Diffs, file comparisons, file history, content search results, and the staging diff view are all rendered with **syntax highlighting**, based on the file's language.

### Side-by-Side Mode

- **Left column** (red background) — removed lines
- **Right column** (green background) — added lines
- **Both columns** (neutral) — unchanged context lines
- **Empty rows** — padding to keep the two columns aligned
- Scrolling one column scrolls the other in sync

### Minimap

A compact visual minimap appears on the right edge of the diff. It shows the entire diff in a color-coded thumbnail (red = deletions, green = additions). Click anywhere on the minimap to jump to that position in the diff.

---

## Diff Viewer Window

Opening a commit from the graph or clicking a file in the Commit Detail Panel launches a standalone **Diff Viewer Window**:

- Left pane: list of all files changed in the commit (with status icons and a filter box)
- Right pane: diff for the selected file in the list
- The window title shows the short commit SHA

---

## File Compare Window

The **File Compare Window** (opened from the File Explorer's history panel) lets you compare any two historical versions of a single file:

- **Left dropdown** — selects the "old" version (defaults to latest commit)
- **Right dropdown** — selects the "new" version (defaults to previous commit)
- All commits that touched the file appear in both dropdowns
- Changing either dropdown re-runs the diff immediately
- Renders in side-by-side mode by default; you can switch modes with the toolbar buttons

---

## Conflict Resolution

When a merge conflict exists, opening a conflicted file launches the conflict resolver in one of three modes. Switch modes per-file from the conflict toolbar at any time; **Settings → Workflow → Conflict resolution mode** sets which one opens by default (default: **Per section**).

| Mode | Description |
|---|---|
| **Raw markers** | The file's raw content with git's `<<<<<<<`/`=======`/`>>>>>>>` conflict markers, editable directly like a normal text file — for hand-editing a resolution. |
| **Per section** | Each conflicting hunk shown as its own block with **Take Ours** / **Take Theirs** / **Discard Ours** / **Discard Theirs** actions, or click into the merged content to edit it directly. |
| **3-way merge** | The full three-way layout — Ours (current branch), Ancestor (common base), and Theirs (incoming branch) side by side — for conflicts where seeing the common ancestor clarifies what changed on each side. |

```
┌──────────┬──────────┬──────────┐
│  OURS    │ ANCESTOR │  THEIRS  │
│ (current │ (common  │(incoming │
│  branch) │  base)   │ branch)  │
└──────────┴──────────┴──────────┘
```

A **conflict map** — a slim clickable minimap alongside the editor — shows every conflict's position in the file and whether it's resolved yet; click any marker to jump straight to it. **First/Previous/Next/Last conflict** buttons step through them in order. The Ours/Theirs/Separator highlight colors are customizable in **Settings → Appearance → Conflict colors**.

Before saving, GitEmUp warns if any conflict was left with no content selected on either side, so an accidentally emptied hunk doesn't slip into the resolved file unnoticed.

When satisfied, click **Save & Mark Resolved** to write the merged file to disk and stage it.

### Mid-conflict rebase

Resolving conflicts during a **rebase** (started from the [Branches → Assist wizard](Branches#assist-wizard) or the terminal) works the same way as a merge conflict, with two differences: a **"Rebase in progress"** banner replaces the merge banner in the Changes tab, and the actions are **Continue Rebase** (after all conflicts for the current commit are resolved and staged) / **Abort Rebase** instead of committing directly. A pull that hits a conflict mid-rebase pauses the same way rather than failing outright. Both **Abort Merge** and **Abort Rebase** now ask for confirmation before discarding your in-progress conflict resolutions.

---

## Export as Patch

Right-click almost anywhere a diff applies and choose **Export as Patch…** to write it to a `.patch` file at a location you choose:

| Context | Exports |
|---|---|
| A commit in the History graph | The whole commit's changes |
| A file within a commit's detail panel | Just that one file's changes from the commit |
| A file in the Changes tab or File Explorer | The working-directory or staged diff for that file |
| The [Compare Branches](Branches#comparing-branches) window | The full Base→Target diff, respecting whichever mode (Merge-base or Direct) is currently selected |

Patch files use the same format as `git diff`/`git format-patch`, so they can be applied elsewhere with `git apply` or GitEmUp's own patch-import support (see [Stashes & Patch Files](Stashes-and-Patch-Files)).

## Markdown Preview

For `.md` files, right-click in the File Explorer or Changes panel and choose **Preview Markdown** to open a rendered preview window. It uses the `marked` library and supports:

- Headings, paragraphs, bold, italic
- Ordered and unordered lists (including task lists)
- Code blocks with monospace rendering
- Tables, blockquotes, horizontal rules
- Inline links and images
