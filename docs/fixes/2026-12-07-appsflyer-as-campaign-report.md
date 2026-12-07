# AppsFlyer exports submitted as a Campaign report crashed with KeyError '_excluded' (2026-12-07)

A FAB task (CASA Report) was submitted with Report type "Campaign report" instead of "Daily app-event report".
Its raw files were AppsFlyer in-app / non-organic in-app event exports plus two CASA report workbooks. None of
them has campaign metrics (spend, impressions, clicks), so `build_dataset` returned an empty DataFrame without
its `_excluded` / `_period` columns, and `calc.prepare` raised `KeyError: '_excluded'` (calc.py:92 <- calc.py:191
<- pipeline.py:165) on every attempt.

Fix:
- `pipeline.run_version` stops with status `blocked` when the campaign dataset is empty, with a message. When
  most raw files are AppsFlyer exports, the message says to start a new report with Report type
  "Daily app-event report" and upload yesterday's report under "Previous day report".
- `service.submit_task` refuses a FAB Campaign report whose raw files are all AppsFlyer exports, so the
  employee sees the fix before submitting.

Regression tests (tests/test_event_report.py): `test_appsflyer_exports_as_campaign_report_block_with_fix`,
`test_empty_campaign_dataset_blocks_without_crash`, `test_web_fab_campaign_report_with_only_appsflyer_files_is_refused`.
