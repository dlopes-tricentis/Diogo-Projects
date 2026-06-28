# Journey Analysis — Tosca Cloud Dogfooding (Diogo Lopes)

Flow steps taken from the FigJam blue post-its, in order. Friction is mapped to Confluence UX issue repository row numbers (page 3482616010).

| # | Flow step (blue post-it) | Friction? | Confluence issue IDs | Friction summary |
| --- | --- | --- | --- | --- |
| 1 | VM set up | Yes | 1, 2 | (1) Corrupted file blocked VM startup, no guidance; (2) "Install tools" gave no response, manual trigger needed. |
| 2 | Tosca Cloud > Log in | No | — | No issues reported. |
| 3 | Tosca Cloud > Home — Created private workspace "Test Diogo" | Yes | 3 | (3) Creator not auto-added to own workspace; time lost hunting, manual self-add required. |
| 4 | Tosca Cloud > Settings > Workspaces — Added myself to private workspace | No | — | No issues reported (this is the manual fix for #3). |
| 5 | Tosca Cloud > Inventory > Create Module — Start Scan | Yes | 4 | (4) Scan fails to blank page, task blocked. |
| 6 | Reinstalled Launcher | Yes | 5, 6, 7 | (5) Installed Launcher failed silently; (6) extreme slowness; (7) no guidance on module structure. |
| 7 | Tosca Cloud > Inventory > Module editor — Start Scan | Yes | 8, 9 | (8) Scans extremely slow; (9) browser extension not bundled, prompted mid-scan. |
| 8 | Tosca Cloud > Inventory > Module editor — Re-scanning | Yes | 8, 10, 11 | (8) Extreme slowness again; (10) hidden controls, used Xscan filter slider; (11) repeat Launcher dialog. |
| 9 | Tosca Cloud > Inventory > Module editor — Module editing | Yes | 12, 13, 14 | (12) Hard to add data-test id attributes; (13) no undo; (14) module defaults not auto-added. |
| 10 | Tosca Cloud > Inventory > Test case editor — Create new Module | Yes | 16, 17 | (17) "Create new module" only on non-default tab; (16) no option to name module before scan. |
| 11 | Tosca Cloud > Inventory > Test case editor — Test case editing | Yes | 18, 19, 20 | (18) "Run" CTA doesn't show partial selection scope; (19) same-window run very slow; (20) validation values not auto-added. |
| 12 | Tosca Cloud > Runs > Test runs page — Cancelling test case run | Yes | 21, 22 | (21) Extremely slow cancel on failures; (22) redundant "Stop immediately" checkbox. |
| 13 | Tosca Cloud > Inventory > Module editor — Saving scan | Yes | 15, 16 | (15) Easy to miss save name/location; (16) no option to name module before scan. |
| 14 | Tosca Cloud > Inventory > Test case editor — Test case editing (second pass) | Yes | 23, 24, 25 | (23) Standard objects vs user assets unclear; (24) standard modules in user-assets search; (25) no visible "create new test case" in builder. |
| 15 | Tosca Cloud > Runs > Playlist editor — Adding tests to playlist | Yes | 26 | (26) Only drag-and-drop, no "+" affordance. |
| 16 | Tosca Cloud > Runs > Playlist editor — Saving | Yes | 27, 28 | (27) No loading state on save; (28) no autosave. |
| 17 | Tosca Cloud > Runs > Playlist editor — Running playlist | Yes | 29, 30 | (29) "Test run" label confusing; (30) partial selection runs all test cases. |

Note: #16 legitimately appears in both step 10 and step 13 (its Confluence Feature spans Test case editor / Module editor). #15 appears only in step 13. All cross-references verified against Confluence page 3482616010.

## Highest severity concentration

- **Step 5 — Create Module / Start Scan (CRITICAL):** Issue #4 — the only Critical in the repository.
- **Step 6 — Reinstalled Launcher:** Three Majors (#5, #6, #7).
- **Step 7 — Module editor Start Scan:** Two Majors (#8, #9).
- **Step 8 — Module editor Re-scanning:** Three Majors (#8, #10, #11).
- **Step 9 — Module editing:** Two Majors (#12, #13) plus Minor #14.
- **Step 14 — Test case editing (second pass):** Major #23 plus Minors #24, #25.
- **Step 17 — Running playlist:** Two Majors (#29, #30).

The deepest pain band is the **Build / Module editor cluster (steps 5–9)**, anchored by the only Critical and a dense run of Major slowness/Launcher issues.
