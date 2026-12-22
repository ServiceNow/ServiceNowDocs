---
title: Cancel an export set
description: You can cancel a running export set to stop the data from being sent to a MID server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/system-export-sets/t\_CancelAnExportSet.html
release: brazil
product: System Export Sets
classification: system-export-sets
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Export set history, Export sets, Exports, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Cancel an export set

You can cancel a running export set to stop the data from being sent to a MID server.

## Before you begin

Role required: export\_set\_admin

## About this task

You can cancel only exports that have not yet been sent to a MID server. You cannot cancel an export after it reaches the **MID Server Processing** state.

## Procedure

1.  Navigate to **All** &gt; **System Export Sets** &gt; **Export Sets**.

2.  Select an export set.

3.  In the **Export Histories** related list, select a record with the **State** value of **Exporting**.

4.  Click **Cancel Export Set**.


