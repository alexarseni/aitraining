# Databricks Compute

Study notes for the Databricks Certified Data Engineer Associate exam (guide dated August 6, 2026), Section 1: "Understand Databricks Platform's compute services, including their characteristics, limitations, and cost models, and select the most suitable option for each workload use case."
Sources were checked on docs.databricks.com on 2026-12-26 (AWS docs pages).

Databricks has three families of compute: **serverless**, **classic** and **SQL warehouses**. ([Compute overview](https://docs.databricks.com/aws/en/compute/))

```mermaid
flowchart TD
    C[Databricks compute] --> S[Serverless<br/>Databricks-managed]
    C --> K[Classic<br/>you configure it]
    C --> W[SQL warehouses]
    S --> S1[Serverless notebooks]
    S --> S2[Serverless jobs]
    S --> S3[Serverless pipelines]
    K --> K1[All-purpose compute<br/>interactive]
    K --> K2[Jobs compute<br/>per job run]
    K --> K3[Instance pools<br/>faster start]
    W --> W1[Serverless]
    W --> W2[Pro]
    W --> W3[Classic]
```

---

## 1. Serverless compute

Databricks provisions and manages the machines in **its own** cloud account (the serverless compute plane). You choose no machine types, and it starts and scales quickly with little idle time. ([Serverless compute](https://docs.databricks.com/aws/en/compute/serverless/))

| Type | Used for | Docs |
|---|---|---|
| Serverless notebooks | Interactive Python and SQL in notebooks | [Serverless notebooks](https://docs.databricks.com/aws/en/compute/serverless/notebooks) |
| Serverless jobs | Lakeflow Jobs tasks (notebook, Python script, wheel, JAR, dbt CLI) | [Serverless jobs](https://docs.databricks.com/aws/en/jobs/run-serverless-jobs) |
| Serverless pipelines | Lakeflow pipelines (streaming tables, materialized views) | [Serverless pipelines](https://docs.databricks.com/aws/en/ldp/serverless) |

- **Requires Unity Catalog.** Available by default in UC-enabled workspaces.
- **Versionless:** always runs the latest runtime, and Databricks upgrades it automatically.
- **Performance modes** for jobs and pipelines:
  - *Performance-optimized* (the default for new jobs) is faster.
  - *Standard* is cheaper for scheduled batch work that can tolerate more latency.

  ([Performance modes](https://docs.databricks.com/aws/en/compute/serverless/performance-modes))
- **Limitations:**
  - Streaming must use a bounded trigger such as `availableNow`; default or time-interval triggers aren't supported.
  - Install libraries through **environments**.
  - Only Lakehouse Federation sources are supported for custom data sources.

  ([Serverless limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations), [Configure compute for jobs](https://docs.databricks.com/aws/en/jobs/compute))
- **Cost tracking:** use the `system.billing.usage` system table. Charges can take up to 24 hours to appear. ([Serverless FAQ](https://docs.databricks.com/aws/en/compute/serverless/))

## 2. Classic compute

Machines run in **your** cloud account, and you set the size, workers, runtime version and so on. ([Classic compute overview](https://docs.databricks.com/aws/en/compute/use-compute), [Configure compute](https://docs.databricks.com/aws/en/compute/configure))

### All-purpose vs jobs compute

| | All-purpose compute | Jobs compute |
|---|---|---|
| Purpose | Interactive development and exploration, shared by users | Running Lakeflow Jobs tasks |
| Lifetime | Runs until stopped or auto-terminated | Starts with the run and ends when the run finishes |
| Production jobs? | **Not recommended** | Yes |
| Sharing | Many users and notebooks | Can be shared by tasks **within one run** only |

([Configure compute for jobs](https://docs.databricks.com/aws/en/jobs/compute))

### Access modes (all classic compute, not only jobs)

| Mode | What it is | Notes |
|---|---|---|
| **Standard** (recommended) | Multi-user and cost-effective. **Lakeguard** keeps users isolated from each other | Not supported: Databricks Runtime ML, GPUs, R, RDD APIs, Spark Submit tasks, Hive UDFs |
| **Dedicated** | Assigned to one user or one group | Use when you need something standard mode doesn't support |

- Access modes apply to both all-purpose and jobs compute. Serverless and SQL warehouses don't offer this setting.
- "If you are using classic compute, Databricks recommends using standard access mode unless your workload is dependent on one of the limitations." ([Standard compute limitations](https://docs.databricks.com/aws/en/compute/access-mode-limitations))
- For jobs: if a task runs on a **dedicated** cluster assigned to a different principal than the job's Run as identity, the task runs as the cluster-assigned principal. ([Jobs privileges](https://docs.databricks.com/aws/en/jobs/privileges))

Docs: [Standard compute](https://docs.databricks.com/aws/en/compute/standard-overview), [Dedicated compute](https://docs.databricks.com/aws/en/compute/dedicated-overview), [Lakeguard](https://docs.databricks.com/aws/en/compute/lakeguard)

### Instance pools
A pool of pre-started machines that clusters take from, which cuts start-up time and saves cost for frequent workloads. ([Instance pools](https://docs.databricks.com/aws/en/compute/pool-index))

## 3. SQL warehouses

A SQL warehouse is compute built for **SQL**: the SQL editor, dashboards, SQL and dbt job tasks, and external BI tools (Power BI, Tableau). Before 2023 it was called a "SQL endpoint". ([SQL warehouses](https://docs.databricks.com/aws/en/compute/sql-warehouse/))

**Analogy (IBM i):** like the database server jobs (QZDASOINIT) that answer ODBC/JDBC SQL requests. It is compute dedicated to serving SQL, separate from where the data is stored.

| | Serverless (recommended) | Pro | Classic |
|---|---|---|---|
| Where the compute runs | Databricks' account | Your cloud account | Your cloud account |
| Start-up time | About 2–6 seconds | About 4 minutes | About 4 minutes |
| Photon | ✓ | ✓ | ✓ |
| Predictive IO | ✓ | ✓ | |
| Intelligent workload management (fast autoscaling) | ✓ | | |
| When to use | ETL, BI and exploration; the default | Serverless not available in the region, or custom networking (for example on-premises databases) | Entry-level interactive exploration |

([SQL warehouse types](https://docs.databricks.com/aws/en/compute/sql-warehouse/warehouse-types))

- **Auto-start:** starts when someone runs a query, a scheduled job runs, a JDBC/ODBC connection opens, or a dashboard using it is opened.
- **Permissions:** starting one manually needs CAN USE, CAN MONITOR, IS OWNER or CAN MANAGE. Creating warehouses is usually reserved for admins.
- **Data access** is governed by Unity Catalog.
- **Notebooks** can be attached to a pro or serverless SQL warehouse, with some limitations.

([SQL warehouses](https://docs.databricks.com/aws/en/compute/sql-warehouse/), [Sizing and scaling behavior](https://docs.databricks.com/aws/en/compute/sql-warehouse/warehouse-behavior))

---

## Where compute runs

| Compute | Runs in |
|---|---|
| Serverless notebooks, jobs, pipelines, SQL warehouses | Databricks' cloud account (serverless compute plane) |
| Classic all-purpose and jobs compute, pro and classic SQL warehouses | **Your** cloud account (classic compute plane) |

- Both are "in the cloud". The difference is whose account the machines run in.
- **Your data does not move.** Tables and files stay in your cloud storage, governed by Unity Catalog.
- Pro SQL warehouses are chosen for custom networking because they run inside your own network.

```mermaid
flowchart LR
    subgraph DBX["Databricks cloud account"]
        SC["Serverless compute plane<br/>serverless SQL warehouses,<br/>serverless jobs / notebooks / pipelines"]
    end
    subgraph YOU["Your cloud account"]
        CC["Classic compute plane<br/>pro & classic SQL warehouses,<br/>classic clusters"]
        ST[("Your cloud storage<br/>tables & files")]
    end
    SC --> ST
    CC --> ST
```

See [High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture) (not opened during this session; read it to confirm the diagram).

---

## Which compute for which workload (exam view)

| Workload | Recommended compute |
|---|---|
| Production notebook, Python or wheel job task | **Serverless jobs** (or classic jobs compute) |
| SQL or dbt job task | **Serverless SQL warehouse** (or pro) |
| Lakeflow pipeline | **Serverless pipeline** (or classic pipeline) |
| Many analysts running ad hoc SQL, BI dashboards | **Serverless SQL warehouse** (exam guide sample Q4) |
| Interactive development in notebooks | Serverless notebooks, or all-purpose compute |
| Spark Submit task | Classic jobs compute (only option) |
| Need ML runtime, GPU, R or RDDs on classic | **Dedicated** access mode |

([Configure compute for jobs](https://docs.databricks.com/aws/en/jobs/compute))

## Related terms
- **Photon:** Databricks' vectorized query engine, which speeds up SQL and DataFrame work. ([What is Photon?](https://docs.databricks.com/aws/en/compute/photon))
- **Lakeguard:** the isolation layer that makes standard (shared) compute safe with Unity Catalog. ([What is Lakeguard?](https://docs.databricks.com/aws/en/compute/lakeguard))
- **DBU (Databricks Unit):** the unit Databricks uses for billing. ([Pricing](https://databricks.com/product/pricing))

## Caveats
- **Unverified cost model:** "Classic compute also incurs cloud VM costs in your own account; serverless DBU pricing includes the infrastructure." This is from general knowledge, not a docs page opened in this session. Check the [pricing page](https://databricks.com/product/pricing).
- **Single-node compute** appears in exam sample Q4 as a wrong answer for multi-user SQL. It wasn't checked against a docs page; see [Configure compute](https://docs.databricks.com/aws/en/compute/configure).
- Quotes and start-up times come from the **AWS** docs. On Azure, "your AWS account" becomes "your Azure subscription".
