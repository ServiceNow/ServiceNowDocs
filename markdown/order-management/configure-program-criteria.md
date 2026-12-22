---
title: Configure Program Criteria
description: Establish a mapping between the partner program \(sn\_prm\_partner\_program\_relationship\) table and the entity criteria \(sn\_req\_criteria\_customer\_condition\) table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-program-criteria.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [CRM Workspace, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Program Criteria

Establish a mapping between the partner program \(sn\_prm\_partner\_program\_relationship\) table and the entity criteria \(sn\_req\_criteria\_customer\_condition\) table.

## Before you begin

Role required: sn\_prm.partner\_program\_writer or sn\_prm.enterprise\_partner\_admin

## Procedure

1.  Navigate to **All** &gt; **Partner Relationship Management** &gt; **Partner Program**.

2.  Open a partner program from the list.

3.  Navigate to the **Program Criteria** related list on the partner program form.

4.  Select **New**.

5.  On the form, fill in the fields.

6.  In the **Program** field, select the program to associate with this criteria.

    This field references the partner program \(sn\_prm\_partner\_program\) table.

7.  In the **Criteria** field, select the criteria to associate with this mapping.

    This field references the entity criteria \(sn\_req\_criteria\_customer\_condition\) table.

    **Note:** The mapping is possible only if the criteria of the channel partner is **Condition on**.

8.  Select the **Active** check box to set the program criteria as active.

9.  Select **Submit**.


**Parent Topic:**[CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-workspace.md)

**Related topics**  


[Configure Program Segment Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-mapping.md)

[Configure Program Segment Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-criteria.md)

