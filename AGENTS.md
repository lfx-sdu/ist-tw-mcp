# Taiwan Transfer Pilot

Use the participant’s configured MCP server at
`https://ist-tw.sdu-alchemist.org/mcp` over Streamable HTTP. The participant
enters the token from their brand email in the client’s secure Authorization
header. Keep the token out of chat and tool arguments.

- **Find the workspace.** Call `list_workspaces` and use the workspace the participant chooses.
- **Get the HTN weekly pilot list.** In **HTN Taiwan current feed**, use `latest_full_version_id` and confirm the week. Open the latest successful `full` job for that version, or queue one at `source_contract.as_of`. Download `recommendations.xlsx` and read **Instructions** before reviewing or editing. Keep recommendation IDs with the returned decisions. Summarize coverage and open questions from `result.audit.htn_full_pilot`. If the week's inputs are pending, report that status.
- **Get an HTN preview when requested.** Use `latest_preview_version_id`. Reuse a successful job for that version or poll a matching job in progress. If needed, read `source_contract.as_of` with `get_data_version` and queue `create_planning_job` with `run_type: allocation_only` and the preview version.
- **Get a completed HTN week.** Use `download_weekly_bundle` with the Monday date and `bundle_kind`. The 7–13 December replay uses `2026-12-07` and `retrospective`. A published pilot outcome uses `pilot`. Start with the audit's **Summary** and keep the week and report type with the link.
- **Report the assumptions and questions.** Read `result.audit.preview` from `get_planning_job`. Show the participating shops, stock date, receipt date, dispatch date, assumptions, and open questions with the recommendations. Download `recommendations.xlsx` and point the participant to its **Data review** sheet. Treat the result as a review recommendation.
- **Use verified answers.** If the participant has connected BLS, use it to check the requested facts. State the evidence for any answer and ask the participant about the remaining gaps. To incorporate verified corrections, use a new `htn_preview` import and job. See the [HTN preview workflow](examples/htn/README.md#review-the-latest-htn-recommendations).
- **Get reports.** Call `list_published_files` and `download_published_file`. Give the participant the browser links.
- **Run a historical plan.** Read the workspace’s `head_version_id` with `get_data_version`. Use the returned `source_contract.as_of` with `create_planning_job`, then poll `get_planning_job`.
- **Find a past result.** Use `list_workspace_planning_jobs` if the job ID is missing. Use `download_planning_artifact` to get the Excel file.
- **Make a weekly audit.** Use `create_weekly_audit` with the prior week’s successful plan, the closed week’s sales version, and the Monday date. Download `weekly_audit.xlsx` from the completed job.
- **Upload data.** For an approved file, use `create_upload` in an upload-enabled workspace and give the participant the browser link. Check `get_upload_status` before mapping or importing it.
