<div align="center">
  <img src="media/logo.png" alt="Illustrated cat taking coaching notes" width="120" />
  <h1>q tool</h1>
  <p><b>Deadlock scouting, drafting and team analytics.</b></p>
  <p>Built for competitive coaches and teams.</p>
  <p><a href="https://github.com/questadl/q-tool/releases/tag/v48">Download v48</a> · <a href="GETTING_STARTED.md">Quick start</a> · <a href="HELP_FAQ.md">Help & FAQ</a> · <a href="https://discord.gg/fFuA8xVBAQ">Join Discord</a> · <a href="https://ko-fi.com/questadl">Support on Ko-fi</a></p>
</div>

## Built for your next scrim

Research an opponent, understand your own team, prepare a draft and review what happened — all from one desktop workspace. q tool brings the information a Deadlock coach needs into a single place, without requiring players to manually collect every match link.

### 01 · Scout the opponent

Search by Statlocker team name, paste player profile links, or scout one side of a match. See core players and substitutes separately, alongside their reported ranks, most-played heroes and win rates. Export a scouting image to share with the team.

![Scout: team search, player profile input, and hero statistics](media/scout.png)

### 02 · Import your team's history

Create a team with six Steam IDs or Statlocker profile links, then select **Find team history**. By default, q tool verifies all six saved teammates on the same side. Enable trial matching to discover verified 4/6 or 5/6 games with actual fill players; customs are recommended. Filter by date and match type, preview the results and import them together. Refresh later to find new games; existing match IDs are updated rather than duplicated.

![Reports: history import, match filters, and match review](media/reports.png)

### 03 · Find patterns in your performance

Review player statistics, filter by hero, player, game or date, and build a custom dashboard with bar and donut charts. Double-click a saved match in Reports to open its detailed statistics inside Team Analytics.

![Team Analytics: filters, player comparisons, and custom charts](media/team-analytics.png)

### 04 · Draft with your actual hero pools

Set up each player's playable heroes. Drag heroes onto players to assign them, reserve flexible picks, and mark enemy picks or bans. Availability updates as the draft changes, so you can see who can still play a hero and whether the composition remains assignable.

![Draft Tool: hero pools, player assignments, and remaining hero availability](media/draft-tool.png)

### 05 · Review drafts and improve priorities

Save exact drafts from Statlocker, add notes alongside individual picks or bans, and export the annotated draft as a dated PNG. Use Draft Analytics to explore hero priorities, win rates, recorded bans and pick-order outcomes.

![Draft History: date folders, JSON import, and inline annotations](media/draft-history.png)

![Draft Analytics: data filters, hero statistics, and custom charts](media/draft-analytics.png)

*Screenshots captured directly in q tool using fictional team and player statistics and original Deadlock hero artwork. No private scrim data is shown.*

*Actual q tool desktop screenshots using fictional demonstration data and genuine hero artwork. Gold numbered callouts highlight key controls; the callouts are documentation overlays, not part of the application.*

## Download & install

**[Download Windows installer (.exe)](https://github.com/questadl/q-tool/releases/download/v48/q-tool-Setup-v48.exe)** — Windows 10/11, 64-bit. No separate Python installation required.

**[Windows and Linux release — v48](https://github.com/questadl/q-tool/releases/tag/v48)**

Use the Windows installer or Linux ZIP in the release assets, not the automatically generated GitHub Source code archive (this repository contains documentation only).

| Platform | First installation |
| --- | --- |
| Windows 10/11 | Run the Windows installer above, then launch q tool from Start or the desktop. |
| Linux (Arch / EndeavourOS) | Install Python, Tk, Requests, Beautiful Soup, Pillow and unzip. Extract the Linux ZIP and run `./launch.sh` from `Deadlock-Draft-Scout`. |

Existing v45+ users: use Check for updates to download and confirm a verified update when available. For manual updates, close the app, back up the database and run the Windows installer or extract the Linux ZIP over the existing application folder. To refresh Linux desktop/taskbar icons, run `./install-desktop.sh`. On Windows, rerun the installer to refresh shortcuts; pinned icons may need to be unpinned and pinned again. See [Quick start](GETTING_STARTED.md) for details.

### Start here

1. Select **Add new team** in the top-left team menu and enter six player profile links or Steam IDs.
2. Choose **Save & find history**, select the desired match type and dates, then scan and confirm the import.
3. Open Team Analytics or Scout, or head to Draft to configure hero pools. Press **F1** for the built-in illustrated help.

**Want exact draft details?** Click **Export JSON** on the completed Statlocker draft page, then import the file in Draft → History. Link it to the played match after importing the match into Reports. Match-history imports alone contain final compositions and results, not the original ban and pick sequence. Missing draft information does not count as zero in ban or order statistics.

## Coaching tools added in v45

### 06 · Review a whole scrim, not just one game

Open **Reports → Scrim blocks** to group saved matches by practice session. Add an opponent, date and coaching notes, then choose **Review in Analytics** to focus your charts and player statistics on that block. Clear filters to return to your full history. Deleting a block does not delete matches.

### 07 · Build an opponent game plan

After scouting a team, click **Prepare opponent**. The editable report summarizes recorded hero appearances and player comfort picks, then compares them with your active team's hero pools. Add your own coaching notes, copy the report or save it as text. This uses the current Scout sample, not a full pick/ban history or an automated ban recommendation.

### 08 · Reuse your review setup

In **Team Analytics → More → Analytics presets**, save your current filters, selected players and chart configuration as a named preset. Keep a view for each recurring review task, including scrim-block analysis. Presets are team-specific.

### 09 · Draft and review with confidence

- Draft actions save automatically; resume an unfinished draft, undo or redo changes, and hover over heroes for availability explanations.
- Cancel lengthy imports without losing completed match saves. Network requests use bounded retries and clearer errors.
- Use **Help → Recovery & diagnostics** for daily verified local backups, manual backups and an optional diagnostic summary.
- Window size and zoom are remembered, and subwindows share the charcoal-and-gold theme.
- **Check for updates** offers compatible, SHA-256-verified downloads and installation after confirmation. The Windows installer bundles Python and Chromium.

**New in v46:** an expanded first-launch changelog, searchable coaching workflow Help and clearer documentation. Reopen the changelog any time through **Help → What’s new**.

[Read the complete changelog](CHANGELOG.md) · [Coaching workflow FAQ](HELP_FAQ.md#coaching-workflows--recovery)

## New in v47

- **Trials and partial rosters:** opt in to verified 4/6 and 5/6 games. Reports labels roster coverage; the shared Full roster only / Partial matches selector controls inclusion in Team Analytics and linked Draft Analytics. Actual fill players are included automatically and can be sorted; page arrows expose additional players. A teammate on the opposing side disqualifies the game. Full rosters remain the default; use customs for trials.
- **Scrim Blocks:** a dedicated Reports tab with searchable and sortable saved sessions, match selection, opponent, date and coaching notes. Review a block in Team Analytics. A sortable match table shows ID, date, roster, result, draft and status; select multiple rows and Ctrl+C or Copy match IDs in either Reports tab.
- **Scout:** add individual profiles incrementally or load an entire team, match side or multiple profiles together. Duplicate IDs refresh existing cards; failed requests retain previous results. Reset Scout in the report header starts a fresh board.
- **Current-season scouting:** ranked and recorded customs use the same automatically resolved game-client season interval; no manual date range or all-time fallback.
- **Linked drafts:** open a saved draft directly from the Reports Draft column or a scrim block. Link exact match IDs using the completed Statlocker draft JSON and Link game.
- **Player names:** saved-team profile names are looked up independently and cached; use Refresh player names in Draft Tool to retry.

[Full changelog](CHANGELOG.md) · [Trial roster FAQ](HELP_FAQ.md#trials--incremental-scout)

## New in v48

- **Reliable match retrieval:** full match statistics load directly from Deadlock API, even if a Statlocker summary page cannot be parsed. Trial roster checks and exact draft links remain intact. Retry failed games in Reports → More → Retry unloaded games.
- **Shareable error logs:** save a private text report directly from an import error dialog. Match IDs are optional and no raw match data or credentials are exported. Open private feedback to share the report with support.

## Help, feedback & support
**[Join the Discord](https://discord.gg/fFuA8xVBAQ)** — Get help, suggest features and follow development.
**[Send private feedback](https://tally.so/r/Z96K5v)** — report a bug, suggest a feature or share usability feedback without posting publicly.

- [Getting started](GETTING_STARTED.md) — setup and first workflow
- [FAQ](HELP_FAQ.md) — practical answers to common questions
- [Changelog](CHANGELOG.md) — release history
- [Report a bug or suggest a feature](https://github.com/questadl/q-tool/issues) — include your version, OS and reproduction steps; do not attach private databases or unredacted logs.

If q tool helps your team, you can support its development on **[Ko-fi](https://ko-fi.com/questadl)**. Thanks for using it and sharing feedback.

## Ownership & data

Copyright © 2026 Questa. All rights reserved. **Proprietary software — not open source.** Authorized downloads are licensed for personal use and team coaching, including paid coaching; redistribution and reuse of proprietary contributions require permission except as permitted by law. See [license](LICENSE.txt).

Team data is stored locally. This is an independent, unofficial project, not endorsed by Valve, Statlocker or Deadlock API. Third-party data and assets remain subject to their respective terms and rights. Read [privacy](PRIVACY.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

v48 is a preview release. Live data depends on upstream services. The Windows installer is unsigned. q tool checks GitHub for new releases and supports confirmed, verified updates for compatible assets. Linux packages include readable Python application code.
