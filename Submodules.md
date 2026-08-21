# Submodules

A **submodule** embeds another Git repository inside this one at a fixed path, pinned to one specific commit — the parent tracks *which commit* the submodule should be at, not a live copy of its history. GitEmUp surfaces submodules the same two ways it surfaces worktrees: a **Submodules** panel in the left sidebar for everyday status/init/update, and a separate **Submodules** window (Repository menu → **Submodules**) for fuller management.

---

## Submodules Panel

The **Submodules** panel is a collapsible section in the left sidebar, listing every submodule registered in `.gitmodules`. Each row shows the submodule's path and a status badge:

- **Not initialized** — registered in `.gitmodules`, but nothing has been cloned into its directory yet.
- **Up to date** — checked out at the exact commit the parent repo has recorded.
- **Out of date** — checked out, but at a different commit than the parent has recorded (either direction of drift).
- **Uncommitted changes** — the submodule itself has modified, staged, or untracked content.

Per-row actions: **Init**, **Sync**, **Update**, and **Remove** (via right-click in the panel, or a trash icon in the window — see below). **+ Add Submodule** in the panel/window header registers a new one.

---

## Init, Sync, and Update

- **Init** copies the submodule's URL from `.gitmodules` into the parent's local `.git/config`. It doesn't clone or check out anything by itself — a submodule stays "Not initialized" until an Update follows.
- **Update** initializes if needed, fetches, and checks the submodule out to the exact commit the parent has recorded, leaving it on a **detached HEAD** — the same state you'd land in opening the submodule directly (see below). This is real network I/O and uses the parent repository's assigned credential profile.
- **Sync** re-reads the submodule's URL from `.gitmodules` and rewrites it into `.git/config`, for when the submodule's remote URL has changed upstream.

---

## Adding a Submodule

**+ Add Submodule** opens a dialog for **URL** (the repository to clone), **Path** (where it lands inside the current repo — a short relative name, not a full filesystem path), and an optional **Branch**. Without a branch, it's checked out at the remote's default HEAD, same as Update; with one, the submodule is left tracking that branch instead of a detached HEAD — the one case an added submodule isn't detached. Like `git submodule add`, this only **stages** the new `.gitmodules` entry and the submodule itself — nothing is committed until you commit it yourself.

---

## Removing a Submodule

Right-click a row in the panel, or use the trash icon in the window, to remove a submodule entirely — this deletes its working tree, its own git storage, and unregisters it from `.gitmodules`. GitEmUp always asks for confirmation first, with a stronger warning if the submodule has uncommitted changes (which would otherwise be discarded). Like the removal itself, this is staged, not committed automatically.

---

## Submodules Window

Open it from the **Repository** menu → **Submodules**. It shows every submodule in a table (name, URL, status) with the same Init/Sync/Update/Remove actions as the panel, an **+ Add Submodule** button, plus click-through to **open a submodule as its own repository window**.

---

## Opening a Submodule Directly

An initialized submodule's directory has its own `.git` file (a redirect into the parent's `.git/modules/<name>` storage) and opens as a fully independent repository window, just like any other repo — via the Submodules window, the File Explorer, or "Open Folder" in the Repository Hub. It opens on a **detached HEAD**, since a submodule always checks out a specific recorded commit rather than a branch — that's expected, not an error.

A repository opened this way has no built-in indication that it's a submodule of another project; that relationship is only visible from the parent repo's Submodules panel or window.

---

## Submodules in Diffs and the File Explorer

A changed submodule reference shows in diffs as **"Subproject commit `A` → `B`"** rather than a binary-file placeholder. In the File Explorer, submodule rows get a distinct folder icon and are never shown as deleted while they're still tracked — clicking an uninitialized one offers to initialize it inline.
