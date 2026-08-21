# Stats

The **Stats** tab sits alongside **Changes** and **History** in the main window's center panel. It gives a repository-wide picture of activity — commit and line-change trends, contributors, file churn, commit conventions, release cadence, and branch health — without leaving the app.

Like Changes and History, Stats is **not computed until you open it**. The first time you click the tab, GitEmUp checks for a previously cached result on disk, keyed to the repository — if one exists, it's shown immediately (even after quitting and reopening GitEmUp) instead of recomputing. A callout at the top of the tab shows when the stats were generated.

If no cache exists yet — this repo's stats have never been generated — the walk does **not** start automatically. Instead the tab shows a notice explaining that generating stats can take a while depending on the repo's commit count, and asks you to click the **refresh icon** in the top-right (same one used by Changes/History) to kick it off. That same refresh icon is also how you recompute later, after new commits land, overwriting the cache — stats are never refreshed automatically.

You can also clear a repository's cached stats yourself from **Settings → Data**, one repo at a time or all at once — see [Settings → Data](Settings#data). Clearing puts that repo back into the same "not generated yet" state.

> Large repositories: the walk is capped at the 5,000 most recent commits across all branches, so a single refresh stays a background operation rather than a multi-minute scan. If a repository's history is longer than that, a notice at the top of the tab says so and all-time numbers reflect only the most recent 5,000 commits, not the entire history.

---

## Scope: all branches, not just the current one

Every number on this tab is aggregated across **all local and remote branches**, not just the checked-out branch's ancestry — the same convention the Repo Info dialog's contributor count already uses. A commit reachable from more than one branch is only counted once.

---

## All Time section

Numbers here cover the full (capped) history, regardless of the range selector below.

- **File types** — a GitHub-"Languages"-style bar: the proportion of tracked files at the current `HEAD` by extension, with a legend below (top 7 extensions plus an "Other" bucket for the rest). This is a snapshot of the current tree, not a time-series — it doesn't move when you change the range selector.
- **Commit types** — the same style of bar, built from parsing each commit's first message line against the [Conventional Commits](https://www.conventionalcommits.org/) prefix pattern (`feat:`, `fix:`, `chore(scope):`, etc.); anything that doesn't match falls into "other".
- **KPI tiles**:
  | Tile | Meaning |
  |---|---|
  | Commits | Total commits in the walked history |
  | Net lines | Total insertions minus deletions |
  | Contributors | Distinct author emails |
  | Files changed | Distinct files touched across history / files currently tracked at `HEAD`, with a red `+N` for files touched but since deleted or renamed away (this is why "changed" can exceed "total" — it includes files that no longer exist) |
  | Bus factor | The single largest contributor's share of all commits, as a percentage |
  | Merge ratio | Percentage of commits that are merges (2+ parents) |
  | Avg commit size | Average insertions+deletions per commit |
  | Streak (current / longest) | Longest run of consecutive days with at least one commit, and the run ending on the most recent commit day (labeled "ended `<date>`" if that streak has since lapsed) |
- **Commit activity (weekday × hour)** — a heatmap of when commits happen, bucketed by weekday and hour (UTC). Darker/more opaque cells mean more commits; hover any cell for the exact count.
- **Branches** — local/remote branch counts, plus a list of local branches (excluding the checked-out one) with no commits in the last 90 days.
- **Releases** — tag count, the most recent tag's date, and the average number of days between tags (only shown if the repository has at least one tag).

---

## In Selected Range section

A row of buttons — **1d / 7d / 15d / 30d / All** — filters the day-by-day view. Selecting a range recomputes, from the same cached data (no new network/disk work), a second set of KPI tiles scoped to just that window: Commits, Net lines, Contributors, Files changed. This lets you compare recent activity against the all-time picture above at a glance.

Below the range selector:

- **Commits per day** — a bar chart, one bar per calendar day. Days with zero commits inside a bounded range (1d/7d/15d/30d) are still shown as empty bars, so day-spacing on the axis reflects real elapsed time rather than compressing gaps between active days. **All** shows only days that actually had commits.
- **Lines added / removed per day** — insertions and deletions as two area series, sharing the same zero-filled day range as the chart above.
- **Commits by author (`<range>`)** — a horizontal bar chart of commits per author within the selected range, not an all-time total.
- **Top changed files (`<range>`)** — the files with the most changes within the selected range. Each row has a small clock-icon button that opens the same **View File History** window available elsewhere in the app (e.g. the Changes/File Explorer context menu), scoped to that file.

---

## Notes on the numbers

- Dates and the activity heatmap use UTC seconds directly (the same convention as commit timestamps elsewhere in GitEmUp) — they are not corrected to each author's local timezone.
- "Files changed" and "Top changed files" count a file once per commit that touches it, including adds, edits, and deletes — a rename is tracked as its new path only.
- "Bus factor" and "Streak" are always computed over the *full* history walk regardless of which range button is selected, since a single-digit-day slice wouldn't meaningfully answer "who dominates this repo" or "how long has activity been continuous."
