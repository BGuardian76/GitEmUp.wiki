# .gitignore Manager

The **.gitignore Manager** lets you view and edit your repository's ignore rules without leaving GitEmUp. Open it via **Repository → Manage .gitignore** in the main toolbar.

---

## Two Ignore Files

The manager shows two tabs:

| Tab | File | Scope |
|---|---|---|
| **.gitignore** | `<repo-root>/.gitignore` | Tracked by git — shared with your team |
| **Exclude** | `.git/info/exclude` | Local only — never committed, not visible to others |

Use `.gitignore` for patterns that should apply to everyone who works on the project. Use **Exclude** for personal patterns (e.g. your editor's workspace files) that you don't want to commit.

---

## Editor

The editor panel shows the full content of the selected file. Rules follow standard `.gitignore` syntax:

```
# Comments start with #
*.log           # ignore all .log files
build/          # ignore the build directory
!important.log  # exception — do NOT ignore this file
```

Edit directly and click **Save** to write the changes to disk.

---

## Templates

Click **Insert template** to pick from a list of bundled templates (one per common language or tool). Selecting a template appends its rules to the editor.

Available templates include patterns for: Node.js, Python, Rust, Java, Go, C/C++, macOS, Windows, Linux, JetBrains IDEs, Visual Studio Code, Xcode, Android, Unity, and more.

---

## Quick-Add from Changes Panel

Right-click any **untracked file** in the Changes panel → **Add to .gitignore**. This appends a rule for that exact path to the root `.gitignore` and refreshes the working tree status.

---

## How .gitignore Rules Work

- Patterns are matched relative to the location of the `.gitignore` file.
- A trailing `/` matches directories only.
- A leading `!` negates a pattern (un-ignores something that was previously ignored).
- `**` matches any number of path segments (e.g. `**/node_modules`).
- Already-tracked files are **not** automatically untracked when you add them to `.gitignore`. To stop tracking a file that is already committed, use the terminal: `git rm --cached <file>`.
