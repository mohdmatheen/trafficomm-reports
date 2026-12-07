# FAB IOS-PLT CASA: Google Sheet check now reads the team's per-campaign blocks (2026-12-07)

The CASA daily report built correctly (7 Dec: 277 events, identical to the employee's hand-made file in every cell),
but the Google Sheet check always failed: "The event columns weren't found". It expected one table with both
event columns. The team's real sheet ("Internal Report - FAB", tab "CASA <Month> <Year>") has one block per campaign:
`Date | Impression | Clicks | Installs | <event>`:
- **CASA Conventional** (campaign contains `SA~CONV`): `casa_ntb_congratulations_view`
- **CASA Islamic** (campaign contains `SA~ISL`): `ntb_casa_isl_congratulation_view`

Impression, Clicks and Installs come from the AppsFlyer dashboard export (platform table, Date x Campaign).

Rule (validated on 1-7 Dec 2026, all 14 campaign-days exact, including the dashboard columns): after the report's
usual de-duplication on (device, event), each block counts its event only for its own campaign.

Change:
- `FAB_IOS_PLT_CASA["sheet_blocks"]` describes the blocks. `event_report.block_rows` builds them.
  `verify_sheet_blocks` finds each block in the sheet by its `Date` + event headers and compares every day
  (plus Impression/Clicks/Installs when the dashboard export was uploaded).
- The dashboard export can be uploaded with the raw files (`sniff_dashboard`, kept out of the raw event
  counting). The report workbook gets a "Google Sheet blocks" tab, laid out like the team's tab.
- The report itself (pivot, totals) is unchanged.

Tests: `test_casa_blocks_count_each_event_for_its_own_campaign_and_add_dashboard`,
`test_casa_sheet_check_reads_the_teams_campaign_blocks`, `test_casa_without_dashboard_checks_events_only`.
