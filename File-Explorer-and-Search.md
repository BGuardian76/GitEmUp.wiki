# File Explorer & Content Search

GitEmUp provides two complementary tools for navigating and searching the repository's files: the **File Explorer** and the **Content Search** window.

---

## File Explorer

Open the File Explorer via **Explore → File explorer** in the main toolbar.

### File Tree (Left Pane)

The left pane shows all files tracked by git in a collapsible folder tree:

- Click a folder arrow (▶) to expand or collapse it.
- Folders show a child count badge on the right.
- **Deleted files** (files removed in HEAD but present in history) appear with strikethrough text in italic.
- Use the **search box** in the toolbar to filter files by name — matching folders expand automatically.
- Toggle **"Deleted only"** to show only removed files.

Right-click any file to access:
- Copy path to clipboard
- Show in file manager
- Open with default application

### File History Panel (Right Pane)

Click any file in the tree to open its history on the right:

- **File header** — shows path, ACTIVE/DELETED status, and the last commit that touched it.
- **History list** — all commits that modified this file, across **all local branches** (not just the current branch). GitEmUp follows renames automatically (`--follow`). The maximum number of commits shown is configurable in **Settings → Performance → File history limit**.
- **Branch chip** — each commit row shows a blue chip with the branch name it belongs to (e.g. `main`, `develop`). The label is inferred from branch tips and carried downward to non-tip commits on the same branch.
- **Info button (ⓘ)** — opens a **Commit Info dialog** (see below).
- **Preview button (👁)** — shows the file's content at that commit in an inline preview pane below the history.
- **Download button (⬇)** — saves the file at that commit to disk.
- **Compare button** — opens the **File Compare Window** (see below).

> **Deleted files:** Because history is searched across all branches, files that were deleted on the current branch but existed on another branch (or in the past) now show their full commit history.

### Commit Info Dialog

Click the **ⓘ** button on any history row to open the Commit Info dialog for that commit. It shows:

- Short commit SHA (with a copy button) and the commit summary
- Author name, email, and date
- **Nearest branch** chip — the closest branch that contains this commit (resolved via `git name-rev`)
- Commit body text (if the commit message has a body)
- Full list of files changed in the commit, each with a status badge (A / M / D / R / C) and the number of added and deleted lines. Renamed files show `old path → new path`.

### File Compare Window

The **Compare** button opens a new window showing two versions of the same file side by side.

The toolbar has two rows:
- **Row 1** — file icon, filename, and full path
- **Row 2** — Left selector (left-aligned) and Right selector (right-aligned)

- **Left selector** — defaults to the most recent commit.
- **Right selector** — defaults to the previous commit.
- Both dropdowns list all commits in the file's history.
- Change either dropdown to update the diff immediately.
- The diff renders in **side-by-side mode** using the same viewer as the Changes tab.

---

## Content Search

Open Content Search via **Explore → Search file content** in the main toolbar.

### Searching

1. Select a **branch** from the dropdown (defaults to Current HEAD — disk content including uncommitted edits).
2. Type a search term in the input box.
3. Press **Enter** or click **Search**.

### Search Options

| Control | Description |
|---|---|
| `Aa` toggle | Case-sensitive search (off = case-insensitive) |
| `.*` toggle | Regex mode — interprets the query as a regular expression |
| Branch selector | Search committed content of any local or remote branch |

### Regex Examples

| Pattern | Matches |
|---|---|
| `pub mod \w+;` | Any Rust module declaration |
| `use.*State` | Any React hook import |
| `TODO\|FIXME` | TODO or FIXME comments |
| `^\s*//` | Lines that are only comments |

### Results (Left Pane)

Results are grouped by file. Each group shows the file path and a count badge. Click the group header to expand/collapse. Click a matched line to preview the file.

**Caps:** GitEmUp returns up to **200 matching files** and **2 000 total matched lines** per search by default. Both limits are configurable in **Settings → Performance → Search results limit** and **Search matches limit**.

### File Preview (Right Pane)

Clicking a match loads the full file content with the matched line scrolled into view and highlighted in amber. The preview header shows the file path and branch name (when searching a specific branch).

### Branch Search vs HEAD Search

| Mode | File list | Content read | Shows uncommitted edits |
|---|---|---|---|
| Current HEAD | git HEAD tree | Disk | Yes |
| Specific branch | That branch's tree | Git blob | No |
