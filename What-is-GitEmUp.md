# What is GitEmUp?

GitEmUp is a **fast, lightweight, cross-platform GUI client for Git** built as a native desktop application. It is designed for developers who want a visual interface for Git without sacrificing speed or adding heavy runtime dependencies.

## Goals

- **Native performance** — the backend runs as a compiled Rust binary (via Tauri), not inside a Node.js or Electron runtime.
- **Cross-platform** — runs on macOS, Windows, and Linux with a single codebase.
- **Keyboard + mouse friendly** — designed for daily professional use with minimal friction.
- **Configurable** — limits, paths, appearance, and workflow preferences are adjustable in Settings.

## Platform Support

| Platform | Status |
|---|---|
| macOS (Apple Silicon & Intel) | ✅ Supported |
| Windows 10/11 | ✅ Supported |
| Linux (GTK) | ✅ Supported |

## Key Capabilities

- Repository Hub with pinning, folders, and search across every repository you've opened, cloned, or initialized
- A command palette (Cmd/Ctrl+K) and a real global keyboard shortcut set (Cmd/Ctrl+Enter to commit, stage/unstage all, fetch/pull/push, tab switching, and more — press `?` for the full cheat sheet)
- Visual commit graph with color-coded branches
- Repository stats: activity trends, contributors, file/commit-type breakdowns, an activity heatmap, and branch/release health
- Contributors panel: browse everyone who has committed, jump to their latest commit, assign colors, and open a per-person history window or details card (bus factor, activity heatmap)
- Notes tab: a private, autosaving markdown notepad per repository, with interactive checklists
- Branch management (create, merge, rebase, cherry-pick, rename, delete, fast-forward), including a guided **Assist wizard** that explains what each option will do before you commit to it
- Detached HEAD detection with guided recovery dialog
- Staging area with syntax-highlighted, side-by-side diff viewer
- Multiple saved git identities, selectable per repository
- File explorer with per-file history and version compare
- Content search across all tracked files (with regex support, per-branch)
- Remote operations: fetch, pull, push, backed by reusable, named credential profiles assignable to any number of repositories
- Pull requests: list, create, merge, and comment, with background watching and toolbar notifications for new activity, plus a one-click "Open in provider" button for the repository's hosting website
- Conflict resolution with three interchangeable modes (raw markers, per-section, three-way merge), a conflict minimap, and rebase support
- Export commits, files, or branch comparisons as patch files
- .gitignore manager (root `.gitignore` and `.git/info/exclude`, with bundled templates)
- Git maintenance tools (gc, fsck, clean)
- Export repository as ZIP
- Initialize a new repository from any folder
- Inline Markdown preview and rendering (Notes, PR descriptions/comments, tag messages)
- Full IPC command console log

## Git Operations

GitEmUp primarily uses [libgit2](https://libgit2.org/) (via the Rust `git2` crate) for Git operations. A small number of operations that libgit2 does not support — file history with rename tracking (`--follow`), conflict resolution (`--ours` / `--theirs`), and maintenance tools (gc, fsck, clean) — call the system `git` binary directly. The git executable path is configurable in **Settings → Tools**.

## Open Source

GitEmUp is an open source project. Contributions, bug reports, and feature requests are welcome via the project repository.
