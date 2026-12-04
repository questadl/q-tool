# v48 — Match Import Recovery & Error Logs

## Fixed
- Full match retrieval now reads Deadlock API metadata directly. A changed, missing or JavaScript-rendered Statlocker summary no longer blocks otherwise valid match data. Statlocker links remain available for review.
- Numeric team mapping follows the documented metadata convention (Team 0 = Hidden King, Team 1 = Archmother). Validate match ID, 12 unique accounts, two complete sides and a valid winner. Trial overlap validation remains unchanged, including retries of discovered games.
- Verified match dates are recorded during discovery when available. Both Unix timestamps and ISO dates are accepted. Existing notes, drafts and saved matches are preserved.
- Reports and Scrim Blocks distinguish failed imports with Retry needed. Use Reports → More → Retry unloaded games; partial scope must be enabled for trial games.

## New: private support logs
- A failed history scan or full-match batch opens a themed dialog with Save error log and Private feedback. The text file includes app version, OS, time, failure stage, error class and HTTP status when present. Match IDs are optional and off by default; no account IDs, names, notes, raw metadata, paths or credentials are included. No automatic submission.
- Help → Recovery & diagnostics also offers Save diagnostic log and the last import error report from the current session.
- All v47 coaching workflows and updater functionality remain available.

## Update
Windows: use the standalone installer. Linux: extract the platform ZIP over the existing application after closing it, or use the confirmed in-app updater. Back up your database before manual replacement. Unsigned installer; live upstream availability varies.

---

# v47 — Trials & Coaching Workflow Update

## Trial rosters and fills
- Find history now optionally includes verified 4/6 and 5/6 games on the same side; both sides must have six unique players. A saved teammate on the opposite side disqualifies the game. Full-roster matching remains the default; enabling trials defaults the search to customs, with all match types available by explicit selection.
- Reports previews and filters identify full/partial rosters. A team-specific Full roster only / Partial matches selector controls inclusion across Reports, Team Analytics and linked Draft Analytics. Disabling partials retains saved records; explicitly imported matches can still be inspected.
- Partial matches automatically includes actual fill players in Team Analytics. Sort by roster role, name, games or win rate; exports and analytics presets respect the active scope.

## Coaching workflow
- Simplified roster selection with a themed help bubble; refresh only the visible analytics view, and paginate player cards and comparisons so large trial histories do not create all widgets at once.
- Scrim Blocks now has a spaced, sortable match table. Shift/Ctrl-select and Ctrl+C or Copy match IDs in both Reports tabs copies IDs one per line.
- Reports now includes a dedicated Scrim blocks tab, with session name, opponent, date, notes, searchable/sortable games and saved blocks. Selections survive search changes. Previous blocks remain available.
- Scout adds or refreshes individual profiles by account ID. Team searches, match sides and multi-profile imports fetch in batches and display the results together, including substitutes. Failed requests retain existing cards. Reset Scout in the report header clears the board and search fields (not saved notes).
- Saved player names are resolved independently in the background and cached. Draft Tool has a Refresh player names action; a numeric ID remains only where a name is unavailable.

- **Season-scoped scouting:** ranked and recorded custom games use the same automatically resolved current ranked-season window, sourced from Deadlock API game-client season intervals. No date override or all-time fallback. Older cards are refreshed on season rollover; failed refreshes remain labeled with their original scope.
- **Linked drafts:** save a completed Statlocker draft JSON with its exact match ID (or select Link game). Reports has a clickable, sortable Draft column, and linked drafts are available from every scrim block containing that match. Draft team orientation is checked against recorded lineups; draft-room codes are not treated as match IDs.

## Release and compatibility
- Updated Help, README, quick start and first-launch changelog. Existing backups, draft recovery, assignments, presets, themes, and confirmed updates remain in place.
- Live match coverage and names still depend on Statlocker. Trial matches are not automatically proof of scrims; use customs and date filters. Unlinked draft records remain separate from verified match results.
- Windows installer is unsigned; complete the native build and verify the installer before publishing.

# v46 — Release notes & coaching guide

A follow-up to the v45 coaching tools and client overhaul.

- **In-app changelog:** a full, scrollable walkthrough appears on first launch (unless muted); reopen it from Help → What’s new.
- **Help and FAQ:** practical instructions for scrim blocks, opponent preparation, presets, draft recovery, cancellation, backups and updates.
- **GitHub documentation:** expanded feature descriptions and clearer v45 release notes.

No change to saved team data, analytics formulas, or draft logic.

# v45 — Coaching Tools & Client Overhaul

A bigger update for the whole coaching workflow: prepare opponents, organize scrims, reuse analytics views and recover unfinished drafts.

## New coaching workflows

- **Scrim blocks:** Reports → Scrim blocks: group saved games into practice sessions, record opponent/date and session notes, then review the group in Team Analytics.
- **Opponent preparation:** Scout → Prepare opponent: turn a scouting report into editable prep notes with observed hero priorities, player comfort picks and coverage from your own hero pools. Copy or save it as text.
- **Analytics presets:** Team Analytics → More → Analytics presets: name and reuse filters, selected players, chart choices and scrim-block views for each team.

## Drafting feels better

- **Draft recovery and Undo / Redo:** Completed actions save automatically. Resume an unfinished draft, use Ctrl+Z to undo or Ctrl+Y / Ctrl+Shift+Z to redo.
- **Clearer availability:** Hover over heroes to see why they are unavailable. Removing an assignment restores eligible alternatives without clearing unrelated picks or bans.

## A more dependable client

- **Backups and diagnostics:** Verified daily local database backups (up to 14) and manual backups in Help → Recovery & diagnostics. Copy a local diagnostic summary only when you choose.
- **Safer imports:** Bounded network retries, clearer errors and cancellation. Completed matches stay saved; the current request or match may finish before cancellation.
- **Interface polish:** Charcoal-and-gold dialogs, remembered window size and zoom, and protection against conflicting app instances.

## Installation and updates

- **Windows installer:** The Windows EXE bundles Python and Chromium. No separate Python setup is required.
- **Verified in-app updates:** Check for updates in the sidebar. Compatible downloads are checked against GitHub SHA-256 metadata, then installed only after confirmation. Linux retains the previous app folder; Windows opens the installer.

Existing team data remains local. Windows installer is unsigned; install v45 manually once if coming from v43/v44. Live data depends on upstream services.

Discord: https://discord.gg/fFuA8xVBAQ · Private feedback: https://tally.so/r/Z96K5v

# v44 — Draft assignment fix

- Removing an assigned pick with × now releases the hero reservation and restores eligible hero choices immediately.
- Other picks, enemy picks, bans and saved hero pools stay intact. Undo still restores the previous draft state.

# v43 — Updates and feedback

- Check for new releases on startup or from the sidebar.
- Send private feedback through the Tally form.
- Clearer draft analytics labels, with saved chart selections retained.
- Keep the cat taskbar icon and text-only loading screen.
- Existing match data and draft logic are unchanged.

# v42 — Launch branding

- Use the supplied cat illustration for platform icons and the public project page only.
- Keep the in-app wordmark, bulk loading screen and exports text-only.
- Refresh demonstration screenshots. No changes to data storage or analytics.

# v41 — New logo and first public release candidate

- Applied the approved lips, fangs and heart mark in warm gold on transparent backgrounds across the app, exports and platform launcher icons.
- Refreshed the illustrated Help screenshots and coaching-focused public guide using synthetic demo data.
- Existing data paths, team profiles, import logic and draft calculations are unchanged.
- Public release packages include proprietary license and third-party notices. Native Windows validation remains outstanding.

# v40 — Clearer Help and onboarding instructions

- Shortened FAQ to practical questions and numbered recovery steps.
- Explained bulk match history versus exact drafts, including Statlocker Export JSON on the completed draft page and linking a saved draft to a loaded match.
- No changes to statistics, data storage, import behavior or live Draft Tool.

# v39 — Drag-first drafting and team selector

- Team dropdown uses an explicitly posted menu owned by its button. Saved teams and Add new team remain available; pencil retained.
- Select / drag is the default; no automatic inspection dialog or pick reservation. Drag onto player cards or assignment slots. Details offers eligible players and assignment consequences on demand.
- Full-width action buttons, compact draft status, clear small state markers; existing saved picks, pool availability, conflict checking and undo are preserved.
- Draft Analytics consolidates Hero overview and Pick / ban results in one location; underlying statistics, chart layouts and sample sizes unchanged.
- Help Center: plain-language questions and coaching examples, searchable troubleshooting, wider topic navigation and eight screenshot guides. Updated onboarding and quick start. Automatic updates deferred.

# v38 — q tool branding and focused bulk imports

- New q tool wordmark beside the existing icon, stronger warm charcoal/gold gradients on the brand, page header, buttons and notebook tabs. No changes to application data paths or live draft algorithms.
- Welcome popup: Not now dismisses the current version; Don't remind me persists across versions. Help → What’s new still opens it manually.
- Full-window, keyboard/mouse-grabbed progress screen only for batches of two or more matches/files. No animation or polling when idle. History discovery retains inline progress; individual match refreshes and Scout remain nonmodal. Match data is saved by ID and the report/analytics views refresh once the batch completes. Existing background tasks are not canceled.
- Automatic remote software distribution is not configured: no release host or signing infrastructure has been supplied. Install updates normally for now.

## v37 — Windows readiness and interface polish

- Team selector: alphabetical saved profiles, explicit Add new team, no empty placeholder entry, retained pencil in full and compact sidebar.
- Branded nonmodal loading card with subtle slide and rotating gold indicator; blurred icon artwork, no desktop capture or native acrylic dependency. History scan also shows inline progress.
- Fixed Scout incorrectly clearing active history/fetch busy flags.
- Windows installer preflight, startup log, DPI/work-area helpers, redirected Pictures handling, Windows offline check and updated shortcuts.
- No change to live Draft Tool logic or draft-stat methodology. Native Windows execution still requires local validation.

## v36 — Team workspaces and guided onboarding
- Create team directly from the empty team selector; save a name and six player links/IDs, then open Find team history in one guided flow. Add further teams through the same dropdown.
- Profile-scoped Reports, Team Analytics, Draft History and draft statistics; one canonical match row with per-team membership. Existing matches are linked, not copied. Match notes remain canonical/shared. Team-specific hero pools preserve the live draft algorithm; legacy global pools are retained in a backup setting.
- Reports prioritizes Find team history, Refresh history and Save + fetch. Less-used actions are in More or the match context menu; the permanent notes editor is no longer taking space.
- Double-clicking a report opens Team Analytics → Match detail, with a side selector and return-to-all-games control. No separate match viewer popup.
- Concise Help with six actual annotated client screenshots (synthetic example data), clickable full-size views and updated steps. One-time version-aware welcome.
- Larger screen-capped main window, roster editor, history search, help, match notes, coverage and player details; standard managed dialogs size to their requested contents. Tooltip/drag windows excluded.
- No changes to live draft availability algorithms or draft metric calculations. The app still needs live API and native Windows testing.

## v35 — Automatic team-history import, safe refresh and onboarding
- Search the six complete available player histories, intersect same-side match IDs, and verify exact six-player rosters using bulk metadata with individual fallback. Accept Team0/Team1 and numeric team encodings. All matches or customs only; optional dates, all time by default. Eight of eight user-supplied candidate matches were verified by the individual metadata diagnostic. Coverage is limited by the provider. Historical ban lists and pick order were missing for all eight.
- Reports: Save + fetch upserts by the unique match ID and refreshes existing stats on successful full retrieval. Preserve notes and draft annotations. Refresh team history previews new and existing matches, remembers date/mode per profile, and optionally updates already imported records. Failed retrieval keeps prior valid stats. Prevent overlapping match-fetch jobs.
- Draft Stats and Outcomes: separate composition-only and complete-draft samples. Filter data source. All eligible unordered pick outcomes include verified final compositions; ban and order-specific outcomes exclude missing draft records. Show coverage and sample sizes. Clearer Pick / ban distribution and WR vs team average (pp) labels with explanatory ? controls; migrate saved chart metric names.
- One-time version welcome, new-team roster-to-import workflow, searchable Help accessible from sidebar or F1. Roster editor accepts full profile links. No live Draft Tool changes.
- Verification: offline targeted calculations and GUI tests; live end-to-end import and native Windows execution remain unverified. Older Tk cleanup warnings remain.

## v34 — History browser, bulk onboarding and UX test build
- Date folders sorted by recorded draft date (newest or oldest), searchable opponent/hero/notes, expand/collapse, resizable saved-draft browser, compact preview controls.
- Inline per-action annotations on picks and bans; saved drafts auto-save annotations, while new drafts and metadata require Save. Export includes visible date and all annotation text.
- Reports → Find team history: query private normal matches in a date window using the six saved IDs; verify exact same-side rosters before offering new matches for import. Existing matches are left untouched. The live API response is not verified in the offline test environment. Ordered draft selections still require actual saved draft JSON; the match metadata is not treated as chronological draft data.
- Donut hover labels on Team Analytics, Draft Stats and Draft Outcomes, including legend rows; visible focus, clearer Scout input label, table scrollbars and pointer scrolling on scrollable canvases.
- Live Draft Tool methods and draft analytics calculations unchanged. Native Windows runtime not tested. UX smoke tests at 1160×770 and 900×650; existing Tk cleanup warnings remain.

## v33 — Draft analytics layout and data audit

- Draft Outcomes now lives only in Draft; Team Analytics no longer duplicates it.
- Draft Stats and Draft Outcomes use balanced responsive filter grids, themed search inputs, centered numeric columns, alternating table rows, a top statistics region and a lower independently scrollable chart grid. Hide filters/charts for compact windows.
- Add, remove, change, reset, and persist draft chart cards independently of Team Analytics. Bars use measured text geometry; rates use fixed percentage axes and deltas use signed zero-centered axes. Donuts use event counts and preserve the Other group.
- Added enemy-pick-conditioned team win rate, average own pick position, minimum sample filters and with/without comparisons; show denominators, including the without cohort size.
- Draft samples require standard six picks and three bans per team, with unique heroes. Incomplete or conflicting records are excluded. Duplicate draft links and match IDs are reconciled. Outcome slot filtering uses only games with an eligible action at that slot. Unknown winners are excluded from win-rate denominators; unlinked drafts cannot enter outcomes.
- Live Draft Tool and Draft History implementation, assignment logic, scouting and general chart grid are unchanged from v32.
- Methodology references: https://lolalytics.com/ ; https://gol.gg/teams/team-draft/2852/split-ALL/tournament-ALL/ ; https://drafter.lol/stats/draft-order . The app uses local Deadlock records, not League game data.
- Verification: 31 tests passed, 1 skipped across 32 tests; normal-size full application smoke test and draft panel geometry checks at 800, 1200 and 1600px. Existing Tkinter teardown/resource warnings remain. Actual saved user match database and Windows runtime were unavailable for testing.

## v32 — Live draft availability and custom analytics (2026-12-03)

- Scout accepts full Statlocker profile URLs and Steam IDs, and can scout either side of a match link.
- Draft picks can remain unassigned. Inspect any hero to see viable players, forced assignments and options lost by committing a player. Eligibility checks all reserved picks against the active roster, regardless of flex count.
- Separate own picks, enemy picks, bans, assignment and undo actions; draft state is saved per team profile.
- Draft Outcomes in Draft and Team Analytics: filter by side, opponent, hero, action, order and date; compare conditional win rates to the verified linked-match baseline in percentage points. Link drafts to matches manually or via unambiguous composition/date matching.
- Team Analytics Charts: add and close independent bar/donut cards, choose metrics per card, reset defaults; layout persists and all cards use the current analytics filters. Donuts display counts and percentages with complete hero usage totals.

## v31 — Draft intelligence and export repair (2026-12-03)

- Draft Stats: team-scoped picks, win rates, opponent bans, own bans and presence; date filters, sortable rates and sample counts. Picks and wins use loaded verified matches; bans and presence use separately saved complete drafts with the active team name.
- Ctrl+A is handled before default text widget bindings.
- Draft history and PNG artwork lookup improved; PNG uses charcoal/gold styling and the saved draft date beneath the team headings.

## v30 — Scout input and Reports usability

- Ctrl+A selects all text in editable fields. Scout starts with an empty account ID input.
- Reports has inclusive calendar range filtering, side and result filters, sortable headings and a reset button. Unknown dates are excluded when a date range is active.
- Statlocker team lookup is unchanged.

## v29 — Direct team directory lookup; Players, Subs and Stand-ins sections in Scout and PNG exports. Coaches excluded.

# questa tool — Changelog

## v28 — Automatic exact team search (2026-12-02)

- Search the complete team name directly from Scout; Chromium runs without a visible window.
- Match only the exact visible team name, verify core roster size, and use named roster data or profile links; ambiguous or incomplete results fail without importing players.
- Press Enter or click Search team on Statlocker. No team-card click required.
- Live Statlocker DOM and responses could not be tested in the build environment.

## v27 — Scout PNG theme parity (2026-12-02)

- **Share PNG now matches the client:** Warm charcoal panels, cream text, gold accents, gold rank badges and the custom questa tool icon replace the old blue-colored export.
- **Ranks and stats unchanged:** The export uses the exact existing Scout rows, including the Valve last-reported rank labels. This is a styling update; it does not recalculate ranks or use Statlocker PP.
- **Consistent win-rate coloring:** Client and PNG share the same green (60%+), neutral (45–59.9%) and red (below 45%) bands and palette values. Unknown win rates remain neutral.
- **Share-friendly layout:** For a six-player roster, the PNG uses six compact cards in a 3×2 landscape grid, with each player's four comfort picks, game counts, hero win rates and saved note. Cached Deadlock portraits are embedded when available; otherwise initials remain readable.
- **Cross-platform:** The same application code ships in a Linux update ZIP and a Windows Python installer ZIP. No local databases, roster profiles or saved scouting notes are bundled.

## v26 — Scout rank reliability (2026-12-01)

- **Valve badge provenance:** Scouting rank labels now explicitly refer to Valve's badge from the player's latest API-reported ranked match, **not** Statlocker Performance Points or an assumed live rank.
- **Correct missing-value handling:** Protected or absent batch responses say **Rank unavailable**; an explicit zero-ranked response says **Unranked / no recent report**. Failed rank requests say **Rank lookup unavailable** without blocking hero statistics.
- **Consistent badge parsing:** The rank API's final `badge` drives rank tier/division; discrepancies with `rank` or `subrank` are flagged rather than silently hidden. Rank tier names are sourced from the current assets endpoint.
- **Rank inspection:** Click a rank badge on a scouting player card to see its source, numeric badge, and latest reported ranked match ID when supplied by the API.
- No changes to saved team/match data, draft assignments, or the ranked + private-lobby hero statistics filter.

## v25 — Draft HUD with player assignments and drag-to-assign (2026-12-01)

- Replaced the old one-click global cross-out behavior with a six-slot **Current Draft Assignments** HUD above the hero catalog.
- **Drag a portrait onto a player slot** to assign that hero; click a hero and click a slot as a keyboard/mouse fallback. The text search box offers contextual hero suggestions, with a teammate selector and **Assign** button.
- **Shift + left-click** on a hero to ban or unban it. Ban entries remain visible with a red X. Heroes assigned to teammates show a separate green status and remain visible in player hero strips.
- Hero assignments and bans do not alter teammates' saved playable pools. Prevent duplicate assignments, unavailable characters, and picks outside the assigned teammate's saved comfort pool.
- Live remaining-choice and available-flex counts exclude banned and already-assigned heroes; no separate giant Flex Options panel.
- **×** on a slot clears that player's assignment. **Undo ban** restores the most recently banned hero. **Reset draft** clears both bans and assignments without deleting saved player pools.
- Assignments are stored separately for each named team profile. Older global cross-outs are preserved as unavailable/banned until you explicitly reset the draft.
- Improved narrow-window layout with responsive 2- or 3-column assignment slots, keeping the hero grid accessible.
- Linux update and fresh Windows Python-installer ZIPs from identical source. The Windows installer does not bundle user data or create a standalone EXE.

## v24 — Percentage-badge analytics and draft export reliability (2026-12-01)

- Full player stats no longer color entire rows. Values remain readable on charcoal surfaces; a small signed `+/- %` badge shows the change relative to that same player's all-hero mean. Green indicates favorable deviation and red unfavorable (negative deaths are green).
- Individual game and All Stats comparison cells also use neutral backgrounds and signed percent badges when a valid personal baseline exists. Unknown/zero references do not produce misleading percentage claims.
- Fixed text contrast and simplified the comparison cells while preserving pinned metric labels/player names and responsive widths.
- Draft PNG export waits for requested hero artwork on a background worker before rendering, rather than substituting initials just because the first image-download pass hasn't completed. Offline/unavailable images retain initials as a fallback.
- Verified staggered team columns, phase labels and numbering restarting at 01, opponent/date/notes, and dated `Pictures/draft export/YYYY-MM-DD/Team 1 vs Team 2 ...png` filenames.
- Updated both Linux and fresh Windows Python installer packages from the same source. No personal match databases or saved roster records are bundled.

## v23 — Cross-platform analytics polish (2026-12-01)

- **Team Analytics:** removed the oversized win-rate text at the top right. Team results remain accessible through player records, match history, and exports.
- **All stats and full match viewer:** fixed the separate frozen-header/metric-label scroll synchronization and made player columns expand to fill wider windows. The header no longer paints a long empty colored strip across unused space. Narrow windows can still scroll horizontally.
- **Full player analysis:** the one-page hero-filtered breakdown now uses conditional cell colors versus that **same player's all-hero average** from the current date/match scope. Green means better, red worse, neutral means within 5% or no baseline. For deaths, lower is treated as better.
- **Full individual matches:** the comparison view uses a saved player's own all-hero history as the reference when available. For players without a recorded personal baseline, the existing side-relative comparison remains; it is not labeled as an individual historical comparison.
- Removed redundant per-stat `4/4` coverage labels in the player detail; missing data still appears as unavailable, and the top of the view shows the selected game's sample size.
- Improved window-resize cleanup to avoid delayed comparison redraw after the window is closed.
- **Deliverables:** Linux update ZIP and fresh Windows Python installer ZIP from the same source. The Windows package is **not** a precompiled `.exe`; it installs locally with Python. The Linux build was tested; Windows runtime has not been tested on a Windows machine.
- Added this changelog and a separate new-user guide.

## v22 — Team editor and player detail cleanup

- The sidebar pencil opens **Edit team**, with both the current team's name and its Steam ID roster.
- Switch or create named team profiles from the same sidebar dropdown.
- Removed coach-exclusion controls. Edit the six saved player IDs instead of relying on a hidden coach filter.
- Replaced the oversized multi-tab player analysis with one hero-filterable statistics page.
- Introduced pinned player names and pinned metric labels in the stat comparison; v23 improves resizing and scroll synchronization.

## v21 — Analytics search and calendar

- Added typed match and hero search fields with clickable contextual suggestions.
- Added themed From / To date pickers.
- Removed player-name toggle chips and the redundant “Show only this player” action; kept the **⋯** player analysis menu.
- Changed Team Analytics' navigation glyph to a rising trend arrow, with white icons and gold active states.

## v20 — Team profiles, filtered analytics, clearer reports

- Named roster profiles allow coaching multiple teams without mixing player pools and side assignments.
- Filters for match, hero, and date; more comparison charts and hero-usage/player-stat pie charts.
- Reports now distinguish **Loaded** from **Unloaded**, with a sortable status and an explicit verified-result **Y/N** display.
- Added **Copy filtered snapshot** for team communications.

## v19 — Workflow cleanup

- Reduced the navigation to **Scout, Reports, Team Analytics, Draft**.
- Folded match-roster inspection into Reports, removed the legacy scout bookmark UI.
- Team-side selection now relies on matching saved Steam IDs; ambiguous matches remain unassigned rather than guessed.
- Unavailable metrics stay missing and entire all-blank stat rows are hidden.

## v18 — Draft pool tracking and Windows starter

- Crossed-out heroes remain visible in every affected player panel, dimmed with an X and numbered in draft order.
- **Undo last** restores one cross-out; Reset clears cross-outs without deleting saved player hero pools.
- Created a fresh-install Windows ZIP, desktop launcher, debug launcher, and Python dependency setup.

## Data, coverage and privacy notes

- Scouting hero win rates are requested for **ranked + private-lobby/custom games**, not unranked. API coverage can change.
- Full match stats are derived from the imported Deadlock match metadata; not every Statlocker-proprietary objective or lane metric is supplied. Missing values must not be interpreted as zero.
- The app automatically assigns a side only when at least two saved teammate Steam IDs appear together on one side and none on the other.
- Windows and Linux use separate local SQLite databases. **Neither release ZIP contains saved rosters, matches, notes, credentials, personal databases, or downloaded hero-art caches.** An example public draft JSON may be included for demonstration.
