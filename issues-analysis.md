# Issues Analysis — Tosca Cloud UX Issue Repository

Source: Confluence page 3482616010 (30 issue rows).

## Count by severity

| Severity | Count |
| --- | --- |
| Critical | 1 |
| Major | 18 |
| Minor | 11 |

(1 + 18 + 11 = 30 ✓)

## Count by issue type (tag occurrences)

| Issue type | Count |
| --- | --- |
| Efficiency | 19 |
| Help & guidance | 8 |
| Error prevention | 8 |
| Feedback | 8 |
| Consistency | 7 |
| Language & clarity | 5 |
| Control & freedom | 3 |
| Visual noise | 0 |

## Count by feature

| Feature area | Count |
| --- | --- |
| Inventory > Module editor (incl. Xscan) | 9 |
| Inventory > Test case editor | 7 |
| Runs > Playlist editor | 5 |
| Inventory (Launcher) | 2 |
| Runs > Test runs | 2 |
| Environment setup (VM) [non-product] | 2 |
| Inventory > Test case editor / Module editor (straddles, #16) | 1 |
| Inventory > Create Module | 1 |
| Admin > Workspaces | 1 |

(Total = 30 ✓)

## Top 5 most-affected screens/components

| Screen / component | Count |
| --- | --- |
| Module editor (all variants, incl. Xscan) | 10 |
| Test case editor | 8 |
| Playlist editor | 5 |
| Launcher | 2 |
| Test runs page / Cancel dialog | 2 |

## Top 3 recurring patterns

**1. Pervasive performance / slowness**
Evidence: #6 (Launcher slowness), #8 (scans, both passes), #19 (same-window run), #21 (cancel on failures), #27 (save freeze, ~5s).
Reveals: Latency is the dominant friction across the entire Build→Run loop — consistent with Efficiency being the top tag (19 occurrences). (#4 — blank page on scan — is a hard launch failure, not latency, and is tracked separately as the sole Critical.)

**2. Broken Launcher & scan setup flow**
Evidence: #5 (installed Launcher fails silently), #9 (extension not bundled, prompts mid-scan), #11 (every re-scan re-prompts first-time dialog).
Reveals: Launcher onboarding doesn't recognise prior installs — a state-awareness failure that breaks flow on every scan.

**3. Missing safety nets & manual housekeeping**
Evidence: #13 (no undo), #14 (manual defaults), #20 (manual validation values), #28 (no autosave), #16 (auto-generated module names), #15 (save name/location easy to miss).
Reveals: Users carry the burden of preventing errors and remembering to save/name things. Standard reversibility and persistence affordances are absent.

## Field completeness check

- **URL / deep-link column:** The live table has no URL column at all. Recommend adding one so issues can be opened in-product directly.
- **Issue type / Severity:** All 30 rows fully populated — no TBDs.
- **Thin descriptions:** #6 is adequate but would benefit from concrete timings. #18 and #22 are opinion-style and could be sharpened into concrete recommendations.
- **FigJam friction not in repository:** [UNVERIFIED] "Had to force Chrome via parameter; Edge was default" (around the Test runs / cancel step) — flagged as a candidate new issue but not confirmable (FigJam fetch timed out during review). Recommend confirming before adding a Confluence row.
