---
title: Configure agent inbox for Simplified Incident Management
description: Review and customize the agent inbox settings that IT fulfiller staff use to receive and manage incoming incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-agent-inbox.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [agent inbox, routing, filters, work distribution]
breadcrumb: [Configuring Simplified Incident Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure agent inbox for Simplified Incident Management

Review and customize the agent inbox settings that IT fulfiller staff use to receive and manage incoming incidents.

## Before you begin

Role required: admin and sn\_incident\_admin

## About this task

Agent inbox routing automatically routes incoming incidents to fulfiller inboxes based on configurable conditions. Agent inbox and chat routing are based on Advanced Work Assignment \(AWA\). This routing is auto-configured post-installation but can be customized to support your specific service delivery requirements. You can manage routing conditions, work item size, maximum wait time, routing groups, and other parameters.

For more information about AWA, see [Advanced Work Assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/awa-application-landing-page.md).

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Incident Management &gt; Agent inbox**.

    The Agent Inbox configuration page displays the default routing settings.

5.  Review the default routing configuration.

    The default configuration includes:

    -   Routing conditions based on incident category and priority
    -   Routing groups assigned to handle specific incident types
    -   Work item size and agent capacity, which control how many tasks an agent handles
    -   Maximum wait time before the task is automatically canceled
6.  Customize routing conditions based on your service delivery requirements.

    1.  Define conditions by selecting a field and an operator.

        Combine conditions with or and and.

    2.  Set the work item size, which is the agent capacity each assigned task uses.

    3.  Set the agent capacity, which is the number of tasks an agent can handle at a time.

    4.  Set the maximum wait time before the task is automatically canceled, and the message shown to the user when that time is reached.

    5.  Select the agent assignment rule and the groups that receive work items.

    6.  Select up to five fields to display in the agent's chat box, and customize the initial response text sent to the requester.

7.  Save your changes.

8.  Select **Mark as configured** to confirm that the agent inbox setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

Agent inbox routing is now configured to distribute incidents according to your service delivery requirements.

## What to do next

Next, configure incident routing and assignment rules.

**Parent Topic:**[Configuring Simplified Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-simplified-incident-management.md)

