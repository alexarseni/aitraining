# Answers – Set 1

Answer key for [questions1.md](questions1.md). Sources were checked on docs.databricks.com on 2026-12-23.

| # | Ans | Exam section | Why | Source |
|---|-----|--------------|-----|--------|
| 1 | B | S2 – Ingestion (COPY INTO) | `COPY INTO` is retriable and idempotent. Files already loaded are skipped. | [copy-into](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/) |
| 2 | B | S2 | An empty placeholder table plus `mergeSchema` in `COPY_OPTIONS` infers the schema. `INSERT`/`MERGE` aren't supported on schemaless tables. | [copy-into](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/) |
| 3 | C | S2 – Auto Loader | Setting `cloudFiles.schemaLocation` enables inference and evolution. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 4 | C | S2 | JSON, CSV and XML columns are inferred as strings unless `cloudFiles.inferColumnTypes = true`. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 5 | B | S2 + S4 | Default `addNewColumns` fails the stream, then resumes on restart. Databricks recommends running these streams in Lakeflow Jobs so they restart automatically. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 6 | C | S2 | `rescue` never evolves the schema, never fails, and puts new columns in the rescued data column. `none` ignores new columns unless `rescuedDataColumn` is set. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 7 | C | S2 | With a provided schema the default is `none`. `addNewColumns` isn't allowed then, except when the schema is given as schema hints. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 8 | B | S2 (+ S3 data quality) | The rescued data column holds missing-column, type-mismatch and case-mismatch data as JSON with the file path. | [auto-loader/schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| 9 | B | S2 | File notification with file events is recommended. Directory listing is the default but less scalable. | [file-detection-modes](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes) |
| 10 | B | S2 – choosing ingestion | Managed connectors handle authentication, CDC, retries and schema evolution. Salesforce is listed as a SaaS connector. | [ingestion/overview](https://docs.databricks.com/aws/en/ingestion/overview) |
| 11 | B | S2 | The docs say: "Databricks recommends starting with the most managed layer." | [ingestion/overview](https://docs.databricks.com/aws/en/ingestion/overview) |
| 12 | C | S4 – Triggers | The location must be a UC volume or external location (or a subpath). Wildcards and managed locations aren't allowed. | [file-arrival-triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers) |
| 13 | B | S4 | "Wait after last change" debounces: each new file resets the timer. "Minimum time between triggers" is a cooldown after a run. | [file-arrival-triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers) |
| 14 | B | S4 (+ S7) | The Run-as principal needs `SELECT` (plus `USE CATALOG`/`USE SCHEMA`). Otherwise the trigger fails to evaluate. | [trigger-table-update](https://docs.databricks.com/aws/en/jobs/trigger-table-update) |
| 15 | C | S4 – Control flow | "All done" runs regardless of upstream outcome. | [run-if](https://docs.databricks.com/aws/en/jobs/run-if) |
| 16 | B | S4 (+ S6 monitoring) | If the "At least one failed" condition isn't met, the task is marked `Excluded`. | [run-if](https://docs.databricks.com/aws/en/jobs/run-if) |
| 17 | B | S4 | `==`/`!=` compare as strings. `>`, `>=`, `<`, `<=` compare as numbers. | [if-else](https://docs.databricks.com/aws/en/jobs/if-else) |
| 18 | A | S4 – Looping | For each takes a JSON array, the nested task uses `{{input}}`, Concurrency defaults to 1, and a For each can't be nested inside another. | [for-each](https://docs.databricks.com/aws/en/jobs/for-each) |
| 19 | B | S4 (+ S6) | "If you configure both Timeout and Retries, the timeout applies to each retry." | [configure-task](https://docs.databricks.com/aws/en/jobs/configure-task) |
| 20 | B | S4 | A job can have up to 5 triggers, and any active trigger can start a run. Continuous can't be combined with other triggers. (Multiple triggers may need to be enabled by a workspace admin under Previews.) | [triggers](https://docs.databricks.com/aws/en/jobs/triggers) |

**Coverage:** Section 2: 11 questions, Section 4: 12, Section 6: 3, Section 3: 1, Section 7: 1. Some questions count toward more than one section.

## Caveats

- I couldn't open the Databricks Academy course content, so these questions are based on the docs topics that match the course titles and the exam objectives.
- I couldn't find the guide's term "standard connectors" on the Lakeflow Connect overview page. Check [What is Lakeflow Connect?](https://docs.databricks.com/aws/en/ingestion/overview) yourself.
- The docs now say "Lakeflow pipelines"; the exam guide says "Lakeflow Declarative Pipelines". They refer to the same product.
- Features marked Beta in the docs (job-completion triggers, SQL conditions on triggers) were left out.
