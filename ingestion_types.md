# File Ingestion Types: Batch, Incremental Batch, Streaming

Study notes for the Databricks Certified Data Engineer Associate exam (guide dated August 6, 2026).
Sources were checked on docs.databricks.com on 2026-12-24.

## Key terms

- **Incremental** = only new data is processed. `COPY INTO`, Auto Loader and streaming tables are all incremental.
- **Streaming** = the work is done by a Structured Streaming query, which has a source, a checkpoint and a trigger. Only Auto Loader and streaming tables are streaming.
- The ingestion course uses three categories: "batch, incremental batch, and streaming ingestion." ([course page](https://www.databricks.com/training/catalog/data-ingestion-with-lakeflow-connect-2963))

| Method | Category | Remembers loaded files? |
|---|---|---|
| CTAS with `read_files` (no `STREAM`) | Batch | No. Re-reads every file on each run |
| `COPY INTO` | Incremental batch | Yes. Skips files already loaded |
| Streaming table with `STREAM read_files`, or Auto Loader | Streaming (incremental) | Yes, via a checkpoint |

```mermaid
flowchart TD
    A[Load files with SQL] --> B{STREAM keyword?}
    B -- No --> C["read_files batch (CTAS)<br/>re-reads all files"]
    B -- Yes --> D["Streaming table<br/>Auto Loader source (cloudFiles)<br/>new files only"]
    A --> E["COPY INTO<br/>batch command, skips loaded files"]
```

---

## 1. `read_files`: batch or streaming

The `STREAM` keyword decides which one. "`read_files` leverages Auto Loader when used in a streaming table query. You must use the `STREAM` keyword with `read_files`." ([read_files](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files))

### Batch (no `STREAM`)

```sql
CREATE OR REPLACE TABLE main.bronze.orders AS
SELECT *, _metadata.file_path AS source_file
FROM read_files('/Volumes/main/landing/raw/orders/', format => 'json');
```

- Reads **all** files under the path on every run.
- Without a schema, it infers one by reading all the files, unless a `LIMIT` is used.
- Infers real column types by default (`inferColumnTypes` = `true`).
- Suits one-off loads, exploration and small folders.

### Streaming (`STREAM`, inside a streaming table)

```sql
CREATE OR REFRESH STREAMING TABLE main.bronze.orders
AS SELECT *, _metadata.file_path AS source_file
FROM STREAM read_files('/Volumes/main/landing/raw/orders/', format => 'json');
```

- Reads files through Auto Loader (the `cloudFiles` streaming source), so each refresh processes only new files.
- Supports the streaming options: `includeExistingFiles`, `maxFilesPerTrigger`, `schemaEvolutionMode`, `allowOverwrites`.
- No `schemaLocation` is needed inside a streaming table (see below).
- Infers the schema from a sample and can evolve it as new data arrives.

#### Why no `schemaLocation` (or checkpoint) is needed in a streaming table
- Every streaming table is owned and updated by a **pipeline**. If you create one outside a Lakeflow pipeline (for example in the SQL editor), Databricks creates a system-managed pipeline for it. It appears under **Jobs & Pipelines > System Managed** with type `MV/ST pipeline`. ([Streaming tables](https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables))
- Pipelines manage Auto Loader's state for you: "If you use Lakeflow pipelines, Databricks manages schema location and other checkpoint information automatically." ([Auto Loader schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema))
- When you call Auto Loader **directly** in Python, no pipeline is involved, so you must give both `cloudFiles.schemaLocation` and `checkpointLocation` yourself (see the example below).

#### Does Auto Loader create a pipeline?
No. **Auto Loader itself never creates a pipeline. A streaming table does.** Every streaming table is "owned and updated by a single pipeline". ([Streaming tables](https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables))

| How you use Auto Loader | Pipeline? | Who manages the schema location and checkpoint |
|---|---|---|
| Python `spark.readStream.format("cloudFiles")` writing with `.toTable(...)` | No. A plain streaming query on your compute | You (`cloudFiles.schemaLocation`, `checkpointLocation`) |
| `CREATE STREAMING TABLE ... FROM STREAM read_files(...)` in the SQL editor | Yes. Databricks creates a system-managed pipeline (type `MV/ST pipeline`) | The pipeline |
| Inside a Lakeflow pipeline you define | Yes. Your own pipeline (type `ETL pipeline`) | The pipeline |

- Streaming tables are supported only in Lakeflow pipelines and in Databricks SQL with Unity Catalog. ([CREATE STREAMING TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table))
- To check: after creating a streaming table in the SQL editor, open **Jobs & Pipelines > System Managed** and the generated pipeline appears there. After running the Python example, no new pipeline appears.

### Python: Auto Loader called directly

Run this in a Databricks notebook. The paths are placeholders.

```python
source_path = "/Volumes/main/landing/raw/orders/"
# Keep the checkpoint outside the source folder.
checkpoint_path = "/Volumes/main/landing/checkpoints/orders/"

(spark.readStream
    .format("cloudFiles")                                   # Auto Loader source
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", checkpoint_path)   # stores the inferred schema and its changes
    .load(source_path)
  .writeStream
    .option("checkpointLocation", checkpoint_path)          # records which files were processed
    .trigger(availableNow=True)                             # process all new files, then stop
    .toTable("main.bronze.orders"))
```

- `cloudFiles.schemaLocation` turns on schema inference and evolution. The docs allow it to be the same directory as `checkpointLocation`. ([Auto Loader schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema))
- The checkpoint stores file metadata in RocksDB, which is how files are processed exactly once and a restart continues where it stopped. ([What is Auto Loader?](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/))
- `trigger(availableNow=True)` processes everything new and then stops. Run it from a Lakeflow Job on a schedule or a file arrival trigger. ([File arrival triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers))
- Each Auto Loader stream needs its own checkpoint, even when several streams write to the same table. ([Auto Loader schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema))
- JSON columns are inferred as `STRING` by default. To get real types, add `.option("cloudFiles.inferColumnTypes", "true")`. ([Auto Loader schema](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema))

**Common confusions**

- "Auto Loader" is not a separate `read_files` mode or an engine. It is a Structured Streaming source called `cloudFiles`, which `read_files` uses when you add `STREAM`. The engine is Spark Structured Streaming. In Python you call it directly with `spark.readStream.format("cloudFiles")`. ([What is Auto Loader?](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/))
- Streaming doesn't mean running nonstop. A streaming table can be refreshed on a schedule and still processes only new files.
- **Unverified:** the streaming options table says JSON columns are inferred as strings by default, which matches Auto Loader. I couldn't find a docs sentence stating that `inferColumnTypes` changes in streaming mode. Check the [read_files options](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files) or test it with `DESCRIBE`.

---

## 2. `COPY INTO`: incremental batch

### How it tracks loaded files
- It is retryable and idempotent: "Files in the source location that have already been loaded are skipped." ([COPY INTO reference](https://docs.databricks.com/aws/en/sql/language-manual/delta-copy-into))
- Files that were **modified** after loading are still skipped.
- `COPY_OPTIONS ('force' = 'true')` turns off tracking and reloads everything. The default is `false`. Use with care, because it can create duplicates.
- Corrupt files skipped with `ignoreCorruptFiles` are **not** tracked, so they can be loaded later. Use `VALIDATE` to find them. ([COPY INTO examples](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/examples))
- On Databricks Runtime 15.2 and above, `VACUUM` cleans up unreferenced metadata files created by `COPY INTO`. ([Get started with COPY INTO](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/))
- **Unverified:** the docs don't say where the list of loaded files is stored. The `VACUUM` note suggests it is kept with the target table, which would mean a **new** target table loads all files again. This is my inference, not a docs statement; test it in Free Edition.

### Why it is not a stream
`COPY INTO` is a single SQL command: it starts, loads new files, commits once and ends. A stream is a Structured Streaming query with a source, a checkpoint and a trigger, processed in micro-batches or real-time mode. ([Structured Streaming concepts](https://docs.databricks.com/aws/en/structured-streaming/concepts))

| | Structured Streaming (Auto Loader, `STREAM read_files`) | `COPY INTO` |
|---|---|---|
| What it is | A streaming query | A single SQL command |
| How it runs | Micro-batches (default) or real-time mode | Once per call |
| Keeps running? | Yes; continuous, or `availableNow` to stop when caught up | No. Something outside must call it again (for example a Lakeflow Job) |
| Progress state | Checkpoint location (RocksDB), exactly-once | No checkpoint; tracked by `COPY INTO` itself |
| Finding new files | Directory listing or file notification | The reference lists no file notification option |
| Turning off tracking | Use a new checkpoint | `'force' = 'true'` |
| Modified files with the same name | Not reprocessed by default (`allowOverwrites` = `false`) | Skipped |

IBM i comparison: `COPY INTO` is like a scheduled batch job with a log of files it already processed. A stream is like a job that watches for new arrivals and processes them in small chunks with its own restart point.

---

## 3. Choosing a method (exam guidance)

- **Streaming tables** are recommended over `COPY INTO` for "a more scalable and robust file ingestion experience." ([COPY INTO](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/))
- **Auto Loader** is recommended over `COPY INTO` for directories with a very large number of files. ([COPY INTO reference](https://docs.databricks.com/aws/en/sql/language-manual/delta-copy-into))
- **`COPY INTO`** fits SQL users loading moderate volumes on a schedule.
- **CTAS with `read_files`** fits one-off or small loads where reloading everything is acceptable.

The comparison tables in these notes are my own summaries of the pages cited. The docs don't contain a single side-by-side table like these.
