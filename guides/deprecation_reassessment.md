# Deprecation Horizon Reassessment

Covers Monthly Workflow step 11.

## 11. Reassess the deprecation horizon

Backward-incompatible-change testing (step 10) covers only what the release under review actually breaks right now. Deprecations Home Assistant has announced but not yet enforced need a separate check, because a deprecation announced several months ago can turn into a removal in this month's release without appearing as new in this release's own notes.

There's no persisted, hand-maintained watchlist, and the default check doesn't depend on the owner supplying history from a prior review either — that won't reliably happen, so a mechanism that needs it isn't a default, it's a best case. Whatever is derivable straight from official release notes should come from official release notes, not from carried-forward memory of an earlier conversation.

**Every review, by default — self-contained, no prior context required:**

- Check the target release's own notes for deprecations it introduces or enforces — this is the same source material as step 10, so it adds no extra research burden.
- Scan the last few months of official release notes (not a full 12-month lookback — just enough to catch a deprecation that's aging toward enforcement) for anything HA announced with a stated or implied timeline that could land in this release. HA states deprecation timelines in the release notes that announce them, so this is normal release-note reading, not independent research.
- Confirm status for anything found this way: still pending, now enforced by this release, or abandoned by HA.

**If prior-review context happens to be available** (the owner mentions or pastes one, or a past-conversation search turns something up), use it as an extra cross-check against what the release-notes scan already found — a bonus that can surface something the short scan missed, not something the review is incomplete without. Don't ask the owner to go dig it up, and don't hold the review open waiting for it.

**Trigger a full lookback (roughly the trailing 12 months of release notes) when any of:**

- The owner explicitly requests it.
- On a quarterly cadence, as a scheduled deeper check even without a specific trigger — this catches anything that fell through the cracks of the lighter monthly scan.
- The target release's own notes explicitly reference removing something that was previously deprecated — a signal that the deprecation backlog for that area needs a fresh audit rather than trusting the running list.
- A major platform or runtime change is underway (same trigger condition as the full-sweep compatibility check in `guides/compatibility_and_applicability.md`).

Whatever is found, cite the official source and the version it was announced in and expected/confirmed to be enforced in — the official release notes are the only authority, whether the finding came from this month's scan, a full lookback, or a cross-check against prior context.

## Standards for this stage

- The default check must stand on its own from official release notes; treat prior-review context as optional enrichment, never as something the review depends on having.
- Default to the target release plus a short recent-notes scan; reserve the full lookback for the trigger conditions above rather than running it every time.
- If prior context is used, re-verify it against the current official source rather than trusting the summary — a prior finding is a pointer to re-check, not a settled fact.
- Treat a deprecation surfaced this review the same as any other backward-incompatible-change claim: cite the source, use exact dates and versions.
