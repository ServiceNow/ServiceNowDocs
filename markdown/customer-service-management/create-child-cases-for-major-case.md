---
title: Create child cases for a major case
description: Users with the major issue manager or customer service manager role can create a child case for each of the customers included in the major case recipients list.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/create-child-cases-for-major-case.html
release: australia
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Major issue management overview, Manage cases, Use, Customer Service Management]
---

# Create child cases for a major case

Users with the major issue manager or customer service manager role can create a child case for each of the customers included in the major case recipients list.

## Before you begin

Role required: sn\_majorissue\_mgt.major\_issue\_manager, sn\_customerservice\_manager

## About this task

The **Create Child Cases** button on the Major Case form creates a child case for each account, consumer, or business organization in the recipients list selected in the **Affected Customers** field. If a child case for an account, consumer, or business organization exists, the system doesn’t create a duplicate child case.

**Note:** Use caution when selecting the recipients list for a major case. Selecting the wrong recipients list can have a serious impact by creating a large number of cases for incorrect accounts, consumers, or business organizations. Verify that you have selected the correct recipients list before selecting **Create Child Cases**.

You can also create child cases for a major case from Agent Workspace.

Once child cases have been created, you can’t change the recipients list. Any additional recipients must be added manually. After manually adding recipients to the list, select **Create Child Cases** again to create child cases for these new recipients.

Creating child cases copies information from the major case to each of the child cases. The field values that are copied to the child cases are identified by the **sn\_customerservice.case\_fields\_to\_sync system** property.

## Procedure

1.  Open the desired major case.

2.  In the Major Issue Management form section, select a recipients list in the **Affected Customers** field.

3.  Select **Update**.

4.  Select **Create Child Cases**.

5.  In the Create Child Cases pop-up window, enter information about the major case.

    This information is added as additional comments to each of the newly created child cases. If child cases for this major case exist, these child cases aren’t updated.

6.  Select **Continue**.

    The child cases are created and added to the **Child Cases** related list.


**Related topics**  


[Recipients lists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/major-issue-recipient-lists.md)

