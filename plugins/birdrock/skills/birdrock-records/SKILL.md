---
name: birdrock-records
description: Use Birdrock to find properties, work orders, working documents, and reports, list them by property or date, and summarize records with source links.
---

# Read Birdrock records

Use the connected Birdrock workspace and its read-only tools.

- For a named property, work order, document, or report, call `search` with its name or distinctive title words. Search matches names. A work order result has `type: "workOrder"`. Refine the name if results are ambiguous and ask which record the user means if several still match.
- To read a result, pass its exact returned `id` to `fetch`. Work orders use `document:<uuid>` IDs. Summarize the task details that Birdrock returns and cite the source URL for each record. Read individual task statuses separately from the work order's share status.
- For full inspections or work-order condition questions, call `query_inspection_items` with the returned `document:<uuid>` ID. Pass optional `status` and `room` filters, such as `status: "Bad"`. Filters match whole labels case-insensitively. When `nextCursor` is present, follow it with the same document ID and filters until it is null. A null cursor with `total: 0` confirms there were no matches in that document. Report the room, item, exact stored status, and visible item or room notes with the `source.url` for each finding.
- When the new query is unavailable, use `fetch` and read `inspection.areas[].items[]` as a preview. If `inspection.truncated` is true, state that the results are partial. A null item status means there is no active label. Birdrock records document-level edits. Item-level status authors and timestamps are unavailable.
- For a collection, use `list_work_orders` for work orders, `list_documents` for working documents, or `list_reports` for reports. If the user names a property, resolve it with `search` first and pass the numeric part of the confirmed `property:<id>` result as `propertyId`. Use `from` and `through` as inclusive creation dates in `YYYY-MM-DD` format. Start at page 1. Follow additional pages when needed for the requested scope and say when a summary covers only part of the results.
- For a report comparison or property summary, fetch the relevant records and cite their source links next to the findings. Report photos may be represented by captions and counts. Use the record text to describe what was returned.

If Birdrock lists no matches, describe the result within the connected account's access. If Birdrock tools are unavailable, use the Birdrock setup skill for the surface the user is in. In Codex desktop, open the Birdrock MCP server settings and authenticate. In ChatGPT web, connect the registered workspace app and select it in the chat. Users manage access in Birdrock under Connected apps.
