# q tool — Help Center

Start with Getting started. Search for a question or term.

## Getting started

### What is q tool for?

Prepare for opponents, review your scrims and plan drafts without spreadsheets or collecting hundreds of links. Start with your team history; save exact drafts separately only if you want pick order and bans.

### 1. Create your team

1. Open the top-left team menu and choose Add new team.
2. Enter your team name and six unique player profile links or Steam IDs, one per line (not the coach).
3. Click Save & find history.

### 2. Import your games

1. In Reports, click Find team history.
2. Choose Customs only for scrims, or All matches. Enter a date range or leave both dates blank for all available games.
3. Click Scan & preview and confirm. Full-roster games require six players on one side; enable trial games for four or five.
4. Use Refresh history after your next scrim.

### Do I need to save every draft?

No. Bulk match import is enough for player stats, final hero picks and win rates. To analyze bans and pick order, use Export JSON on the completed Statlocker draft page. See Draft History for the exact steps. Missing draft data never counts as zero bans.

### What should I do before and after a scrim?

Before: Scout the opponent, then set up hero pools in Draft Tool. After: save the Statlocker draft JSON if you want exact draft data, refresh Reports and review Team Analytics. Double-click a game in Reports to open its detailed stats.

## Teams & rosters

### How do I add, switch or edit teams?

Open the top-left team menu → Add new team to add a roster. Select a saved team in that menu to switch its Reports, Team Analytics, Draft History, draft analytics and hero pools. Click the pencil to edit its name or roster. Scout is independent. A match is stored once even if two coached teams played each other; match notes are shared.

### Why did a game with a substitute not appear?

Choose Partial matches (4/6 minimum) in Find team history. Customs only is recommended. To add a specific game:
1. Copy its Statlocker match link.
2. Select the correct team, open Reports and paste the link into Manual match import.
3. Click Save + fetch. Check the assigned side and roster; games without a clear team match cannot contribute reliable team stats.

## Scout

### How do I find a team or a player?

See which heroes opponents play most and how they perform. Use the report to prepare target bans and discuss likely picks. A high win rate over two games is not as informative as one over many games.
1. Search the full opponent team name with Search team on Statlocker.
2. If it is not found, paste their Statlocker profile links or Steam IDs and click Fetch players. Players and subs are grouped when using team search.
3. For a match roster, click Scout match link, paste the URL, select a side and fetch. Share PNG exports the board.

### Why is a rank or win rate different from Statlocker?

Scout win rates use ranked and private-lobby matches within the same automatically resolved current season. The displayed rank is the last reported Valve rank, not Statlocker PP. The data source may have incomplete or older records. Check the number of games before comparing hero win rates.

## Reports

### Why did my import find no games?

1. Check the top-left team and use the pencil to verify all six player IDs.
2. Open Find team history, clear both dates and select All matches.
3. Click Scan & preview. If a player was substituted, enable Include trial games or use Manual match import. Only matches recorded by the data provider can be found.

### How do I add or refresh games?

Use Refresh history to repeat the last team scan. For specific games, paste one or more match IDs or links into Manual match import and click Save + fetch. Existing match IDs update the same record; notes and linked drafts are kept. Failed refreshes retain previous stats.

### How do I find a particular game?

Use the date, side, result and status filters. Click a column heading to change its sort order. Double-click a loaded match to open Match detail in Team Analytics. Right-click a row for notes, Statlocker or refresh.

### Why are some games Unloaded?

The ID is saved but stats have not arrived.
1. Select the game and use More → Refresh selected match, or More → Retry unloaded games.
2. Check your internet connection. If the match is still unavailable, try again later; the provider may not have recorded it.

## Team Analytics

### What can I learn about my team?

Compare player averages across games to spot patterns. For example, compare souls per minute and objective damage when a player uses different heroes. Use results as a starting point for review, not a player ranking. Souls per minute shows farming pace; damage per minute shows damage output; objective damage shows pressure on structures. Compare players in similar roles and heroes.

### How can I review a single game?

Double-click it in Reports. Match detail shows the recorded game stats and allows switching sides. Choose All games when you want to go back to team-wide statistics. For team-wide review, use match, hero and date filters, then Apply filters. Player averages is a summary; All stats is the detailed table.

### How can I make or share graphs?

Open Charts → Add data, choose a metric and a chart type. Use X to remove a graph. Hover over a donut slice or its legend for the name, count and share. Export XLSX saves a spreadsheet.

### Why is a statistic blank?

1. Check the active team and clear match, date and hero filters. Click Apply filters.
2. In Reports, check that the games are Loaded and assigned to the right side.
3. Refresh unloaded games. If a value is still blank, the provider did not supply it; blank is not zero.

## Draft Tool

### How do I set up my players?

Keep track of who can play each hero as picks and bans happen. It helps you keep flexible picks open without accidentally leaving another teammate without a hero.
1. Open Draft → Draft Tool.
2. Click Edit on each player card and select their playable heroes.
3. Click Done editing. Pools are saved for the selected team.

### How do I pick and assign a hero?

Use Select / drag. Click a portrait to show the eligible players, or drag it onto a player card or assignment slot to pick and assign it in one step. You can also search for a hero, select a player and click Assign. For a flex pick, choose Our pick and click the hero to reserve it without assigning. Return to Select / drag when ready. The count shows eligible players; Details explains which options an assignment would close.

### How do I mark enemy picks and bans?

Choose Their pick or Ban, then click a hero. Blue X means an enemy pick; red X means banned. Click the same hero in that mode to undo. Return to Select / drag when finished. Gold dot means our reserved pick; green check means assigned.

### Why is a hero grey or unavailable?

1. Click the hero in Select / drag and check Details for eligible players.
2. Check whether it is banned, picked by the enemy or needed by another reserved hero.
3. Check player pools or undo a reservation/assignment if appropriate. When all player slots are reserved, other heroes become unavailable.

### How do I undo a mistake?

Undo reverses the most recent draft change. The × on a player assignment removes that pick and frees the player, restoring eligible heroes. Other picks and bans stay in place. To remove an unassigned reservation, choose Our pick and click it again. Reset clears the entire live draft without changing hero pools.

## Draft History

### How do I save and link a draft?

For exact drafts:
1. Finish the draft on the Statlocker draft page.
2. Click Export JSON there and save the downloaded file. Do this as soon as the draft ends. The match history or match summary page does not have this export.
3. In q tool, select your team, then open Draft → History. Click New, then Import JSON and select the downloaded file.
4. Under Details, enter the actual draft date (YYYY-MM-DD), opponent and both team names. Make sure the names match the sides shown in the draft; use your saved team name for your own side.
5. Click Save draft. After the match, import its match link in Reports → Save + fetch. Reopen the saved draft, enter the Match ID / URL under Details, and click Save draft again.
This adds bans and pick order; linking a loaded match adds the result for draft outcome analysis.

### Can I find and annotate old drafts?

Browse the date folders or search for an opponent, hero or note. Type notes beside individual picks and bans. Export PNG to share the draft with its date and annotations.

### Why are imported games missing here?

Reports imports games, not exact drafts. To populate History, import the JSON exported from the completed Statlocker draft page using the steps above. If you never saved the draft and cannot reopen its page, the match summary cannot recreate the order. You can still use its composition and performance stats.

## Draft statistics

### Which view should I use?

Open Draft → Draft Analytics. Hero overview answers “What do we pick, ban and win with most?” Pick / ban results answers “How do we perform when a particular draft action happens?” Use the second view to compare sides, our actions or theirs, and specific pick positions. Use All available games for broad results, or Complete drafts only for a consistent draft-only sample.

### Why are bans or pick order missing?

Bulk match history contains final heroes and results, not the exact draft. To fix this, save a complete draft:
For exact drafts:
1. Finish the draft on the Statlocker draft page.
2. Click Export JSON there and save the downloaded file. Do this as soon as the draft ends. The match history or match summary page does not have this export.
3. In q tool, select your team, then open Draft → History. Click New, then Import JSON and select the downloaded file.
4. Under Details, enter the actual draft date (YYYY-MM-DD), opponent and both team names. Make sure the names match the sides shown in the draft; use your saved team name for your own side.
5. Click Save draft. After the match, import its match link in Reports → Save + fetch. Reopen the saved draft, enter the Match ID / URL under Details, and click Save draft again.
Open Draft → Draft Analytics and refresh. Use All available games or Complete drafts only. Ban rates and average pick position use only complete saved drafts; win rates by draft action also need a linked match result. If no export is available, leave the match as composition-only.

### Pick rate or pick distribution?

Pick rate counts games: picking Abrams in 2 of 3 games gives a 66.7% pick rate. Pick / ban distribution counts actions: 2 Abrams picks out of 18 total picks is 11.1% of all picks. Use pick rate to see how often a hero appears in games; use distribution to see how draft attention is divided.

### What does Win rate vs team average (pp) mean?

It is the difference between the selected win rate and the eligible team average, in percentage points. If your team wins 60% of games and wins 75% with Ivy, the difference is +15 pp. This does not prove Ivy caused those wins.

### Why do win rates or game counts look different?

If all eligible games were wins, every recorded pick has 100% win rate. Import more games, including losses, and use the minimum sample filter. Each metric uses only games with the required data: 20 bans in 35 complete drafts is 57.1%, even if 100 matches are loaded. Linked drafts do not count as extra games.

## Troubleshooting

### Why are images or hero portraits missing?

Check your internet connection. In Draft Tool, use Reload art. Images may not be available from the provider; the app can show initials in their place.

### What if an import is taking a while?

Large imports need multiple network requests. Use Cancel if you need to stop; the current request or match may finish first. completed matches are saved individually. If a refresh fails, the previous saved statistics are kept. Retry later rather than launching another import.

### How do I make the app easier to read?

Ctrl+A selects editable text. Ctrl+mouse wheel changes zoom; Ctrl+0 resets it. Drag the sidebar or History divider to resize. F1 opens Help. Use the window maximize button for dense tables.

### Will an update erase my team?

The database is stored outside the application folder. Close q tool and back up scout.sqlite3 before updating. Linux: ~/.local/share/deadlock-draft-scout/. Windows: %LOCALAPPDATA%\questa-tool\. Use the verified in-app update when available, or install manually. Use Help → What’s new for patch notes; Don’t remind me turns automatic announcements off.

## Updates & feedback

### How do I get updates?

q tool checks GitHub when you open it. Click Check for updates in the sidebar at any time. If an exact platform asset and its SHA-256 digest are available, download and verify it, then confirm installation. Windows opens the standard installer; Linux retains the old application folder. Otherwise open the release page and update manually.

### How do I send feedback privately?

Click Send feedback in the sidebar. The Tally form opens in your browser. Choose the issue, describe it and include your app version and operating system. A screenshot or Discord username is optional. Do not include private scrim data or passwords.

## Coaching workflows & recovery

### How do I create a scrim block?

Open Reports → Scrim blocks. Click New block, enter a block name and optionally the opponent and date. Select games inside the Scrim blocks tab with Ctrl (individual games) or Shift (range). Add coaching notes and click Save block. Select the saved block and click Review in Analytics. Clear filters to return to all games. Deleting a block removes the grouping, not the underlying matches.

### How do I prepare an opponent report?

Scout a team or roster first. Click Prepare opponent on Scout. The editable text report combines recorded hero appearances, player comfort picks and your active team’s hero pool coverage. Click Copy report or Save report. The source is the top four recorded heroes per scouted player (ranked and private lobbies), not a full draft history or automatic ban recommendation.

### How do I save my analytics layout?

Set your match, hero, date and player filters and choose your charts. Open Team Analytics → More → Analytics presets, click Save current and name the preset. Select it later and click Load. Presets are saved for the active team and can include a scrim-block selection.

### How do I recover a draft or undo a mistake?

Completed draft actions are saved automatically. Reopen the same team and Draft Tool to resume. Use Undo action / Redo, Ctrl+Z / Ctrl+Y or Ctrl+Shift+Z outside text inputs. Hover over a hero to see its availability reason. Clicking × on an assignment releases that pick; Reset draft clears live selections but keeps hero pools.

### How do I cancel an import?

Click Cancel on the progress card or history scan. The current network request or match may need to finish first. Completed matches remain saved; retry unloaded games or refresh history later.

### How do I back up or recover my database?

Open Help → Recovery & diagnostics and click Create backup now. Existing databases receive a verified backup once per day, with up to 14 snapshots kept in the backups folder beside scout.sqlite3. For a restore, close every instance, preserve the current database and its WAL/SHM files elsewhere, then copy the selected backup to scout.sqlite3. Do not leave old WAL/SHM files beside the restored database.

### How do I share diagnostics safely?

In Help → Recovery & diagnostics, click Copy diagnostic summary and review it before sending via private feedback. The summary includes event codes and exception types, not team or match contents. Nothing is sent automatically. The separate Windows startup log may contain paths or tracebacks and should be redacted.

### Where are patch notes and updates?

The full changelog opens once on the first launch of each new version unless automatic announcements were disabled. Help → What’s new always reopens it. Got it dismisses this version; Don’t remind me disables future automatic announcements. Check for updates in the sidebar to find compatible verified downloads. Installation requires confirmation.

### How do I join the community?

Join the q tool Discord at https://discord.gg/fFuA8xVBAQ for help and feature discussion. Use Send feedback for a private Tally submission. Avoid posting private scrim information publicly.

## Trials & incremental Scout

### How do trial games work?

In Reports → Find team history, choose Partial matches (4/6 minimum). The scan checks all six player histories, verifies both six-player sides, and rejects any saved teammate on the opposite side. Choose Customs only to avoid ranked or unranked pubs. The preview separates full and partial matches. The Full roster only / Partial matches selector is shared across Reports, Team Analytics and Draft Analytics; choosing Full roster only hides partial matches without deleting them. Explicit manual imports can still be saved for inspection.

### Can I compare trial players?

In Team Analytics choose Partial matches to include actual fills automatically. Fills are the actual other players on your verified side, not permanent roster members. Sort player averages by name, games, win rate or core then fills; Player × match has sortable Role and Player columns. Additional players are accessible via page arrows in Player averages and All stats. Exports follow the roster scope.

### How do I add individual Scout profiles?

Paste one or more profile links or IDs and click Add / refresh players. Individual profiles add or refresh by Steam ID; a team search, match-side import or multi-profile fetch displays the returned roster together. Existing results survive failed fetches. Reset Scout in the report header clears the board and both search fields, not saved player notes. Reset before scouting an unrelated opponent.

### Why do IDs show instead of names?

q tool looks up saved team profiles in the background and caches known Steam names. Draft Tool → Refresh player names retries the lookup. An ID remains if upstream has no name or the request fails.

### How do I create and sort a scrim block?

Reports → Create scrim block opens the Scrim blocks tab and preselects the current match if selected. Enter a name, opponent, date and notes. Search and sort saved blocks or the column-based match table; selections survive match filtering. Ctrl/Shift-click to select multiple games, then use Ctrl+C or Copy match IDs (one per line). Match History supports the same copy action. Save block, then Review in Analytics. Existing v45/v46 blocks remain available; partial matches in a block follow the shared filter.

## Season scope & linked drafts

### Which games count in Scout?

Scout uses the current ranked-season interval from Deadlock API game-client season metadata, with both ranked and recorded private-lobby games restricted to that same interval. There is no manual date override. If the current season cannot be verified, the fetch stops rather than using all-time statistics. Previous cards keep their original scope if a refresh fails. The rank label is the last reported Valve rank, not Statlocker PP.

### How do I link a draft to Reports and Scrim blocks?

Import the completed Statlocker draft JSON in Draft → History. If it includes an explicit match ID, q tool uses it; otherwise choose Link game and select the played match, or enter its match ID / URL. Save draft. Reports shows View draft in the Draft column; click it to open the saved draft. Link draft opens the linking workflow if no draft exists. In Scrim blocks, select a saved block and double-click a match or use Open / link draft. All blocks containing that match show its linked draft automatically. Draft-room codes are not match IDs; exact bans and order require the original JSON.

### How do I copy several match IDs?

In Reports → Match history or Scrim blocks, Ctrl-click individual rows or Shift-click a range. Press Ctrl+C while the match table has focus, or click **Copy match IDs**. IDs are copied one per line. In Scrim blocks, selected rows retained outside the current search are also copied; the selection summary shows how many are hidden.

## Match retrieval and error reports

**My matches are discovered but not loaded.** In Reports choose the relevant roster scope, then More → Retry unloaded games. v48 reads full metadata directly instead of requiring the Statlocker webpage. If the API does not have full valid metadata, the match stays pending and existing saved data is not replaced.

**How do I send an error log?** When a match import fails, click Save error log, choose a location, and review the text file. Match IDs are omitted unless you explicitly enable them; include them only if you are comfortable sharing the match identifiers. Use Private feedback to open the feedback form and paste the relevant text or share the file privately with support. Help → Recovery & diagnostics can also save the diagnostic summary, and reopen the last import error report during the current session. Nothing is automatically uploaded.
