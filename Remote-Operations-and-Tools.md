# Remote Operations & Tools

---

## Remote Actions Toolbar

The **Remote Actions** component sits on the right side of the main toolbar and provides quick access to fetch, pull, and push operations.

### Fetch

Downloads new commits, branches, and tags from the remote **without** modifying your local branches or working tree.

Options:
- **Remote** — select which remote to fetch from (typically `origin`)
- **Prune** — removes local remote-tracking branches that no longer exist on the remote (e.g. after a merged PR is deleted)

After fetching, the branch list updates with accurate ahead/behind counts.

### Pull

Fetches from the remote and integrates the changes into your current branch.

Options:
- **Remote** and **branch** to pull from
- **Rebase instead of merge** — instead of creating a merge commit, replays your local commits on top of the fetched commits (cleaner history, but rewrites local SHAs)
- **Create merge commit even if fast-forward is possible** — always produces a merge commit, even when a plain fast-forward would do, to keep an explicit record in history
- **Commit merged changes immediately** — checked by default. When your branch has genuinely diverged from the remote (not a plain fast-forward), pull merges the incoming changes and, with this checked, commits the result right away. **Unchecking it** stops right after merging, leaving everything staged so you can review before committing yourself — this is intentional, not a stuck state, and the Changes tab shows an **Abort Merge** banner the whole time a merge like this is in progress.
- **Include commit messages in merge commit body** — appends each individual commit's summary line to the merge commit message, instead of just the generic "Merge branch '...' of ..." line.

**If a plain fast-forward pull leaves some files looking unchanged:** a small dialog — *"Some files weren't updated by this pull"* — explains exactly which ones and why: those files already had local changes before you pulled, so the fast-forward deliberately left them as they were rather than overwrite your work. It lists the specific file paths so you can review them in the Changes tab; this is expected safety behavior, not an error, and it only appears when there's actually something to explain.

### Push

Sends your local commits to the remote. Clicking **Push** executes immediately — no dialog — using the first configured remote and the current branch. If the branch has no upstream yet, the upstream is set automatically on the first push (the button shows **Publish** in that case).

The Push button has a small **▾** arrow on the right that opens a dropdown with:

- **Force Push** — overwrites the remote branch with your local state. A confirmation dialog appears before executing. ⚠️ Any commits on the remote not present locally will be lost — though the push itself can be undone afterward from [Undo & Recovery → Action History](Branches#undo--action-history), which force-pushes the remote branch back to where it was.

---

## Manage Remotes

Open the **Manage Remotes** window via **Repository → Manage remotes** in the main toolbar. This is available whenever a repository is open.

### Remote list

Each configured remote is shown as a row with its name, URL, and protocol badge. If the remote has a separate push URL it is shown below the fetch URL.

### Editing a remote

Click the **pencil icon** next to any name or URL to edit it inline:
- Press **Enter** or click ✓ to save
- Press **Escape** or click ✗ to cancel

| Action | How |
|---|---|
| Rename remote | Click pencil next to the name, enter new name, press Enter |
| Change URL | Click pencil next to the URL, enter new URL, press Enter |
| Remove remote | Click the trash icon → confirm in the dialog |

Removing a remote only deletes the local configuration — the remote server and its contents are not affected.

### Adding a remote

At the bottom of the window, enter a **name** (e.g. `origin`, `upstream`) and a **URL** (HTTPS or SSH), then click **Add**. The remote is available immediately for fetch, pull, and push operations.

### Testing a connection

Click the **Test** button on any remote row to verify connectivity. GitEmUp uses the same credential path as fetch and push — if you can already push to a remote, the test will pass. The result appears inline below the row:

- **Green** — connected successfully, shows the remote HEAD commit SHA
- **Red** — connection failed, shows the error from git (auth failure, wrong URL, network issue, etc.)

> **Note:** A failed test with an authentication error on an HTTPS remote usually means you need to configure a Personal Access Token in **Settings → Auth**. See [Credentials](#credentials) below.

---

## Credentials

GitEmUp stores HTTPS credentials as reusable **credential profiles** rather than one set per repository — a profile can be assigned to any number of repositories.

To update which credentials this repository uses:
1. Open **Settings → Auth**.
2. Pick an existing profile from **This Repository's Credentials**, or create a new one under **Credential Profiles** (username + password/Personal Access Token, stored encrypted, never in the repository itself).

Use the **Test connection** button on the Auth tab to verify the assigned profile works without doing a full fetch. See [Settings → Auth](Settings#auth) for the full picture, including cloning with a profile and automatic migration from older versions.

---

## Tools Panel

The **Tools** panel provides Git maintenance commands. Open it from the left sidebar (Branches, Tags, Stashes, Contributors, **Tools**).

| Tool | Git equivalent | Description |
|---|---|---|
| **Git GC** | `git gc` | Runs garbage collection — compresses objects and removes unreachable data. Frees disk space in large repos. |
| **Git Fsck** | `git fsck` | Verifies the integrity of the object database. Reports any corruption or dangling objects. |
| **Git Clean** | `git clean -fd` | Removes untracked files and directories from the working tree. |
| **Fetch All** | `git fetch --all` | Fetches from all configured remotes simultaneously. |
| **Remote Prune** | `git remote prune` | Removes stale remote-tracking references for a specific remote. |

Each tool shows its output in a result dialog after completion. These tools call the system `git` binary directly; the executable path used is the one configured in **Settings → Tools → Git executable path**.

---

## Export as ZIP

**Import/Export → Export as ZIP** packages the entire repository's current HEAD content into a ZIP file.

1. Click **Export as ZIP**.
2. Choose a save location in the file picker.
3. GitEmUp walks the HEAD tree and writes each tracked file into the archive, preserving the directory structure.
4. Progress is shown in real time (current file / total files).

Binary files, directories, and gitignored files are handled correctly. The exported ZIP reflects only committed content (not the `.git` directory or uncommitted changes).

---

## Console Window

The **Console** — opened from the **Tools** panel in the left sidebar — shows a live log of all IPC commands GitEmUp sends to its Rust backend.

Each entry shows:
- Timestamp
- Command name (e.g. `get_commit_diff_cmd`)
- Parameters (truncated for readability)
- Result status (success / error) and duration

This is useful for debugging, understanding what GitEmUp is doing internally, or reporting issues.

---

## Opening a Terminal at the Repository

Use **Explore → Open terminal at repo** in the main toolbar to open a terminal session rooted at the repository folder.

- **macOS** — opens the configured terminal app (default: Terminal.app). You can change this in **Settings → Tools → Terminal application** (e.g. to iTerm2 or Warp).
- **Windows** — tries Windows Terminal (`wt`) first, then Git Bash, then falls back to Command Prompt.
- **Linux** — uses the configured terminal executable (e.g. `gnome-terminal`, `konsole`, `xterm`).

The terminal opens directly at the repository root, so you can run git commands, build scripts, or any other CLI tools without navigating there manually.

> **Tip:** This is separate from the Console window — the Console shows GitEmUp's own internal IPC log, while the Terminal button opens a real interactive shell.

---

## Opening the Repository in the OS File Manager

Use **Explore → Open in file explorer** in the main toolbar to open the repository root in your operating system's file manager:

- **macOS** — Finder
- **Windows** — File Explorer
- **Linux** — default file manager (Nautilus, Dolphin, Thunar, etc.)

This is useful for quickly accessing files outside of the git tree (build artifacts, IDE project files, etc.) or for drag-and-drop file operations.
