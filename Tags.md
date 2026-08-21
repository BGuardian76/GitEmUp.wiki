# Tags

**Tags** are named pointers to specific commits. Unlike branches, they do not move when new commits are made — a tag always points to the exact commit it was created on. They are most commonly used to mark release points (e.g. `v1.0.0`, `v2.3.1`).

## Lightweight vs Annotated Tags

| Type | Description |
|---|---|
| **Lightweight** | A simple pointer to a commit — just a name and a SHA. No extra metadata. |
| **Annotated** | A full git object with a tagger name, email, date, and a message. Recommended for public releases. |

GitEmUp displays annotated tags with an **amber icon** in the Tags panel and in the commit graph. Lightweight tags use a grey icon.

---

## Tags Panel

The **Tags** panel is the second collapsible panel in the left sidebar (Branches, Tags, Stashes, Contributors, Tools). Click the **TAGS** header to collapse or expand it, and drag the divider below it to resize it against whichever other panels are also expanded. The header shows a count of how many tags exist in the repository.

### Search

A search box above the tag list filters by tag name as you type. Clear it with the **×** button to show all tags again.

### Tag List

Tags are listed sorted **newest first** (by tag date for annotated, by commit author date for lightweight). Each row shows:

| Column | Content |
|---|---|
| Checkbox | Select this tag for a bulk action (see [Multi-select & Bulk Delete](#multi-select--bulk-delete)) |
| Icon | 🏷 amber = annotated, grey = lightweight (replaced by a spinner while a push/delete-remote action on this tag is in progress) |
| Name | Tag name (monospace) |
| Push status | Only shown after using **Check Remote** — see [Push Status](#push-status) below |
| SHA | Short 7-character commit hash |
| Date | Relative time since the tag was created |

### Jumping to a Commit

Click any tag row (outside the checkbox) to switch to the **History** tab and scroll the commit graph to the tagged commit.

### Right-Click Menu

Right-click any tag in the panel for:

| Action | Description |
|---|---|
| **Jump to Commit** | Switch to History and scroll to this tag's commit |
| **View Tag Details** | Open a dialog showing the tag's type, target commit, tagger (annotated tags only), date, and full message — the message is rendered as markdown, with **Copy** (to clipboard) and **Download** (saves it as `<tag-name>.md`) buttons next to it |
| **Copy Tag Name** | Copy the tag name to the clipboard |
| **Push to `<remote>`** | Push this tag to a remote. If more than one remote is configured, this becomes a submenu listing each one |
| **Delete Tag** | Delete the tag locally (confirmation required, unless disabled in Settings) |
| **Delete Tag + Remote** | Delete locally and from a remote (confirmation required). Also a submenu when multiple remotes are configured |

> **Note:** "Delete Tag + Remote" deletes the ref on the remote. This cannot be undone without re-creating and re-pushing the tag.

---

## Push Status

Click the **refresh icon** (Check Remote) in the panel toolbar to query a remote for its current tags — this is an on-demand action, not automatic, since it's a network round trip. Once it completes, each tag row shows a small badge:

| Badge | Meaning |
|---|---|
| **Pushed** | The remote has this tag pointing at the same commit as your local copy |
| **Not pushed** | This tag doesn't exist on the remote yet |
| **Diverged** | The remote has a tag with this name, but pointing at a *different* commit — pushing again will be rejected until the remote tag is deleted first |

If more than one remote is configured, a dropdown next to the Check Remote button lets you choose which one to check against (and which one **Push All Tags** targets).

---

## Creating Tags

There are three ways to create a tag in GitEmUp:

### 1. Tags panel — `+ New` button

Click **+ New** in the **TAGS** panel header to open the Create Tag dialog:

1. Enter a **tag name** (required, e.g. `v1.2.0`). If a tag with that name already exists, a warning appears with an **overwrite** checkbox — check it to replace the existing tag, otherwise Create is disabled.
2. Optionally enter a **commit SHA** — leave blank to tag the current HEAD.
3. Optionally enter a **message** in the multi-line text box — if filled, an annotated tag is created (newlines are preserved, so full release notes paste in cleanly); if empty, a lightweight tag is created.
4. Click **Create Tag** (or **Overwrite Tag** when replacing an existing one).

### 2. Commit graph — right-click → Create Tag Here…

Right-click any commit row in the History graph and choose **Create Tag Here…** to open the same dialog, pre-targeted at that specific commit (the commit field is locked instead of editable). See [Commit Graph](Commit-Graph) for full context menu details.

### 3. Changes tab — tag field

When preparing a commit in the **Changes** tab, there is a **Tags** field below the commit message. Enter colon-separated tag names (e.g. `v2.0.0:sprint-12`) to create lightweight tags pointing to the new commit immediately after it is committed. See [Staging & Commits](Staging-and-Commits#tagging-a-commit-on-creation) for details.

---

## Pushing Tags to a Remote

Tags are **not pushed automatically** when you push a branch. To share a tag with your team:

- Right-click a single tag in the Tags panel → **Push to `<remote>`**
- Or click **Push All Tags** in the panel toolbar to push every local tag to the selected remote in one action (equivalent to `git push --tags`)
- Or use the terminal: `git push origin <tagname>`

Pushing a tag that already exists on the remote pointing at the *same* commit is a harmless no-op. Pushing one that exists on the remote pointing at a *different* commit is rejected — delete the remote tag first (**Delete Tag + Remote**), then push again.

---

## Multi-select & Bulk Delete

Check the boxes next to multiple tags to select them. A **Delete Selected (N)** bar appears above the list — click it to delete all selected tags locally in one action (with a single confirmation and a single summary toast, rather than one per tag). This only deletes locally; use **Delete Tag + Remote** on individual tags if they also need removing from a remote.
