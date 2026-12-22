---
title: Configure forms for Simplified Incident Management
description: Review and customize the incident form layout that IT fulfiller staff use to create and manage incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-incident-forms.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [incident forms, form layout, configuration, AINPX]
breadcrumb: [Configuring Simplified Incident Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure forms for Simplified Incident Management

Review and customize the incident form layout that IT fulfiller staff use to create and manage incidents.

## Before you begin

Role required: admin and sn\_incident\_admin

## About this task

Incident forms are preconfigured and ready to use. These forms apply to users who have the sn\_service\_desk\_agent role. An incident documents a deviation from an expected standard of operation. You can customize the incident form layout to match your business requirements and capture organization-specific information.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the Configure your product section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Incident Management &gt; Forms**.

    The Forms configuration page displays the preconfigured incident form and options to customize it.

5.  Review the default form layout by navigating to the Service Operations Workspace.

    The default incident form includes standard fields such as:

    -   Number
    -   Short description
    -   Description
    -   Category and subcategory
    -   Priority
    -   Assignment group
    -   Assigned to
    -   State
    -   Channel
    -   Requester
    -   Impact
    -   Urgency
    -   Configuration item
    -   Location
    -   Opened
6.  Customize the form layout based on your business requirements.

    Using Form Builder, you can perform actions such as, add or remove fields, reorganize field groups and sections to reflect your incident workflow and so on.

    For information about configuring the incident form using Form Builder, see [Forms in Table Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/form-view-configuration.md).

7.  Select **Mark as configured** to confirm that the incident form setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page. For more information, see [AI agents and agentic workflows in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/agents-ai-native-it-service-desk.md).


## What to do next

Next, configure incident lists to organize how incidents are displayed and grouped.

**Parent Topic:**[Configuring Simplified Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-simplified-incident-management.md)

