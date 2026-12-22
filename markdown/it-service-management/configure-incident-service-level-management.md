---
title: Configure service level management for Simplified Incident Management
description: Review and customize the service level agreements that track response and resolution times for incidents handled by IT fulfiller staff.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-incident-service-level-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [service level agreement, SLA, response time, resolution time]
breadcrumb: [Configuring Simplified Incident Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure service level management for Simplified Incident Management

Review and customize the service level agreements that track response and resolution times for incidents handled by IT fulfiller staff.

## Before you begin

Role required: admin and sn\_incident\_admin

## About this task

Service level agreements \(SLAs\) define the amount of time for a task to reach a certain condition, such as being resolved or closed. SLAs help verify that incidents are handled according to the expectations set for customers. This page includes preconfigured SLAs and associated flows for Incident Management. Response and resolution SLAs are defined for incidents with priority P1 through P4.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Incident Management &gt; Service Level Management**.

    The Service Level Management configuration page displays the preconfigured SLAs.

5.  Review the default SLA definitions.

    Example SLA targets:

    -   Priority 1 response: 15 minutes
    -   Priority 1 resolution: 1 hour
    -   Priority 2 resolution: 8 hours
6.  Customize SLA definitions based on your incident process.

    1.  Review response and resolution timeframes for each priority level.

    2.  Update SLA targets to match your organizational service commitments.

    3.  Adjust SLA conditions and workflows to reflect your incident lifecycle.

    4.  To add a definition, select **Add a definition**.

        Enter a name, select a target, and confirm the flow and table. Then set the duration and the start, pause, stop, and reset conditions. For more information, see [Configure Service Level Agreement \(SLA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-level-management/c_ConfigureSLAs.md).

7.  Save the changes.

8.  Select **Mark as configured** to confirm that the SLA setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

Service level agreements are now configured to track incident response and resolution times according to your organizational service levels.

## What to do next

Finally, configure incident notifications to keep employees and fulfillers informed throughout the incident lifecycle.

**Parent Topic:**[Configuring Simplified Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-simplified-incident-management.md)

