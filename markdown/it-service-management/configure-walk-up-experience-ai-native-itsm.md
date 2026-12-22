---
title: Configure Walk-up Experience for ITSM
description: Complete the guided setup for an in-person IT support desk where employees check in, get queued, and receive face-to-face help.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-walk-up-experience-ai-native-itsm.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [Walk-up Experience, walk-up locations, guided setup, queue display]
breadcrumb: [Configuring Walk-up Experience, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure Walk-up Experience for ITSM

Complete the guided setup for an in-person IT support desk where employees check in, get queued, and receive face-to-face help.

## Before you begin

Role required: admin

## About this task

Walk-up Experience supports in-person service delivery for offices and campuses. You configure it through a guided setup with 13 tasks that cover roles, locations, check-in, notifications, and surveys.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Walk-up Experience**.

    The Walk-up Experience page describes each configuration area and shows a preview of the guided setup.

5.  Select **Configure**.

    The guided setup for Walk-up Experience opens and shows your progress across all tasks.

6.  Complete each task in the guided setup.

    The guided setup includes the following tasks:

    -   Assign roles
    -   Assign roles to fulfillers
    -   Create user for onsite device login
    -   Configure delegation group
    -   Set up work schedules
    -   Configure a Stockroom
    -   Configure reasons for walk-up
    -   Configure record producer for closed location
    -   Create walk-up locations
    -   Create record producer for appointment booking
    -   Configure appointment for a location
    -   Configure notifications
    -   Configure walk-up surveys
    For example, the role tasks grant the `sn_walkup.walkup_admin` and `sn_walkup.walkup_manager` roles to administrators and the `sn_walkup.walkup_technician` role to IT agents who fulfill walk-up requests.

    1.  Select a task and select **Configure** to complete it.

    2.  Select **Mark as Complete** to record the task as done.

7.  On the Configuration Console, select **Mark as configured** to confirm that the Walk-up Experience setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.

    For more information about configuring Walk-up Experience, see [Manage configurations in Service Operations Workspace for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/manage-admin-console-sow-itsm.md).


## Result

Walk-up Experience is now configured so that employees can check in at a location and get face-to-face help.

## What to do next

Next, configure dashboards to track progress and agent workload for your IT fulfiller staff.

**Parent Topic:**[Configuring Walk-up Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-walk-up-experience.md)

