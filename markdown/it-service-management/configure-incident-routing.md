---
title: Configure routing for Simplified Incident Management
description: Review and customize the routing assignment rules and business rules that automatically assign incidents to IT fulfiller staff.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-incident-routing.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [incident routing, assignment rules, business rules, auto-assignment]
breadcrumb: [Configuring Simplified Incident Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure routing for Simplified Incident Management

Review and customize the routing assignment rules and business rules that automatically assign incidents to IT fulfiller staff.

## Before you begin

Role required: admin and sn\_incident\_admin

## About this task

Incident routing identifies the right user group or user who is skilled to work on an incident by defining conditions and triggers that auto-assign cases. You must configure assignment rules and business rules based on your organizational structure and support capabilities.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Incident Management &gt; Routing**.

    The Routing page opens with two tabs: Assignment Rules and Business Rules. The Assignment Rules tab lists existing rules with their group, user, execution order, and active status.

5.  Define assignment rules based on incident characteristics.

    1.  On the Assignment Rules tab, select **Add new**.

        Enter a name and execution order, and select **Set to active**. Then add the conditions that determine which incidents the rule applies to. Common conditions include:

        -   Incident category and subcategory
        -   Priority level
        -   Assignment group skills and availability
        -   Incident urgency and impact
    2.  Under Who to assign, select the groups or users that receive matching incidents.

    For detailed information about defining assignment rules for incidents, see [Define an assignment rule for incidents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-management/t_DefinAnAssignRuleIncidents.md).

6.  Create business rules to automate incident workflow.

    ServiceNow provides a base system assignment rule that assigns incidents based on the configuration item \(CI\) or service offering \(SO\).

    1.  On the Business Rules tab, select **Add new**. The table is set to **Incident**.
    2.  Enter a name and order for the business rule.
    3.  Choose when the rule runs \(for example, before or after\).
    4.  Select the operations that trigger it \(Insert, Update, Delete, or Query\), and define the filter conditions, field values, and any messages.
    For detailed information about creating business rules, see [Classic Business rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/c_BusinessRules.md).

7.  Save the changes.

8.  Select **Mark as configured** to confirm that the incident routing setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

Incident routing and assignment rules are now configured to automatically direct incidents to appropriate teams and individuals.

## What to do next

Next, configure service level agreements to define response and resolution timelines.

**Parent Topic:**[Configuring Simplified Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-simplified-incident-management.md)

