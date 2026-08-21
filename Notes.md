# Notes

**Notes** is a private, per-repository markdown notepad — a place for TODOs, review checklists, or context about a repo that doesn't belong in a commit message or a README.

---

## Opening Notes

Click the **Notes** tab in the center panel, alongside Changes, History, and Stats. Each repository has its own independent notes — switching repos switches which notes you see.

## Write vs. Preview

A toggle at the top switches between two modes:

- **Write** — a plain-text markdown editor, with a formatting toolbar (Bold, Italic, Strikethrough, Heading, Quote, Code, Link, Bulleted list, Numbered list, Checklist, Table, Horizontal rule) that applies to your current selection or inserts at the cursor.
- **Preview** — the rendered markdown, including GitHub-style task lists.

The first time you open a repository's notes, GitEmUp picks the starting mode for you: **Preview** if there's already content, **Write** if the notes are empty. After that first load, your own mode switches are remembered for the rest of the session — GitEmUp won't flip it back on you.

## Checklists

Write a task list the usual GFM way:

```
- [ ] Review the migration script
- [x] Update the changelog
```

In **Preview**, click a checkbox directly to toggle it — GitEmUp updates the underlying markdown for you, so there's no need to switch to Write mode just to check something off.

## Saving

Notes autosave about a second after you stop typing. A status line in the header shows **Saving…** while a save is in flight, then **Saved {date}** once it lands — there's no separate Save button, and nothing is lost if you close the tab or switch repos mid-edit.

## Where Notes Are Stored

Notes are **not** stored inside the repository and are **not** tracked by git — they live in GitEmUp's own app data directory, keyed to the repository, alongside the [Stats](Stats) cache. That means:

- Notes never show up as an untracked file in the Changes tab, and are never pushed anywhere.
- They persist across GitEmUp restarts, and follow the repository even if you close and reopen it.
- If you delete the repository folder, its notes are not automatically deleted — clear them yourself if you no longer need them.
