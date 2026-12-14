# HTN workspace example

Use the HTN token from your pilot access email with the hosted MCP server.
Follow the [client setup](../../README.md#connect-your-mcp-client) or use
[mcp.example.json](mcp.example.json). The server entry is `taiwan-transfer-pilot-htn`.

## Get the weekly Full pilot list

1. In **HTN Taiwan current feed**, read `latest_full_version_id` with
   `get_data_version` and check the stock and dispatch dates against the
   requested week. For an earlier week, look up the saved job and its version.
2. Use `list_workspace_planning_jobs` to find the matching `full` job. Reuse
   the latest successful job or poll a matching job in progress. If needed, call
   `create_planning_job` with this version and its `source_contract.as_of`.
   Poll `get_planning_job` to completion.
3. Check that `result.audit.forecast_inferred` is true. Summarize the scope,
   stock and receipt dates, and data review questions in `result.audit.htn_full_pilot`.
   Use `list_planning_recommendations` for the proposal rows and
   `download_planning_artifact` for `recommendations.xlsx`. Open **Instructions**
   first and use **Recommendations** to record decisions. Keep recommendation
   IDs with the returned decisions. `opportunities.csv` holds planning diagnostics.

Report when the requested week's Full inputs are pending. The historical
workspace supplies the [Full walkthrough](#review-the-historical-results-and-rerun-the-first-plan).

## Download a completed-week ZIP

In **HTN Taiwan current feed**, call `download_weekly_bundle` with the
Monday date and the report type. For the 7–13 December retrospective,
use `week_start: 2026-12-07` and `bundle_kind: retrospective`. For a
published operational pilot outcome use `bundle_kind: pilot`.

The ZIP contains `recommendations.xlsx` and `outcome_audit.xlsx`. The
recommendation workbook opens on **Instructions**, and the audit opens on
**Summary** with its headline results, evidence dates and a guide to every tab.
Recommendation IDs link the two workbooks.

## Review the latest HTN recommendations

For an optional rules-based preview, ask your agent:

> Open **HTN Taiwan current feed** and show me the latest recommendations and
> workbook. Summarize the assumptions and open questions. Use our BLS connection
> to answer questions you can verify, and tell me what still needs our input.

1. Call `list_workspaces` and choose **HTN Taiwan current feed**. Use
   `latest_preview_version_id` for a preview, including before a live data head
   is available. Use `list_workspace_planning_jobs` to find a successful
   `allocation_only` job for that version, or poll a matching job in progress.
2. If the version needs a job, call `get_data_version`. Use its
   `source_contract.as_of` and the preview version ID with `create_planning_job`
   in `allocation_only` mode. Poll `get_planning_job` until it completes.
3. Use `list_planning_recommendations` to show the proposed transfers. Summarize
   `result.audit.preview`, including the stock, receipt and dispatch dates,
   the participating shops, any excluded stock, and the assumptions and
   questions. A successful job can have open questions or zero proposed moves.
4. Give the participant the `recommendations.xlsx` browser link from
   `download_planning_artifact`. The **Data review** sheet shows the dates,
   assumptions, and the input that would answer each question. The proposed
   moves are for review. Confirm availability and bookings before dispatch.

### Incorporate verified answers

Use the participant's authorized BLS connection when available. For each
answer, record its source and the date it applies to. Ask the participant
about items that the available evidence leaves open.

To rerun with corrected facts, call `import_data_batch` with
`kind: htn_preview` and a fresh idempotency key. Reuse unchanged upload IDs
from `get_data_version` and upload the corrected files to the same workspace.
The preview takes these inputs:

| Dataset | Fields |
| --- | --- |
| `locations` | `loc`, `role`, `channel` |
| `stock` | `loc`, `sku`, `inventory_date`, `onhand_units`, optional `reserved_out_units` |
| `sales` | `loc`, `sku`, `sold14`, `sold30` for the 14- and 30-day gross unit totals through the stock date |
| `events` | Optional dated holds from the workspace, including `pause_source` and `pause_all` |
| `transfers`, `commitments` | Optional verified movement or approved open transfer records |

In `events`, use `event_id`, `loc`, `sku`, `action`, `start_date`, `end_date`,
and `known_on`. A blank `sku` applies to all SKUs at the location. The start
and end dates are inclusive dispatch dates.

Use `stock_date`, `sales_start`, and `dispatch_date` in `source_contract`.
Optional fields are `protected_top20` for verified `Style|Color` groups ranked
by 28-day units sold across non-popup stores, `stock_basis_confirmed` for a
verified physical-stock basis, and `covered_event_ids` for bookings already
counted in `reserved_out_units`.
Keep stock on its observed date. Select a current or future dispatch date
for a new import. Carry over the applicable dated exclusions. Open the new
version with the same allocation-only workflow. The earlier job stays
available for comparison.

## Review the historical results and rerun the first plan

Ask your agent:

> Select my **HTN historical pilot** workspace. Save my Phase 3 PDF and workbook,
> rerun the Full plan for the supplied date, and save the recommendations workbook.

1. Use `list_workspaces` to discover this workspace and its `head_version_id`.
2. Call `list_published_files`. Use `download_published_file` with the
   workspace ID and each file ID you want to save. The catalogue includes a
   PDF, an Excel workbook, and the historical planning inputs archive.
3. Call `get_data_version`, then submit `create_planning_job` with its version
   ID, its `source_contract.as_of` date, `run_type: full`, and a fresh idempotency key.
4. Poll `get_planning_job` and save `recommendations.xlsx` with
   `download_planning_artifact`. The version lists the expected result for the
   supplied first planning date.

The saved Phase 3 workbook covers the multiweek historical study. The new
recommendations workbook covers the first planning date and its inputs.

## Compare the two saved planning modes

Ask your agent:

> Open my HTN pilot demo workspace. Find the successful Full and
> Allocation-only plans dated May 3, 2026. Show me the recommended line and
> piece counts for each mode and save both recommendation workbooks.

The agent can follow these steps:

1. Call `list_workspaces` and select **HTN pilot demo (synthetic)**. Its
   assigned profile is `htn_tw`. Use the returned workspace ID.
2. Call `list_workspace_planning_jobs` and select the successful `full` and
   `allocation_only` jobs for `2026-05-03`.
3. Call `get_planning_job` and `list_planning_recommendations` for each job.
   Compare the planned pieces and the recommendation counts. Use the run
   audit to report which inputs and settings the job used.
4. Call `download_planning_artifact` with `recommendations.xlsx` for each job.
   Open each returned browser link to download its workbook.

The saved plans use synthetic inputs. This walkthrough retrieves those plans
from history.
