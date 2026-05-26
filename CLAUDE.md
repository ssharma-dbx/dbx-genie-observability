# Notes for AI assistants editing this repo

This repo ships one deliverable: **`genie-observability.ipynb`**, a Databricks notebook that profiles a Genie space (conversation logs + per-message phase timings).

## Ground rules

- **End users only edit Cell 1.** Five constants: `SPACE_ID`, `WAREHOUSE_ID`, `CATALOG`, `SCHEMA`, `LOOKBACK_DAYS`. Everything below derives from those. Do not reintroduce hardcoded catalog/schema/IDs anywhere.
- **Adding new SQL** — put it inside a `spark.sql(f"""…""")` block so config values stay dynamic. Avoid `%sql` magic for anything that needs to reference those constants. (The two read-only `SELECT` cells use `%sql` because they rely on `USE CATALOG/SCHEMA` set in Cell 1.)
- **Redaction** — before committing, grep the notebook for any real catalog names, schema names, space IDs, or warehouse IDs that may have leaked in during development:

  ```bash
  grep -nE 'ssharma|hickory|[0-9a-f]{32}' genie-observability.ipynb
  ```

  Replace with placeholders like `<your-catalog>`, `<your-schema>`, `<your-genie-space-id>`.
- **Strip outputs** before committing. The shipped `.ipynb` should have no `outputs` or `execution_count` populated.

## Repo layout

```
genie-observability.ipynb     The notebook (the only thing customers run)
README.md                     Problem, outputs, quick start
CLAUDE.md                     This file
.gitignore
requirements.txt              Informational — the notebook %pip installs its own deps
```

No LICENSE, NOTICE, CONTRIBUTING, CI, or tests. Don't add them unless the repo owner explicitly asks.

## Editing the notebook from .py

If you want to edit the notebook source in a regular editor, use the workspace-export round-trip — `jupytext` does **not** correctly parse the Databricks `# MAGIC` / `# COMMAND ----------` format. Either edit the `.ipynb` directly, or upload to Databricks and use `databricks workspace export --format JUPYTER` to get a clean `.ipynb` back.

## Verification before pushing

1. Redaction grep above returns no hits.
2. `python3 -c "import json; nb=json.load(open('genie-observability.ipynb')); print(len(nb['cells']))"` returns 18.
3. Run the notebook end-to-end against a real Genie space and confirm both Delta tables populate.
