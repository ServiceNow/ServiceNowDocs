---
title: Configure Partner Program Relationship table
description: With the Partner Relationship Management application, you can establish a relationship between channel partners and partner programs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-partner-program-relationship-table.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [CRM Workspace, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Partner Program Relationship table

With the Partner Relationship Management application, you can establish a relationship between channel partners and partner programs.

## Before you begin

Role required: sn\_prm.enterprise\_partner\_admin or sn\_prm.partner\_program\_rel\_writer

## About this task

Associate channel partners to different structured initiatives or programs using the Partner Program Relationship \[sn\_prm\_partner\_program\_relationship\] table.

## Procedure

1.  Navigate to **All** &gt; **Partner Relationship Management** &gt; **Partnerships**.

2.  Select **New** to open the partnership record.

3.  On the form, fill in the fields.

4.  In the **Channel partner** field, select the channel partner to associate with this relationship.

    This field is populated from the Channel Partner \[sn\_prm\_channel\_partner\] table.

5.  In the **Program** field, select the program to associate with this relationship.

    This field is populated from the Partner Program \[sn\_prm\_partner\_program\] table.

6.  In the **Segment** field, select the program segment to associate with this relationship.

7.  From the **Status** list, select the status of the partner program relationship.

    A partner program relationship can have one of the following statuses:

    -   Draft
    -   Approved
    -   Rejected
    -   Suspended
    -   Retired
8.  In the **On-boarded date** field, enter the date the partner was onboarded into the program.

9.  In the **Off-boarded date** field, enter the date the partner was offboarded from the program.

10. Select the **Active** check box to set the program as active.

11. Select **Submit**.


**Parent Topic:**[CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-workspace.md)

**Related topics**  


[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

