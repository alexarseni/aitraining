# Practice Questions – Set 1

Databricks Certified Data Engineer Associate (exam guide dated August 6, 2026).
Scope: self-paced courses **Data Ingestion with Lakeflow Connect** and **Deploy Workloads with Lakeflow Jobs**.
Answers: see [answers.md](answers.md).

---

**Q1.** A scheduled job runs a `COPY INTO` statement every hour against the same Unity Catalog volume path. One run fails halfway and the job is re-run. What happens to files that were already loaded successfully?

- A. They are loaded again, creating duplicates, unless `force = true` is removed
- B. They are skipped. `COPY INTO` is idempotent and loads only files it has not loaded before
- C. The statement fails because the target table is locked
- D. They are reloaded only if their modification timestamp changed

**Q2.** A data engineer wants to use `COPY INTO` with a target table that has no schema defined yet, so the schema is inferred from JSON files. Which approach works?

- A. `CREATE TABLE ... ;` then `INSERT INTO` from `read_files()` to set the schema first
- B. Create an empty table with `CREATE TABLE IF NOT EXISTS`, then run `COPY INTO` with `'mergeSchema' = 'true'` in `COPY_OPTIONS`
- C. `COPY INTO` requires a fully defined schema, so schema inference is not possible
- D. Create the table with `LOCATION` pointing to the source folder

**Q3.** Which Auto Loader option, when set, enables schema inference and schema evolution?

- A. `checkpointLocation`
- B. `cloudFiles.inferColumnTypes`
- C. `cloudFiles.schemaLocation`
- D. `cloudFiles.schemaEvolutionMode = 'none'`

**Q4.** Auto Loader reads JSON files without a provided schema and with default options. What data type is inferred for the column `amount`, which has numeric values?

- A. `DOUBLE`
- B. `DECIMAL(38,18)`
- C. `STRING`
- D. `BIGINT`

**Q5.** An Auto Loader stream uses the default schema evolution mode. A new column appears in incoming files. What happens?

- A. The new column is silently dropped
- B. The stream fails with `UnknownFieldException` after adding the column to the schema. Restarting the stream resumes with the new schema
- C. The new column is written to `_rescued_data` and the stream continues
- D. The stream continues and widens existing column types automatically

**Q6.** A team wants Auto Loader to **never fail** because of schema changes and **never change** the table schema, but still keep any unexpected columns for later review. Which `cloudFiles.schemaEvolutionMode` should they use?

- A. `addNewColumns`
- B. `failOnNewColumns`
- C. `rescue`
- D. `none`

**Q7.** A data engineer passes an explicit schema with `.schema(...)` to an Auto Loader stream and does not set `cloudFiles.schemaEvolutionMode`. What is the effective schema evolution mode?

- A. `addNewColumns`
- B. `rescue`
- C. `none`
- D. `failOnNewColumns`

**Q8.** Which kinds of data does Auto Loader place in the `_rescued_data` column? (Choose the best answer.)

- A. Only fully corrupt or malformed records
- B. Data for columns missing from the schema, data with type mismatches, and data with case mismatches, stored as a JSON blob that includes the source file path
- C. Only records rejected by Delta constraints
- D. Duplicate records detected across micro-batches

**Q9.** For most new Auto Loader workloads on Unity Catalog external locations, which file detection approach does Databricks recommend?

- A. Directory listing mode, because it needs no permissions
- B. File notification mode using file events on the external location
- C. Polling with a `Trigger.ProcessingTime("1 second")`
- D. Listing files manually with `dbutils.fs.ls` before each run

**Q10.** A team must ingest Salesforce objects into Unity Catalog tables with incremental loads and automatic schema evolution, while keeping long-term maintenance to a minimum. Which option fits best?

- A. A custom notebook calling the Salesforce REST API on a schedule
- B. A Lakeflow Connect managed (fully-managed) connector for Salesforce
- C. Auto Loader on a CSV export folder
- D. Lakehouse Federation to query Salesforce live

**Q11.** According to Databricks guidance on choosing an ingestion layer, where should a team start?

- A. A DIY connector, for maximum control
- B. The most managed layer, dropping to a lower layer only if it doesn't meet the requirements
- C. Structured Streaming in every case
- D. Partner tools first, then Databricks tools

**Q12.** A data engineer wants to configure a file arrival trigger on a Lakeflow Job. Which storage location is supported?

- A. Any DBFS path
- B. A path containing a wildcard such as `/landing/*.json`
- C. A Unity Catalog volume or external location, or a subpath of one
- D. A managed location of a Unity Catalog schema

**Q13.** A vendor drops files in bursts: about 20 files within roughly 30 seconds, then nothing for several minutes. The team wants **one job run per burst**, starting only after the burst has fully landed. Which file arrival trigger setting should they configure?

- A. Minimum time between triggers in seconds = 30
- B. Wait after last change in seconds = 60
- C. Maximum concurrent runs = 1
- D. A scheduled trigger every 5 minutes

**Q14.** A job has a table update trigger on `cat.sales.orders`, but it never runs, even though the table is being updated. What is a likely cause?

- A. Table update triggers only work on external tables
- B. The job's **Run as** principal lacks `SELECT` on the table (or `USE CATALOG`/`USE SCHEMA`)
- C. Table update triggers require a continuous trigger as well
- D. The table has more than 10 columns

**Q15.** A job has a `cleanup` task that must run after its upstream tasks finish, **whether they succeeded or failed**. Which **Run if** option should be set?

- A. All succeeded
- B. None failed
- C. All done
- D. At least one succeeded

**Q16.** A `notify_oncall` task should run only if **any** upstream task fails. Which Run if option should be used, and what is the task's status when no upstream task fails?

- A. All failed, and the status is `Upstream failed`
- B. At least one failed, and the status is `Excluded`
- C. None failed, and the status is `Skipped`
- D. All done, and the status is `Succeeded`

**Q17.** An If/else condition task compares a task value `{{tasks.check.values.ratio}}` (value `12.0`) to `12`. Which statement is correct?

- A. `12.0 == 12` is true because both are numeric
- B. `12.0 == 12` is false, because `==` does a string comparison. `12.0 >= 12` is true, because `>=` does a numeric comparison
- C. Both comparisons fail because task values can't be numbers
- D. Both comparisons are true

**Q18.** A team wants to run the same ingestion notebook for 30 source tables, with up to 5 running at a time. Which configuration is correct?

- A. A For each task with a JSON array of table names as Inputs, Concurrency = 5, and the nested notebook reading `{{input}}`
- B. A For each task containing another For each task, with Concurrency = 30
- C. Thirty notebook tasks, with the job's maximum concurrent runs set to 5
- D. An If/else task that loops until a counter reaches 30

**Q19.** A task is configured with **Timeout = 30 minutes** and **Retries = 2**. How is the timeout applied?

- A. 30 minutes total across all attempts
- B. To each attempt, including each retry
- C. Only to the first attempt
- D. Retries are disabled when a timeout is set

**Q20.** A team wants a job to start as soon as an upstream table is updated, with a **daily scheduled run as a backup**. Which statement is correct?

- A. A job can have only one trigger
- B. A job can combine a table update trigger and a scheduled trigger. Either one can start a run
- C. Use a continuous trigger plus a scheduled trigger
- D. A scheduled trigger can't be combined with any data-driven trigger
