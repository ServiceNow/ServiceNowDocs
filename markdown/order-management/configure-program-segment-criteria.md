---
title: Configure Program Segment Criteria
description: Create records in the program segment criteria \(sn\_prm\_program\_segment\_criteria\) table based on different records on the entity criteria \(sn\_req\_criteria\_customer\_condition\) table and segments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-program-segment-criteria.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [CRM Workspace, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Program Segment Criteria

Create records in the program segment criteria \(sn\_prm\_program\_segment\_criteria\) table based on different records on the entity criteria \(sn\_req\_criteria\_customer\_condition\) table and segments.

## Before you begin

Role required: sn\_prm.partner\_ui

## Procedure

1.  Navigate to **All** &gt; **Partner Relationship Management** &gt; **Program Segments**.

2.  Open a program segment mapping record from the list.

3.  From the **Program Segment Criteria** related list, select **New**.

4.  On the form, fill in the fields.

5.  In the **Criteria** field, select the criteria to associate with this mapping.

    This field references the entity criteria \(sn\_req\_criteria\_customer\_condition\) table.

6.  In the **Program Segment Mapping** field, select the program segment mapping record to associate with this criteria.

    This field references the program segment mapping \(sn\_prm\_program\_segment\_mapping\) table. If you opened the form from the **Program Segment Criteria** related list, this field is already filled in with the mapping record that you opened.

7.  Select the **Active** check box to set the program segment criteria as active.

8.  Select **Submit**.


**Parent Topic:**[CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-workspace.md)

**Related topics**  


[Configure Program Segment Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-mapping.md)

[Configure Program Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-criteria.md)

