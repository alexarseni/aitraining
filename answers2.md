# Answers – Set 2

Answer key for [questions2.md](questions2.md). Sources were checked on docs.databricks.com on 2026-12-24.

| # | Ans | Exam section | Why | Source |
|---|-----|--------------|-----|--------|
| 1 | B | S2 – Ingestion (CTAS) | `CREATE OR REPLACE` overwrites the table with exactly what the query returns. `read_files` in a batch query doesn't track which files were already loaded, unlike `COPY INTO` or Auto Loader. | [CREATE TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-table-using) |
| 2 | B | S2 / S3 | "When you specify a query you must not also specify a `table_specification`." The schema comes from the query. `IF NOT EXISTS` with `AS` is allowed. | [CREATE TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-table-using) |
| 3 | C | S2 (+ S7) | `REPLACE` keeps table history, grants, row filters and column masks. Databricks strongly recommends it over drop and re-create. | [CREATE TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-table-using) |
| 4 | D | S2 – Metadata columns | `_metadata` (`file_path`, `file_name`, `file_size`, `file_modification_time`, ...) isn't in `SELECT *` and must be selected explicitly. | [read_files](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files) |
| 5 | A | S2 | `read_files` defaults to `inferColumnTypes = true`, "the opposite of the default behavior of Auto Loader". | [read_files](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files) |
| 6 | B | S2 (+ S7) | `read_files` needs `READ VOLUME` on a volume, or `READ FILES` on an external location. | [read_files](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files) |
| 7 | C | S2 – Semi-structured JSON | For JSON strings, use `<column>:<path>` with dot notation, and `::` to cast to a basic type. | [Query JSON strings](https://docs.databricks.com/aws/en/semi-structured/json) |
| 8 | D | S2 / S3 | The `:` operator returns strings. Use `from_json` to cast nested results to structs or arrays. | [Query JSON strings](https://docs.databricks.com/aws/en/semi-structured/json) |
| 9 | B | S3 – Flattening | `explode` produces no rows for a NULL collection. `explode_outer` returns one row with NULLs. | [explode](https://docs.databricks.com/aws/en/sql/language-manual/functions/explode) |
| 10 | A | S2 – Auto Loader | "Each Auto Loader ingestion workload requires a separate streaming checkpoint." The checkpoint (RocksDB) is what gives exactly-once processing. | [Auto Loader schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema), [What is Auto Loader?](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/) |
| 11 | A | S2 / S3 – MERGE | A merge is ambiguous when several source rows match one target row. Preprocess the source so each key appears only once. | [MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into) |
| 12 | C | S3 | `WHEN NOT MATCHED BY SOURCE` acts on target rows that have no match in the source. `WHEN NOT MATCHED [BY TARGET]` inserts source rows. | [MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into) |
| 13 | D | S2 – Partner Connect | Partner Connect provisions a SQL warehouse, a service principal and a personal access token, and passes the details to the partner. | [Partner Connect](https://docs.databricks.com/aws/en/partner-connect/) |
| 14 | B | S2 (+ S7) | Tables created by Data Ingestion partners are owned by the partner's service principal. Only it and workspace admins can access them until you `GRANT` access. | [Partner Connect](https://docs.databricks.com/aws/en/partner-connect/) |
| 15 | B | S2 – Marketplace | Marketplace uses OpenSharing. Datasets arrive as a read-only catalog owned by the requester, who can grant read operations (`SELECT`, `DESCRIBE`, `SHOW`). No payments go through Databricks Marketplace itself. | [Marketplace consumer](https://docs.databricks.com/aws/en/marketplace/get-started-consumer) |
| 16 | C | S1 / S4 – Compute | Serverless jobs is the recommended compute for notebook tasks. All-purpose compute isn't recommended for production jobs. SQL warehouses are for SQL and dbt tasks. | [Configure compute for jobs](https://docs.databricks.com/aws/en/jobs/compute) |
| 17 | D | S4 (+ S1) | A shared job cluster starts with the first task that uses it, terminates after the last, and is scoped to one run. Libraries can't be declared in the shared cluster config. | [Configure compute for jobs](https://docs.databricks.com/aws/en/jobs/compute) |
| 18 | A | S4 – Modular orchestration | Job parameters are pushed down and can override the target job's defaults. Circular dependencies and nesting of more than three Run Job tasks aren't supported. | [Run Job task](https://docs.databricks.com/aws/en/jobs/tasks/run-job) |
| 19 | B | S4 | `dbutils.jobs.taskValues` works only in Python notebooks. Databricks recommends dynamic value references (`{{tasks.<task>.values.<key>}}`) in task parameters, which work for any task that supports parameters. | [Task values](https://docs.databricks.com/aws/en/jobs/task-values) |
| 20 | C | S4 / S6 – Error handling | Repair run re-runs only unsuccessful tasks and their dependents, using the current job and task settings. It needs two or more tasks, and each task re-runs from the start, so tasks should be idempotent. | [Repair job failures](https://docs.databricks.com/aws/en/jobs/repair-job-failures) |

**Coverage:** Section 2: 15 questions, Section 3: 6, Section 4: 5, Section 7: 3, Section 1: 2, Section 6: 1. Some questions count toward more than one section.

## Caveats

- These questions are based on the public course descriptions ([Data Ingestion with Lakeflow Connect](https://www.databricks.com/training/catalog/data-ingestion-with-lakeflow-connect-2963), [Deploy Workloads with Lakeflow Jobs](https://www.databricks.com/training/catalog/deploy-workloads-with-lakeflow-jobs-1365)) and the docs. I couldn't open the course content itself.
- The main Marketplace page returned "Forbidden"; Q15 is based on the consumer page linked above.
- The `explode` docs say that calling it in the `SELECT` list is deprecated in Databricks Runtime 12.2 LTS and above; call it as a table reference (`FROM explode(...)` or `LATERAL`) instead.
