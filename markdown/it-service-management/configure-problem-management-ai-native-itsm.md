---
title: Configure Problem Management for ITSM
description: Set up the problem record layout and the problem management process to find and eliminate the root causes of recurring incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-problem-management-ai-native-itsm.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [Problem Management, problem record, root cause analysis, known errors]
breadcrumb: [Configuring Problem Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure Problem Management for ITSM

Set up the problem record layout and the problem management process to find and eliminate the root causes of recurring incidents.

## Before you begin

Role required: admin

## About this task

Problem Management traces recurring issues to their root cause and publishes known errors and workarounds. You can configure the layout of the problem record and the problem management process.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Problem Management**.

    The Problem Management page describes each configuration area and shows the Problem record panel.

5.  In the **Problem record** panel, configure the UI elements and the data shown on the problem record.

    1.  Use the **Overview tab** toggle to enable or disable the tab that gives a high-level overview of the problem.

    2.  For **Containers**, select **Configure** to define how the overview page renders sections throughout the problem life cycle.

        Use containers to control the visibility and order of the sections, and whether to include the activity stream bar.

    3.  For **Section fields**, select **Configure** to define the fields shown for each section in the problem overview.

    4.  For **Details tab**, select **Configure** to edit the form view that shows all details of the problem.

6.  Select **Configure** to set up the problem management process.

    You can configure the following areas:

    -   **Problem managers and coordinators**

        Assign the users who triage problem records, lead root cause analysis, and approve known error publication.

    -   **Problem intake rules**

        Define how problems are created: manually from incidents, automatically from incident clusters, or through trigger rules based on repeat occurrence thresholds.

    -   **Root Cause Analysis \(RCA\) template**

        Configure the RCA framework, such as 5 Whys or Fishbone, and the fields fulfillers must complete before they can close a problem.

    -   **Known error and workaround publishing**

        Set the workflow for promoting findings into a known error record and surfacing workarounds in the knowledge base.

    For more information, see [Manage configurations in Service Operations Workspace for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/manage-admin-console-sow-itsm.md).

7.  Select **Mark as configured** to confirm that the Problem Management setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

Problem Management is now configured to trace recurring incidents to their root cause and publish known errors.

## What to do next

Next, configure Walk-up Experience to support employees who prefer in-person help.

**Parent Topic:**[Configuring Problem Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-problem-management.md)

