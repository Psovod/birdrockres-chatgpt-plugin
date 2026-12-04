---
name: birdrock-records
description: Use Birdrock to find properties, working documents, and reports, list documents or reports for a property and date range, and summarize records with source links.
---

# Read Birdrock records

Use the connected Birdrock workspace and its read-only tools.

- For a named property, document, or report, call `search` with its name or distinctive title words. Search matches names. Refine the name if results are ambiguous and ask which record the user means if several still match.
- To read a result, pass its exact returned `id` to `fetch`. Use the fetched text for summaries and quote only the relevant parts. Keep the title and Birdrock URL when citing the source.
- For a collection, call `list_documents` for working documents or `list_reports` for reports. If the user names a property, resolve it with `search` first and pass the numeric part of the confirmed `property:<id>` result as `propertyId`. Use `from` and `through` as inclusive creation dates in `YYYY-MM-DD` format. Start at page 1. Follow additional pages when needed for the requested scope and state when a summary covers only part of the results.
- For a report comparison or property summary, fetch the relevant records and cite their source links next to the findings. Report photos may be represented by captions and counts. Use the record text to describe what was returned.

If Birdrock lists no matches, describe the result within the connected account's access. If Birdrock tools are unavailable, use the Birdrock setup skill for the surface the user is in. In Codex desktop, open the Birdrock MCP server settings and authenticate. In ChatGPT web, connect the registered workspace app and select it in the chat. Users manage access in Birdrock under Connected apps.
