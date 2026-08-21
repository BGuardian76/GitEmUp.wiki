# Contributors

The **Contributors** panel is the fourth collapsible panel in the left sidebar (Branches, Tags, Stashes, Contributors, Tools). It lists everyone who has ever committed to the repository — not just people with commits reachable from the current branch — and gives you a few ways to act on that: jump to their most recent commit, browse their commits in a dedicated window, assign them a color, or open a details card with a commit-activity heatmap and a rough bus-factor read.

---

## Grouping: by display name or by email

A person's git identity is really a `(name, email)` pair, and the same person can end up with more than one over time — a different machine's default email, a typo fixed later, a display name changed at some point. The Contributors panel has to decide how to merge those into one row, and it lets you choose:

- **By display name** (default) — commits are grouped by author name. Different emails under the same name merge into one row; this is usually what you want when one person just switched email addresses at some point.
- **By email address** — commits are grouped by author email instead. Two different display names sharing one email merge into one row instead; useful if someone has committed under more than one name but always the same address.

Switch modes via the **View ▾** button next to the search box. Whichever mode is active also changes what identity is passed to the Contributor History window and Details dialog opened from a row.

> **Different from the Stats tab's "Contributors" count**: the Stats tab (see [Stats](Stats)) always counts distinct **author emails**, matching its own bus-factor calculation. The number there won't necessarily match this panel's count if you're viewing "By display name" and someone in your history has committed under more than one email.

Each row shows the contributor's name (with their email's domain in italics alongside it, e.g. *rmonclus (gmail.com)*), their total commit count, and how long ago their most recent commit was.

---

## Jump to last commit

Click a contributor row to switch to the **History** tab and scroll/select their single most recent commit — the same jump behavior as clicking a branch tip in the Branches panel.

---

## Per-contributor color

Right-click a contributor → **Set Color…** opens a native color picker directly in the context menu (hex readout + reset-to-default button, the same widget used for branch colors) — no separate dialog needed. The chosen color is applied to that contributor's name wherever it appears as plain text — the History tab's Author column, and the name/count/date text in this panel's own row — never to the commit graph's dot or lane lines, which stay reserved for branch identity so the two color systems don't compete for the same pixels.

Colors are keyed by whichever field the current grouping mode uses (name or email), and persist across sessions.

---

## Contributor History window

Right-click a contributor → **View contributor history**, or use **Collaborate → Contributor History** in the main toolbar for an empty starting state (pick someone from the dropdown once it opens).

This opens a separate window with:

- A **contributor selector** at the top — same list as the panel, sorted by commit count.
- A **commit list** below it — the same row layout as the main History tab, minus the graph/lane column (there's no shared graph to draw lines against in this scoped view).
- Clicking a commit selects it and shows a **commit detail panel** underneath (stacked vertically), the same detail view used in the main History tab and the Branch History window — file list, diff, and a button to pop the diff out into its own window.

Each contributor gets their own window instance (so you can have more than one open side by side, or one open with a specific person while the toolbar's empty-state window stays available for picking someone else) — opening the same contributor's history twice just refocuses the existing window instead of duplicating it.

> This view is not paginated — it fetches up to 5,000 of that contributor's commits in one go, since even a very active contributor's total is normally far below that. On very large histories, a contributor with more commits than that will see only the most recent 5,000.

---

## Contributor Details dialog

Right-click a contributor → **View details** for a summary card, shown as a dialog in the main window (not a separate window):

- Name and email, with the person icon tinted by their custom color if one is set.
- **Last commit** — date, short SHA, and summary.
- **Commit count** and a **bus-factor badge** — this contributor's share of the *entire* repository's commits (`this contributor's commits ÷ total repo commits`), thresholded into **High reliance** (≥50%, red), **Moderate reliance** (≥20%, yellow), or **Low reliance** (below that, green). This is a per-person view of the same underlying idea as the Stats tab's single "Bus factor" number (which only reports the *largest* contributor's share) — here it's shown for whichever contributor you're looking at, not just the top one.
- **Commit activity** — a weekday × hour heatmap, identical in shape and convention to the Stats tab's own "Commit activity (weekday × hour)" card (see [Stats](Stats#all-time-section)): 7 rows (Mon–Sun) × 24 columns (hour, UTC, no local-timezone correction), opacity-coded by commit count. The difference is scope — this one only reflects the selected contributor's own commits, not the whole repository's.

---

## Popup menu behavior

Right-click menus and their submenus (used throughout GitEmUp, not just here) reposition themselves to stay fully on-screen — a menu opened near the bottom or right edge of the window grows upward/leftward instead of being clipped.
