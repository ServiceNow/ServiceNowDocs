---
title: Run Fortinet SD-WAN import
description: Manually run an import schedule to verify that data from Fortinet was imported or updated in the Configuration Management Database \(CMDB\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/run-and-verify-import-for-fortinet-sd-wan.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Run SGC imports, Use, Telecommunications Service Operations Management]
---

# Run Fortinet SD-WAN import

Manually run an import schedule to verify that data from Fortinet was imported or updated in the Configuration Management Database \(CMDB\).

## Before you begin

Role required: `sn_tsom_core.tsom_visibility_admin`

-   A MID Server that is Up and validated.
-   The TSOM Core release that includes the duplicate-CI fix \(version TBC\). Without it, devices with more than 50 interfaces can be created twice.

If multiple Fortinet connection aliases are configured for different environments or filters, each alias must be set in the schedule's connection override.

## About this task

**Note:**

-   Schedules created from Guided Setup \(Bulk Discovery and Filtered Discovery\) have the **Concurrent Import** option selected by default, so records are imported into the Concurrent Import Set \[sys\_concurrent\_import\_set\] table. Schedules created with **New** from Import Schedules, and existing schedules, run serially. To run a schedule serially, clear the **Concurrent Import** option. Records are then imported into the Import Set \[sys\_import\_set\] table.
-   Each concurrent job creates its own import set and log entry.

## Procedure

1.  Navigate to **All** &gt; **Service Graph Connectors** &gt; **Fortinet** &gt; **Import Schedules**.

2.  From the list of import schedules, select the schedule to run.

3.  Select **Execute Now**.

4.  In the Executions related list, open the most recent execution.

    For a concurrent run, the execution opens a concurrent import set. Open each import set that it lists.

5.  Review the row counts on the Transform History and the messages in the Import Log to verify the number of rows read, the number of rows inserted or updated, and the transformation success status.

    To confirm that the CIs exist, check the CMDB filtered on **Discovery source** = `SG-TSOM-Fortinet`.


## Result

If configured correctly, the connector imports the network inventory data from Fortinet into your instance, including SD-WAN devices, interface cards, ports, slots, and logical connections as CIs.

Large environments can take several hours to import. Concurrent import speeds up only the transform phase.

**Parent Topic:**[Using Telecommunications Service Operations Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/using-tsom.md)

