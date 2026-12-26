# Practice Questions – Set 2

Databricks Certified Data Engineer Associate (exam guide dated August 6, 2026).
Scope: self-paced courses **Data Ingestion with Lakeflow Connect** and **Deploy Workloads with Lakeflow Jobs**. This set covers course topics not covered in [questions1.md](questions1.md).
Answers: see [answers2.md](answers2.md).

---

**Q1.** A nightly job runs the following statement. The folder holds two years of JSON files and receives about 100 new files per day.

```sql
CREATE OR REPLACE TABLE main.bronze.orders AS
SELECT * FROM read_files('/Volumes/main/landing/raw/orders/', format => 'json');
```

Which statement is true?

- A. Each run reads only the files that arrived since the previous run
- B. Each run reads every file in the folder again and rewrites the table
- C. The second run fails because the table already exists
- D. Each run appends the new rows and keeps the existing rows

**Q2.** Which of the following statements fails?

- A. `CREATE TABLE t AS SELECT id, name FROM s;`
- B. `CREATE TABLE t (id INT, name STRING) AS SELECT id, name FROM s;`
- C. `CREATE OR REPLACE TABLE t AS SELECT id, name FROM s;`
- D. `CREATE TABLE IF NOT EXISTS t AS SELECT id, name FROM s;`

**Q3.** A bronze table has grants for several groups and a column mask on one column. The data engineer must rebuild the table from a new query. Which approach does Databricks recommend so that the table history, grants and column mask are kept?

- A. `DROP TABLE`, then `CREATE TABLE ... AS SELECT`
- B. Rename the old table, create the new one with CTAS, then drop the old one
- C. `CREATE OR REPLACE TABLE ... AS SELECT`
- D. `CREATE TABLE IF NOT EXISTS ... AS SELECT`

**Q4.** A data engineer runs `SELECT * FROM read_files('/Volumes/main/landing/raw/orders/')` and wants each bronze row to record which source file it came from, but no file path appears in the result. What should they do?

- A. Set `includeExistingFiles => true`
- B. Add the option `format => 'binaryFile'`
- C. Use `input_file_name()`, because `read_files` has no file metadata
- D. Select `_metadata.file_path` explicitly, because `_metadata` is not included in `SELECT *`

**Q5.** The same JSON files are loaded twice: once with CTAS over `read_files`, and once with an Auto Loader stream using default options. In the CTAS table, `amount` is `BIGINT`; in the Auto Loader table, it is `STRING`. Why?

- A. `read_files` infers column types by default (`inferColumnTypes` is `true`), while Auto Loader infers JSON columns as strings by default
- B. CTAS always casts numeric-looking strings to `BIGINT`
- C. Auto Loader can't read numeric JSON values
- D. `read_files` uses the Delta table's existing schema

**Q6.** A data engineer gets a permission error when running `read_files` on `/Volumes/main/landing/raw`. Which privilege on the volume do they need?

- A. `SELECT`
- B. `READ VOLUME`
- C. `READ FILES`
- D. `MODIFY`

**Q7.** Column `raw` in table `store_data` is a `STRING` that contains JSON such as `{"store":{"bicycle":{"price":19.95,"color":"red"}}}`. Which expression returns the bicycle price as a `DOUBLE`?

- A. `raw.store.bicycle.price`
- B. `raw->store->bicycle->price`
- C. `raw:store.bicycle.price::double`
- D. `CAST(raw['store']['bicycle']['price'] AS DOUBLE)`

**Q8.** Using the same `raw` column, `SELECT raw:store.bicycle FROM store_data` returns `{"price":19.95,"color":"red"}`. What is the data type of that result, and how do you turn it into a struct?

- A. `STRUCT`, so no conversion is needed
- B. `MAP<STRING,STRING>`, so use `map_values()`
- C. `VARIANT`, so use `variant_get()`
- D. `STRING`, so use `from_json(raw:store.bicycle, 'price double, color string')`

**Q9.** Table `orders` has a column `items ARRAY<STRUCT<sku:STRING, qty:INT>>`. Some orders have `items = NULL`. The silver table needs one row per item, **and** orders with a NULL array must still appear once, with NULL item values. Which function should be used?

- A. `explode`
- B. `explode_outer`
- C. `flatten`
- D. `posexplode`

**Q10.** Two vendors deliver files to two different folders. Two Auto Loader streams load both folders into the same bronze table. How should checkpoints be configured?

- A. Each stream needs its own separate checkpoint location
- B. Both streams must share one checkpoint location so files aren't loaded twice
- C. No checkpoint is needed when writing to a Delta table
- D. Use the target table's location as the checkpoint for both streams

**Q11.** A `MERGE INTO` from a staging table into a silver table fails with `DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE`. What is the cause, and what is the fix?

- A. More than one source row matches the same target row. Deduplicate the source first, for example by keeping the latest row per key
- B. The target table has duplicate keys. Run `OPTIMIZE` on the target
- C. The `ON` condition uses more than one column. Use a single key column
- D. `WHEN NOT MATCHED` is missing. Add an `INSERT *` clause

**Q12.** What does this statement do to the target table?

```sql
MERGE INTO silver.customers t
USING staging.customers s
ON t.customer_id = s.customer_id
WHEN NOT MATCHED BY SOURCE THEN DELETE;
```

- A. Deletes source rows that are not in the target
- B. Inserts source rows that are not in the target
- C. Deletes target rows that have no matching row in the source
- D. Deletes target rows that do have a matching row in the source

**Q13.** A workspace admin uses Partner Connect to try a new data ingestion partner tool. Which Databricks resources may Partner Connect create on the admin's behalf?

- A. A new Databricks workspace dedicated to the partner
- B. A Lakeflow Connect managed connector pipeline
- C. A Unity Catalog storage credential and external location
- D. A SQL warehouse, a service principal and a personal access token

**Q14.** A data ingestion partner connected through Partner Connect has created tables in the workspace. Analysts report that they can't see these tables. What is the most likely reason, and what is the fix?

- A. Partner tables are always hidden. Re-create them with CTAS
- B. The tables are owned by the partner's service principal and, by default, only it and workspace admins can access them. Use `GRANT` to give the analysts access
- C. Partner tables are stored outside Unity Catalog. Use Lakehouse Federation
- D. The analysts need the `USE MARKETPLACE ASSETS` privilege

**Q15.** A data engineer gets a **free, instantly available** dataset from Databricks Marketplace in a Unity Catalog-enabled workspace. Which statement is correct?

- A. The data is copied into a new managed schema that anyone in the workspace can update
- B. The data appears as a read-only catalog that the requester owns, and the requester can grant read access (for example `SELECT`) to team members
- C. The data must be loaded with `COPY INTO` before it can be queried
- D. The requester must pay the provider through Databricks Marketplace before access is granted

**Q16.** A team is putting a notebook task into production in a Lakeflow Job. The workspace is enabled for Unity Catalog and serverless compute. They want minimal compute management. Which compute does Databricks recommend for this task?

- A. A classic all-purpose cluster shared with the development team
- B. A serverless SQL warehouse
- C. Serverless compute for jobs
- D. A single-node classic cluster

**Q17.** A job has four tasks that all use the same classic job cluster. Which statement is correct?

- A. Other jobs in the workspace can attach to this cluster to save start-up time
- B. Libraries for all tasks must be declared in the shared job cluster's configuration
- C. The cluster starts when the job is created and runs until it is deleted
- D. The cluster is scoped to a single job run. It starts with the first task that uses it and terminates after the last one finishes

**Q18.** An orchestration job must call three existing jobs (ingest, transform, publish) instead of copying their tasks. Which statement about the **Run Job** task is correct?

- A. A Run Job task can pass job parameters that override the target job's defaults
- B. Job A may run Job B through a Run Job task while Job B also runs Job A
- C. A Run Job task can only trigger jobs in other workspaces
- D. A Run Job task must be nested inside a For each task

**Q19.** A Python notebook task named `ingest` calls `dbutils.jobs.taskValues.set(key="row_count", value=n)`. A downstream **SQL** task needs this value. What does Databricks recommend?

- A. Call `dbutils.jobs.taskValues.get()` inside the SQL query
- B. Pass it as a task parameter using the dynamic value reference `{{tasks.ingest.values.row_count}}`
- C. Write the value to a temporary view in the notebook and read it from the SQL task
- D. Task values can't be passed to SQL tasks

**Q20.** In a multi-task job run, task A succeeded, task B failed, and task C (which depends on B) was marked `Upstream failed`. The engineer fixes B's notebook. What is the most efficient way to finish the run?

- A. Click **Run now** to run the whole job again
- B. Run B's notebook interactively, then mark the run as successful
- C. Use **Repair run** to re-run only B and C, using the current task settings
- D. Clone the job and run the clone
