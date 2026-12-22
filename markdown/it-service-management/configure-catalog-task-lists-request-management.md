---
title: Configure catalog task lists for Simplified Request Management
description: Choose the columns that appear in the catalog task lists for IT fulfiller staff.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-catalog-task-lists-request-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [Request Management, catalog task lists, list configuration]
breadcrumb: [Configuring Simplified Request Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure catalog task lists for Simplified Request Management

Choose the columns that appear in the catalog task lists for IT fulfiller staff.

## Before you begin

Role required: admin and sn\_request\_admin

## About this task

Catalog task lists are preconfigured to help you track the fields you need. You can add or edit the columns to match your fulfillment process.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the Configure your product section, select **Configure**.

4.  On the Configuration Console, from the left navigation panel, select **ITSM fulfiller experience &gt; Request Management &gt; Catalog task lists**.

    The Catalog task lists configuration page displays the available columns and the selected columns.

5.  In the **List type to configure** field, select the list type.

    -   **Default Lists** customizes the columns shown in catalog task lists, such as Number, Short description, and Priority.
    -   **Related Lists** customizes how catalog tasks appear as related lists in other task records.
6.  Add or remove columns.

    1.  Select the fields you want from **Available columns** to add them to **Selected columns**.

    2.  Select the **X** next to a field in **Selected columns** to remove it.

    3.  Drag a field by its handle to change its position in the list.

7.  To confirm the experience, log in as an IT fulfiller persona and view the list on Service Operations Workspace \(SOW\).

8.  Select **Save** to apply your changes.

    To revert changes made in the current session before saving, select **Undo**.

9.  Select **Mark as configured** to mark this step as complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

You have configured the catalog task lists that IT fulfiller staff use to track catalog tasks.

## What to do next

Finally, configure request notifications to keep stakeholders informed about requested item and catalog task activity.

**Parent Topic:**[Configuring Simplified Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-request-management-experience-in-it-service-management.md)

