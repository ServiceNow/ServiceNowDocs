---
title: Configure Program Segment Mapping
description: Establish a mapping between a program and a segment on the program segment mapping \(sn\_prm\_program\_segment\_mapping\) table to determine which segment belongs to which partner program.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-program-segment-mapping.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [CRM Workspace, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Program Segment Mapping

Establish a mapping between a program and a segment on the program segment mapping \(sn\_prm\_program\_segment\_mapping\) table to determine which segment belongs to which partner program.

## Before you begin

Role required: sn\_prm.partner\_ui

## Procedure

1.  Navigate to **All** &gt; **Partner Relationship Management** &gt; **Program Segments**.

2.  Select **New**.

3.  On the form, fill in the fields.

4.  In the **Program** field, select the program to associate with this mapping.

    This field references the partner program \(sn\_prm\_partner\_program\) table.

5.  In the **Segment** field, select the segment to associate with this mapping.

    This field references the segment \(sn\_seg\_segment\) table.

6.  Select the **Active** check box to set the program segment mapping as active.

7.  Select the **Is Default** check box to mark the segment as the default for the program.

    At any given time, there can be only one default entry for a program and segment relationship record.

8.  Select **Submit**.


**Parent Topic:**[CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-workspace.md)

**Related topics**  


[Configure Program Segment Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-criteria.md)

[Configure Program Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-criteria.md)

