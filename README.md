# Genie Observability for Databricks

A single Databricks notebook that gives you "Query Profile, but for Genie" — every user question, the SQL Genie generated, and a phase-by-phase timing breakdown for each one.

## The problem

`system.query.history` knows what SQL ran on your warehouse, but it doesn't know what the user actually asked, what Genie answered, or how many SQL steps Genie took to answer a single question. That context lives only in the Genie Conversations API. This notebook pulls both sides, joins them on `statement_id`, and breaks each Genie message into named phases — compile, exec, fetch, compute wait, and an upper bound on the LLM/translation time.

## What you get

Two Delta tables (written to the catalog/schema you configure) and one helper function:

- **`genie_conversation_logs`** — one row per generated SQL attachment: user question, Genie's NL response, the SQL text, status, timestamps.
- **`genie_profile`** — same grain as above, joined to `system.query.history`. Adds compile / exec / fetch / compute-wait timings and a derived `nl_to_sql_and_overhead_ms`.
- **`profile_message(message_id)`** — Python helper that renders a stacked-bar timing chart for a single Genie message and prints the question + SQLs side by side. Pass any `message_id` from the tables above.

## Sample output

A single user question often produces several SQL queries — Genie may issue an entity-resolution lookup, then an aggregation, then a follow-up. The profile table shows one row per generated SQL:

| message_id | sql_title                       | total_message_ms | compile_ms | exec_ms | fetch_ms | nl_to_sql_and_overhead_ms |
|---|---|---:|---:|---:|---:|---:|
| `abc…001` | Identify customers in segment   | 8 400 | 210 |   95 | 380 | 7 715 |
| `abc…001` | Order trend by week             | 8 400 | 240 |  140 | 510 | 7 510 |
| `abc…002` | Top SKUs YTD                    | 3 100 | 180 |  220 | 290 | 2 410 |

Reading it: a long `fetch_ms` typically means a slow result transfer or a foreign-catalog round-trip; a long `exec_ms` points at the SQL or the source compute; a long `nl_to_sql_and_overhead_ms` points at LLM translation or Genie API polling.

## Quick start

1. Clone this repo into Databricks Repos.
2. Open `genie-observability.ipynb`.
3. Edit the five constants in **Cell 1** (`SPACE_ID`, `WAREHOUSE_ID`, `CATALOG`, `SCHEMA`, `LOOKBACK_DAYS`).
4. **Run All.** Inspect the two SQL output cells, then call `profile_message("<message_id>")` on any row to drill in.

## Requirements

- A Databricks workspace with Unity Catalog and `system.query.history` enabled.
- A SQL warehouse or serverless compute.
- Permissions: `CAN MANAGE` on the Genie space (required for `include_all=True`), `CREATE TABLE` on the target schema, `SELECT` on `system.query.history`.

## Known limitation

The Genie API does not expose a pure LLM call duration. `nl_to_sql_and_overhead_ms` is computed as `(message wall time) − (sum of SQL phase durations)` and so includes API polling overhead — treat it as an **upper bound** on translation time, not the pure model call.

## References

- [Use the Genie Spaces API — Databricks docs](https://docs.databricks.com/aws/en/genie/conversation-api)
- [`system.query.history` reference](https://docs.databricks.com/aws/en/admin/system-tables/query-history)
- [Databricks SDK for Python — Genie module](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/dashboards/genie.html)
