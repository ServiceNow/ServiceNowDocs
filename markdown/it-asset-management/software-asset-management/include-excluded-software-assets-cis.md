---
title: Include excluded software assets on CIs
description: Include configuration items \(CIs\) that you excluded from Software Asset Management so that the system manages the software installed on them again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/include-excluded-software-assets-cis.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
keywords: [include software, configuration items, CIs, Exclude from SAM, hardware, license compliance]
breadcrumb: [Configuring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
---

# Include excluded software assets on CIs

Include configuration items \(CIs\) that you excluded from Software Asset Management so that the system manages the software installed on them again.

## Before you begin

The Exclude from SAM \[u\_exclude\_from\_sam\] column must exist in the Hardware \[cmdb\_ci\_hardware\] table, and the column name must be set in the Software Asset Administration Properties. If you haven't set up the column yet, complete the steps in [Exclude software assets on CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/exclude-software-assets-cis.md) first.

Role required: sam\_admin

## About this task

You can include a CI again after you exclude it by setting the **Exclude from SAM** column to **false**. You can include a single device or all previously excluded devices at once.

After you include a CI, the system calculates license compliance for the software installed on it again.

## Procedure

1.  In the Hardware \[cmdb\_ci\_hardware\] table, open the record for the device that you want to include.

2.  Set the value of the **Exclude from SAM** column to **false**.

    After the scheduled job **SAM — Adjust Installs for excluded CIs** runs, the system starts managing software installs on the device.

3.  Navigate to **Software Asset** &gt; **Administration** &gt; **Properties** to include all previously excluded devices at once.

    1.  Delete the column name `u_exclude_from_sam` from the **Enter the name of the true/false field added to cmdb\_ci\_hardware table to exclude software installed on selected devices from Software Asset Management** property.

    2.  Select **Save**.

        After the scheduled job **SAM — Adjust Installs for excluded CIs** runs, the system starts managing the software installed on all previously excluded devices.


**Parent Topic:**[Configuring Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/Config-sam-workspace.md)

**Related topics**  


[Exclude software assets on CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/exclude-software-assets-cis.md)

