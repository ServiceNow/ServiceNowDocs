---
title: Configure On-Call Scheduling for ITSM
description: Set up on-call groups, templates, trigger rules, and properties so that the right support team member is available to resolve issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-on-call-scheduling-ai-native-itsm.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [On-Call Scheduling, on-call groups, on-call templates, trigger rules]
breadcrumb: [Configuring On-Call Scheduling, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure On-Call Scheduling for ITSM

Set up on-call groups, templates, trigger rules, and properties so that the right support team member is available to resolve issues.

## Before you begin

Role required: admin

## About this task

On-Call Scheduling finds the right person to assign an issue to by checking which member of a user group is on shift. You configure it through a guided setup that groups the tasks into categories.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; On-Call Scheduling**.

    The On-Call Scheduling page describes each configuration area and shows a preview of the guided setup.

5.  Select **Configure**.

    The On-Call Scheduling guided setup opens.

6.  Expand a category to view its status and related tasks.

    The guided setup includes the following categories:

    -   **On-call groups**

        Create and manage on-call user groups and group preferences.

    -   **On-call templates**

        Create and manage on-call templates to use when you define on-call schedules.

    -   **On-call trigger rules**

        Create and manage the trigger rules for on-call schedules.

    -   **On-call properties**

        Configure on-call properties.

7.  For each category, select **Start** and complete the related tasks.

    For more information about configuring On-Call Scheduling, see [Manage configurations in Service Operations Workspace for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/manage-admin-console-sow-itsm.md).

8.  When all categories are complete, select **Complete** to close the guided setup.

9.  On the Configuration Console, select **Mark as configured** to confirm that the On-Call Scheduling setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

On-Call Scheduling is now configured to assign issues to the support team member who is on shift.

## What to do next

Next, configure Problem Management to find and eliminate the root causes of recurring incidents.

**Parent Topic:**[Configuring On-Call Scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-on-call-scheduling.md)

