# Tips & Shortcuts

---

## Window Management

The **left sidebar** contains seven collapsible panels, in order: **Branches**, **Worktrees**, **Submodules**, **Tags**, **Stashes**, **Contributors**, and **Tools**. Click any panel header to collapse or expand it. Each expanded panel can be independently resized by dragging the divider below it (drag shows a preview line; the panel only actually resizes once you release). If the combined height of all expanded panels exceeds the sidebar's visible area, the sidebar itself scrolls — panels are never squeezed smaller than a usable minimum to force everything to fit. Both the collapsed/expanded state and the sizes are remembered across restarts. The sidebar itself is hidden until a repository is open.

GitEmUp uses multiple native windows. Each secondary view (Diff Viewer, File Explorer, Content Search, Graph Viewer, Branch History, Undo & Recovery, File Compare, .gitignore Manager) opens in its own window.

- All secondary windows can be **open simultaneously** — no need to close one to open another.
- Clicking a toolbar button for a window that is already open will **focus** that window instead of opening a duplicate.
- Windows are **independent** — closing a secondary window does not affect the main window or other windows.
- Window sizes and positions are remembered by the OS across sessions.

### Background activity indicator

A thin pink sweeping bar appears at the very top edge of each window whenever that window is performing a background operation (loading commits, fetching, running a diff, etc.). The bar disappears as soon as the operation completes. Each window tracks its own activity independently — a long fetch in the main window does not light up the File Explorer bar.

---

## Keyboard Shortcuts

Press **`?`** anywhere in the main window (outside a text field) to open a live cheat sheet of everything below.

Cmd is the modifier on macOS, Ctrl everywhere else — shown here as Cmd/Ctrl. Every shortcut is scoped to the main window; the many detached tool windows (Diff Viewer, File Explorer, etc.) don't have their own shortcut set.

| Shortcut | Action |
|---|---|
| Cmd/Ctrl+Enter | Commit (while the commit message box is focused) |
| Cmd/Ctrl+Shift+Enter | Commit & Push (while the commit message box is focused) |
| Cmd/Ctrl+Shift+A | Stage all unstaged files |
| Cmd/Ctrl+Shift+U | Unstage all staged files |
| Cmd/Ctrl+F | Focus search (History's search bar if the History tab is active, otherwise the Branches panel's) |
| Cmd/Ctrl+R | Refresh the current tab |
| Cmd/Ctrl+1 / 2 / 3 / 4 | Go to Changes / History / Notes / Stats |
| Cmd/Ctrl+Shift+F | Fetch |
| Cmd/Ctrl+Shift+L | Pull |
| Cmd/Ctrl+Shift+P | Push |
| Cmd/Ctrl+K | Open the command palette |
| `?` | Open the keyboard shortcuts cheat sheet |

None of these fire while a text field (an input, textarea, or dialog field) is focused, so typing a literal `?` or `f` anywhere is always safe — except Cmd/Ctrl+Enter, which is meant to work while typing the commit message itself.

## Other Keyboard Tips

| Shortcut | Context | Action |
|---|---|---|
| `Enter` | Content Search input | Trigger search |
| `Escape` | Any dialog | Close / cancel |
| `Click` | Commit in graph | Select commit, show detail |
| `Right-click` | Commit in graph | Open context menu |
| `Right-click` | File in Changes | Open file context menu |
| `Right-click` | Branch in list | Open branch context menu |
| `Click` | Tag in Tags panel | Jump to commit in History |
| `Right-click` | Tag in Tags panel | Open tag context menu |

---

## Right-Click Menus

Most items in GitEmUp respond to right-click:

- **Commits in the graph** — right-click any commit for: Copy SHA, Copy Commit Message, Create Branch Here, Create Tag Here, Checkout This Commit, Cherry-pick, Revert Commit, Undo Last Commit (HEAD only, unpushed), and Reset HEAD to Here with soft/mixed/hard submenu. See [Commit Graph](Commit-Graph) for full details.
- **Files in Changes panel** — discard/restore/delete, add to .gitignore, copy path, show in file manager, view file history, open with. During a merge: **Restore as Conflicted** appears on resolved files that have been unstaged.
- **Files in File Explorer** — copy path, show in file manager, open with
- **Branches in Branches panel** — checkout, merge into current, rename, delete, compare with current, show history
- **Tags in Tags panel** — Jump to Commit, View Tag Details, Copy Tag Name, Push to remote (a submenu if more than one remote is configured), Delete Tag, Delete Tag + Remote (also a submenu with multiple remotes). See [Tags](Tags) for full details.

---

## Color Coding

GitEmUp uses consistent colors across all views:

| Color | Meaning |
|---|---|
| 🟢 Green | Added lines / active files |
| 🔴 Red | Deleted lines / deleted files |
| 🔵 Blue | Accent color for selected items, links, counts |
| 🟡 Amber | Highlighted search match in file preview |
| Branch colors | Auto-assigned per branch in the commit graph |

---

## Troubleshooting

### "No repository open"
The selected path does not contain a `.git` directory. If you open a non-git folder, GitEmUp offers to initialize a new repository there — see **[Opening a Repository](Opening-a-Repository)** for details.

### Credential errors during fetch/pull/push
- For HTTPS: update credentials via the key icon in the Remote Actions toolbar. Use a Personal Access Token instead of your account password for GitHub/GitLab/Bitbucket.
- For SSH: GitEmUp does not manage SSH keys. Ensure your SSH agent is running and has your key loaded (`ssh-add`).

### Credentials or cached data ignored for one specific repository
If a repository is opened through a symbolic link — or a Windows junction or redirected folder, e.g. a `dev` folder that actually points at a second drive — GitEmUp can report **"No credentials configured"** on fetch/pull/push even though **Settings → Auth** clearly shows a profile assigned to it. The same repository's Stats may also regenerate on every visit instead of loading from cache, and its Recently Deleted branch list may come up empty.

Everything else behaves normally: history, diffs, staging, commits, and branch operations are unaffected. The cause is that some features save their data under the path you opened, while others use the real path that link resolves to, so the two don't find each other.

**Workaround:** reopen the repository from its resolved path. To find it, run `git -C <path> rev-parse --show-toplevel` in a terminal — that prints the real location. Opening the repo from that path gives it a single consistent identity, after which credentials and cached data work as expected. This is a known limitation.

### Merge conflicts not showing in resolver
Click the conflicted file in the Changes panel. If the **Open Resolver** button is missing, the file may already have been manually edited and the conflict markers removed. Stage it manually if the content is correct.

### "Some files weren't updated by this pull" dialog
This isn't an error — it means a plain fast-forward pull found one or more files that already had local changes before you pulled, and deliberately left them as they were instead of silently overwriting your work. Review the listed files in the Changes tab; they predate the pull and won't reappear on future pulls once committed, discarded, or stashed.

### Pull left everything staged instead of committed
If **"Commit merged changes immediately"** was unchecked in the Pull dialog, and your branch had genuinely diverged from the remote (not a plain fast-forward), pull stops right after merging so you can review before committing — this is intentional. Check the box next time if you'd rather it commit automatically, or just commit manually this time from the Changes tab. A yellow **Abort Merge** banner is shown the whole time this state is active, in case you want to back out instead.

### Content Search returns no results
- Make sure a repository is open and HEAD is valid (at least one commit).
- Binary files and files over 1 MB are skipped automatically.
- If searching a specific branch, check that the branch has the file you expect.

### File Explorer shows no history for a file
History is searched across all local branches, so deleted files should still show their history. If history is empty:
- Check that the git executable path in **Settings → Tools** is correct. Click **Detect** to auto-fill it.
- Confirm the file has at least one commit anywhere in the repository history.

### Export ZIP is slow
For large repositories, the ZIP export reads every tracked file from disk. Progress is shown in real time. Do not close the app during export.

### The commit graph is empty
This can happen if the repository has no commits yet (new repo), or if GitEmUp could not resolve HEAD. If you just initialized a new repository with no initial commit, the toolbar shows your branch name with a **(no commits yet)** hint — make your first commit and the graph, Branches panel, and toolbar label will all populate normally. See **[Opening a Repository](Opening-a-Repository#initializing-a-new-repository)** for details.

### Detached HEAD dialog appears unexpectedly
You likely checked out a specific commit SHA (not a branch) from the graph context menu or via the terminal. See **[Branches → Detached HEAD State](Branches#detached-head-state)** for recovery options.

---

## Getting More Help

- **GitHub Issues** — report bugs and request features at the project repository.
- **Console window** — check the IPC log for detailed error messages from the Rust backend.
- **This Help window** — click the BookOpen icon in the toolbar to reopen it at any time.
- **Release Notes** — the first page in this Help window; also reachable from the "GitEmUp `<version>`" link in the bottom-right corner of the empty state (no repository open).
