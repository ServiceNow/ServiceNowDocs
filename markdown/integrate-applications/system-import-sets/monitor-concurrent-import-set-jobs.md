---
title: Monitor concurrent import set jobs
description: Check the status of concurrent import set jobs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/system-import-sets/monitor-concurrent-import-set-jobs.html
release: brazil
product: System Import Sets
classification: system-import-sets
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Importing data using import sets, Import sets, Imports, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Monitor concurrent import set jobs

Check the status of concurrent import set jobs.

## Before you begin

Role required: import\_admin

## Procedure

1.  Navigate to **All** &gt; **System Import Sets** &gt; **Concurrent Import Set Jobs**.

2.  Review the **Type** and **State** of each parent import set job.

<table id="choicetable_x4w_hjd_vfb"><tbody><tr><td id="d332464e77">

**Type**

</td><td>

Type of concurrent import set job:-   **Regular** if you are running the scheduled import for the first time
-   **Reprocessing** if you are rerunning the scheduled import
-   **Resuming** if you are resuming a scheduled import that had an error


</td></tr><tr><td id="d332464e104">

**State**

</td><td>

Status of the import set job:-   **Pending** if import processing has not started
-   **Running** when import processing has started
-   **Completed** when import processing has finished
-   **Error** if import processing did not finish successfully


</td></tr></tbody>
</table>3.  Select a parent import set job to review the **Type** and **State** of each of its child import set jobs.


**Parent Topic:**[Importing data using import sets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/system-import-sets/c_ImportDataUsingImportSets.md)

