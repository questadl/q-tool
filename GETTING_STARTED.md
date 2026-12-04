# q tool v48 — Quick start

## 1. Create a team
Open **Create team** at the top left and select **Add new team**. Enter the team name and the six active players’ Statlocker profile URLs or Steam account IDs, one per line. Click **Save & find history**.

![Create team — example roster](assets/help/create-team.png)

## 2. Import the team's history
In **Reports → Find team history**, choose **All matches** or **Customs only**. Blank dates mean all available history. Click **Scan & preview**, then confirm. By default, all six saved players must be on the same side. Choose Partial matches (4/6 minimum) to discover verified four- or five-player overlaps with actual fills; customs are recommended. Saved teammates on opposing sides are excluded. Historical availability depends on the data provider.

![Find team history](assets/help/find-history.png)

## 3. Review games and keep data current
In **Reports**, double-click a game to open **Team Analytics → Match detail**. The side selector lets you inspect either roster. Use **All games** to return to the team dashboard. Right-click a report to edit notes, open Statlocker or refresh stats. Use date, result, status and side filters or click a column header to sort.

![Reports](assets/help/reports.png)

![Match detail](assets/help/match-detail.png)

- **Refresh history** repeats the last history search for the active team, including refreshing existing matches.
- **Manual match import → Save + fetch** accepts match IDs and URLs. Resubmitting a match updates that same record on success. Failed refreshes retain prior stats.
- **More** contains retry, JSON import, notes/link and remove actions. Removal hides the game for that profile; it does not delete the canonical match data.

## 4. Manage several teams
Use the top-left dropdown → **Add new team** to add another roster, or select a saved team. Reports, Team Analytics, Draft History, draft statistics and hero pools follow the selected team. A match is stored once even when both teams are coached in this app; canonical match notes and scouting player notes are shared. Older unmatched drafts are retained in the original default profile where possible. Review the names on older drafts before using draft analytics.

## 5. Scout opponents
Search a full Statlocker team name, paste player profile links/IDs, or use **Scout match link** to choose a match side. Scout is independent of the active team. Fetches add or refresh profiles on the same board. Team searches, match sides and multiple IDs appear together after loading. Use Reset Scout in the report header before starting an unrelated opponent. **Share PNG** exports the board. Scout win rates use ranked and private-lobby data within the automatically resolved current ranked season (Deadlock API season intervals), while displayed ranks are Valve rank from the last reported ranked match, not Statlocker PP.

![Scout](assets/help/scout.png)

## 6. Use Team Analytics
Filter by game, hero and dates; click **Apply filters**. **Player averages** gives a summary, **All stats** provides detailed comparisons, and **Charts → Add data** creates custom charts. Choose a metric and chart type, remove with ×, and hover a donut segment or legend to inspect its name, count and share. **Export XLSX** exports a workbook. Missing statistics are not zero.

## 7. Draft review and live draft
Bulk match import is enough for final hero picks, win rates and player performance. For exact pick order and bans, save the original draft as soon as it finishes.

For exact drafts:
1. Finish the draft on the Statlocker draft page.
2. Click Export JSON there and save the downloaded file. Do this as soon as the draft ends. The match history or match summary page does not have this export.
3. In q tool, select your team, then open Draft → History. Click New, then Import JSON and select the downloaded file.
4. Under Details, enter the actual draft date (YYYY-MM-DD), opponent and both team names. Make sure the names match the sides shown in the draft; use your saved team name for your own side.
5. Click Save draft. After the match, import its match link in Reports → Save + fetch. Reopen the saved draft and select Link game or enter its exact Match ID / URL under Details, then click Save draft again. Explicit match metadata in JSON can prefill the link. Click View draft in Reports or double-click a match within Scrim blocks to reopen it. A draft-room code alone is not a match ID.

Search or expand date folders; type annotations beside picks or bans. PNG exports include the date and annotations.

![Draft History](assets/help/draft-history.png)

In **Draft Tool**, use **Edit** to set each player's hero pool. **Select / drag** selects a hero and highlights eligible players. Drag to a player card or slot to assign. **Details** shows assignment consequences. **Our pick** reserves without assigning (gold dot); click again to release an unassigned pick. **Their pick** (blue X) and **Ban** (red X) toggle availability. Green check means assigned; numbers indicate eligible players. Click × on an assigned player to remove that pick and restore eligible heroes. Undo reverses actions; Reset clears live picks/bans, not pools.

## 8. Understand draft statistics
- **Pick rate**: games with a hero / eligible games. **Win rate**: wins / known results with the hero.
- **Ban rate**, presence and average pick position use complete recorded drafts, not composition-only matches.
- **Draft → Draft Analytics → Hero overview** shows frequency and performance. **Pick / ban results** lets you choose side, actor, action and order. Pick-order and ban outcomes require linked complete drafts and known results; unordered picks can use verified final lineups.
- **Win rate vs team average (pp)**: conditional win rate minus eligible baseline, in percentage points (75% − 60% = +15 pp). Association is not causation.
- **Pick / ban distribution**: share of action events, not share of games (2 out of 18 actions = 11.1%). Use **?** for graph definitions.

## 9. Help and shortcuts
Press **F1** or click **? Help** in the sidebar. Search questions (try “missing matches”, “pick rate” or “bans”) and open full-size screenshots. The Help Center explains what each feature is useful for, shows examples, and includes troubleshooting. See HELP_FAQ.md for the same answers outside the app. Ctrl+A selects editable text; Ctrl+mouse wheel zooms, Ctrl+0 resets. Drag the sidebar/history dividers to resize.

## Installation and data
Linux: install `python python-requests python-beautifulsoup4 python-pillow tk unzip` with your package manager. Close the app, extract `questa-tool-Linux-Update-v48.zip` over the existing `Deadlock-Draft-Scout` folder, and run `./launch.sh`. If needed, `./setup-browser.sh` installs Chromium for the fallback browser search.

Windows: download `q-tool-Setup-v48.exe` from the release and run it after closing q tool. Python and Chromium are bundled. The Windows installer is unsigned.

Saved data is outside the app folder: Linux `~/.local/share/deadlock-draft-scout/scout.sqlite3`; Windows `%LOCALAPPDATA%\questa-tool\scout.sqlite3`. Close the app before backing up the database. Updates preserve it. v36 adds a team-to-match association table and migrates existing global player pools into team-specific settings; a copy of the previous pool map is kept in settings.

Patch announcements: choose Got it for this version, or Don't remind me for all future automatic announcements. Help → What’s new remains available. Multi-match imports show a focused progress screen until completion; do not close the app while importing unless necessary.

Branding update: on Linux run ./install-desktop.sh to refresh the installed icon. On Windows rerun the current installer to refresh shortcuts. If a pinned taskbar icon is cached, unpin and pin the refreshed shortcut. The database location is unchanged.

## What's new in v45

- **Reports → Scrim blocks:** group saved matches, add notes, and review that group in Team Analytics. Clear analytics filters to return to all games.
- **Team Analytics → More → Analytics presets:** save current date, hero, match, player and chart filters for this team.
- **Scout → Prepare opponent:** generate a local text report from the currently scouted top heroes and active team pools; edit or export the report.
- **Draft Tool:** each completed action saves automatically; Undo / Redo or Ctrl+Z / Ctrl+Y (Ctrl+Shift+Z also redoes). Hover over a hero to see why it is available or unavailable. Keyboard shortcuts do not intercept entry and text editing.
- **Help → Recovery & diagnostics:** create a verified local database backup or copy sanitized diagnostic events. Import cancellation stops after the current request or match; completed saves remain intact.
- **Check for updates:** if GitHub supplies an exact platform asset and SHA-256 digest, you can download and verify it before confirming installation. Otherwise use the release page. Linux requires a writable application directory and filesystem support for atomic directory exchange; the old app remains in a sibling `.q-tool-rollback-*` folder. Windows uses the normal installer UI. No silent installation.

## v46 documentation update

The expanded changelog opens on first launch unless muted. Reopen it any time with Help → What’s new. For the new coaching workflows, see the expanded Help Center topic Coaching workflows & recovery.

## v47 trials and session management

Use the shared **Full roster only / Partial matches** selector in Reports, Team Analytics or Draft Analytics. Partial matches includes verified 4/6 or 5/6 games and actual fill players automatically. Hover over the gold ? for an explanation. Use the Role column or sort menu for comparisons; use the page arrows to view additional players. Reports → Create scrim block opens the dedicated Scrim blocks tab. Add name, opponent, date, notes and matches; search/sort blocks or matches, then save and review. Draft Tool → Refresh player names retries name lookup independently of Scout.

**Copy match IDs:** in either Reports tab, Ctrl-click or Shift-click multiple rows, then Ctrl+C or Copy match IDs. One ID per line. Scrim Blocks retains selections across searches.

## Match retrieval and error reports

**My matches are discovered but not loaded.** In Reports choose the relevant roster scope, then More → Retry unloaded games. v48 reads full metadata directly instead of requiring the Statlocker webpage. If the API does not have full valid metadata, the match stays pending and existing saved data is not replaced.

**How do I send an error log?** When a match import fails, click Save error log, choose a location, and review the text file. Match IDs are omitted unless you explicitly enable them; include them only if you are comfortable sharing the match identifiers. Use Private feedback to open the feedback form and paste the relevant text or share the file privately with support. Help → Recovery & diagnostics can also save the diagnostic summary, and reopen the last import error report during the current session. Nothing is automatically uploaded.
