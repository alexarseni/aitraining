# File Arrival Triggers, File Detection Modes and File Events

Study notes for the Databricks Certified Data Engineer Associate exam (guide dated August 6, 2026).
Sources were checked on docs.databricks.com on 2026-12-24. File events details come from the **AWS** docs pages.

## Key distinction

| | File arrival **trigger** | File **detection mode** |
|---|---|---|
| Belongs to | **Lakeflow Jobs** (a job trigger) | **Auto Loader** (a stream option) |
| Question it answers | *When* should the job start a run? | *How* does the stream find which files are new? |
| Options | Storage location; advanced: *Minimum time between triggers*, *Wait after last change* | **Directory listing** (default) or **file notification** (recommended, using file events) |
| Remembers processed files? | **No**. It only starts the run | **Yes**, via the checkpoint |
| Where configured | Job details > Schedules & Triggers | `.option(...)` on the `cloudFiles` stream |

Sources: [file arrival triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers), [file detection modes](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes)

---

## 1. File arrival trigger (Lakeflow Jobs)

- Makes a best effort to check for new files about **every minute**. No extra cost beyond the cloud provider's file listing.
- The location must be a **Unity Catalog volume or external location** (the root or a subpath). Subdirectories are checked recursively.
- Only **new** files trigger a run. Overwriting a file with the same name doesn't, except in an edge case when file events are enabled.
- Paths can't contain wildcards, external tables, or managed locations of catalogs or schemas.
- Advanced options:
  - **Minimum time between triggers:** a cooldown that allows at most one run per interval.
  - **Wait after last change:** waits until no new files have arrived for this long, so a whole batch is processed in one run.
- Requires `READ` on the location and CAN MANAGE on the job.

([file arrival triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers))

## 2. File detection modes (Auto Loader)

| Mode | How it works | Notes |
|---|---|---|
| Directory listing (default) | Lists the input directory | Quick to start; needs only access to the data |
| File notification (recommended) | Uses cloud notification and queue services | More performant and scalable. With file events enabled on the external location, no extra permissions are needed |

- You can switch modes between stream restarts and keep exactly-once processing.
- Neither mode guarantees the **order** in which files are processed.

([file detection modes](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes))

## 3. How they work together

The trigger only starts the job. Auto Loader's detection mode and checkpoint make sure each file is loaded exactly once. The docs recommend processing triggered files with Auto Loader and `trigger(availableNow=True)`. ([file arrival triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers))

```mermaid
flowchart LR
    F["New file lands in<br/>UC volume / external location"] --> T["File arrival trigger<br/>(Lakeflow Jobs)<br/>decides WHEN to run"]
    T --> J["Job run starts notebook task"]
    J --> A["Auto Loader stream<br/>detection mode decides HOW<br/>to find new files"]
    A --> C["Checkpoint: which files<br/>were already processed"]
    A --> D["Delta table"]
```

---

## 4. File events (external location setting)

**What it is:** a setting on a Unity Catalog external location. When it is on, Databricks learns about new or changed files from cloud **notifications** instead of repeatedly listing the folder. This lowers ingestion latency and listing costs. ([File events FAQ](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/file-events-faq))

**Analogy:** without file events, Databricks keeps walking to the mailbox to check for mail (directory listing). With file events, the post office sends a text each time a letter arrives (notification).

### How it works (AWS)
1. **Automatic** mode (recommended): Databricks sets up the bucket to publish change notifications, using one SNS topic and one SQS queue per external location (`csms-*` prefix).
2. A Databricks **file events service** reads file-path metadata from the queue and keeps a cache of recently changed files.
3. It also runs periodic full directory listings as a safety net.
4. **File contents never pass through the notifications**, only metadata: file path, event type, timestamp, bucket and region.

**Provided** mode: you create and manage the queue yourself. Meant for organisations that forbid third-party resource creation. Setup is self-service.

([File events FAQ](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/file-events-faq), [Manage external locations](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/manage-external-locations))

### Features that use file events

| Feature | Benefit |
|---|---|
| Auto Loader | Notification-like discovery without expensive listing. Automatic on Databricks Runtime 18.1 and above; on older runtimes set `cloudFiles.useManagedFileEvents = true` |
| File arrival triggers | Faster and much more scalable. Without file events: max 50 jobs, and 10,000 files per location |
| Table update triggers | More scalable. Required to monitor more than 10 tables |

([File events FAQ](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/file-events-faq), [file arrival triggers](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers), [table update triggers](https://docs.databricks.com/aws/en/jobs/trigger-table-update))

### Facts to remember
- **On by default** for new external locations. It can be turned off at any time, and Databricks then removes the notification resources.
- Enabling it requires being the external location **owner** or having `MANAGE` on it. Volumes on that external location get file events support by default.
- It does **not** give Databricks more access to your data.
- **Limits:**
  - The cache holds files changed in the last **7 days**. If Auto Loader runs less often than that, it falls back to a full directory listing.
  - Throughput is about 2,000 files per second.
  - The storage location must have a Unity Catalog external location defined.
- **Cost:** standard cloud messaging charges, based on file activity rather than on data stored.

---

## Exam tips
- How to **start** processing when files land, without wasting compute: **file arrival trigger** (exam guide sample Q10).
- How Auto Loader **discovers** files efficiently at scale: **file notification mode / file events**.
- The trigger decides **when**; Auto Loader decides **what's new** and loads it exactly once.

## Caveat
The file events details above come from the AWS docs (SNS/SQS). On **Azure** the idea is the same but the cloud services are different. Check the Azure version of the [File events FAQ](https://docs.databricks.com/azure/en/connect/unity-catalog/cloud-storage/file-events-faq); I haven't verified that page.
