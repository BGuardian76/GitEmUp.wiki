# Tech Stack

GitEmUp is built with a two-process architecture: a **Rust backend** that handles all Git operations and system calls, and a **React frontend** that renders the UI inside a native webview.

## Architecture Overview

```
┌─────────────────────────────────────┐
│         React Frontend (UI)         │
│  React 19 · TypeScript · Vite       │
│  Tailwind CSS · Allotment · marked  │
└────────────────┬────────────────────┘
                 │  Tauri IPC (invoke / commands)
┌────────────────▼────────────────────┐
│         Rust Backend                │
│  Tauri 2 · git2 / libgit2          │
│  aes_gcm · regex · zip · serde     │
└─────────────────────────────────────┘
```

## Frontend

| Library | Version | Purpose |
|---|---|---|
| React | 19 | UI component framework |
| TypeScript | 5 | Type-safe JavaScript |
| Vite | 6 | Build tool & dev server |
| Tailwind CSS | 4 | Utility CSS classes |
| Allotment | latest | Resizable split panes |
| lucide-react | latest | Icon set |
| marked | 18 | Markdown → HTML renderer |
| Zustand | latest | Global state management |
| TanStack Query | latest | Server state, caching, and mutations |

## Backend (Rust)

| Crate | Purpose |
|---|---|
| `tauri` 2 | Native webview host, IPC bridge, window management |
| `git2` 0.20 | Bindings to libgit2 for all core Git operations |
| `serde` / `serde_json` | Serialization between Rust and TypeScript |
| `aes_gcm` | AES-256-GCM encryption for stored credentials |
| `getrandom` | Cryptographically secure random number generation |
| `regex` 1 | Regular expression engine for content search |
| `zip` 2 | ZIP archive creation for export |
| `sysinfo` | Process memory usage reporting |
| `tokio` 1 | Async runtime (used by Tauri internals, and to run network/long-running commands off the main thread) |
| `ureq` 2 | Blocking HTTP client for the Pull Requests REST APIs (GitHub, GitLab, Bitbucket, Azure DevOps) |

## Git Operations

Most Git operations are performed through `git2` (libgit2). A small set of operations that libgit2 does not expose are delegated to the system `git` binary via `std::process::Command`:

| Operation | Reason for external call |
|---|---|
| File history with renames (`--follow`) | Not supported in libgit2 |
| Conflict resolution (`--ours` / `--theirs`) | Not exposed in libgit2's index API |
| `git gc`, `git fsck`, `git clean` | No libgit2 bindings |

These external calls use a timeout (default 30 seconds, configurable in **Settings → Tools**), suppress the console window on Windows (`CREATE_NO_WINDOW`), and use the git executable path configured there too.

## Responsiveness

Any command that can genuinely take a while — network operations (fetch, pull, push, tag push, PR API calls), `git gc`/`fsck`/`clean`, full-repo content search, the working-directory status scan, working-tree operations whose cost scales with repo size (branch/commit checkout, merge, reset, aborting a merge, the full commit-graph walk), the File Explorer's file-tree/file-history scans, and diff computation (commit diffs, file diffs, stash diffs) — runs as an `async` Tauri command that hands its actual work to a background thread (`tauri::async_runtime::spawn_blocking`) rather than running on the same thread that pumps window event loops. This keeps the UI (including the background-activity bar described in **[Tips & Shortcuts](Tips-and-Shortcuts#background-activity-indicator)**) responsive while those operations are in progress, instead of freezing until they finish — and it's not just the window that triggered the command: since GitEmUp's backend is one process shared by every open window, a blocking command in *any* window (confirmed with the File Explorer) freezes the *entire application*, main window included, until it returns.

## IPC Bridge

The frontend calls Rust functions using Tauri's `invoke` API:

```typescript
// Frontend (TypeScript)
const result = await invoke<FileDiff>('get_file_diff_cmd', { path, staged });
```

```rust
// Backend (Rust)
#[tauri::command]
pub fn get_file_diff_cmd(state: State<'_, AppState>, path: String, staged: bool)
  -> Result<FileDiff, String> { ... }
```

All commands are registered in `src-tauri/src/lib.rs` via `tauri::generate_handler!`. Data crosses the bridge as JSON, serialized by `serde`.

## State Management

The frontend uses [Zustand](https://github.com/pmndrs/zustand) for global state (`repoStore` holds the current repo path, branch, and HEAD OID). [TanStack Query](https://tanstack.com/query) manages server state — queries for commits, branches, status, and settings are cached and invalidated after mutations.

## Settings Persistence

User settings are stored in the Tauri app config directory:

- **macOS**: `~/Library/Application Support/com.gitemup.app/`
- **Windows**: `%APPDATA%\com.gitemup.app\`
- **Linux**: `~/.config/com.gitemup.app/`

`settings.json` holds git identity, general preferences (limits, appearance, workflow), and per-repo options. Credentials are AES-256-GCM encrypted in `gitemup_passwords.dat`.

## Window System

Each secondary view (Diff Viewer, File Explorer, Content Search, Graph Viewer, Branch History, Undo & Recovery, File Compare, .gitignore Manager) runs in its own native webview window. Windows are created and focused via `openOrFocusWindow()` in `src/lib/windows.ts`, which uses Tauri's `WebviewWindow` API. The active window is identified by a `label` string; `App.tsx` routes each label to the appropriate React component.
