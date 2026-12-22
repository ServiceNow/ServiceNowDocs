---
title: Configure categories for Simplified Incident Management
description: Review and customize the incident categories and subcategories that IT fulfiller staff use to sort and route incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-incident-categories.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [incident categories, subcategories, routing, categorization]
breadcrumb: [Configuring Simplified Incident Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure categories for Simplified Incident Management

Review and customize the incident categories and subcategories that IT fulfiller staff use to sort and route incidents.

## Before you begin

Role required: admin and sn\_incident\_admin

## About this task

Categories and subcategories help route incidents to the right team based on the type of issue. This routing reduces troubleshooting time and brings service to normalcy faster. Categories and subcategories also help you report on incident metrics, such as which incident categories occur most often and the reassignment count for each category. Unlike other incident configuration areas, categories don't have a default configuration and must be set up based on your organizational structure and support processes.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Incident Management &gt; Categories**.

    The Categories configuration page opens, displaying a table of existing categories.

5.  Plan your category hierarchy based on your support organization.

    Identify the main categories that align with your support teams or technical specialties, such as:

    -   Software
    -   Hardware
    -   Network
    -   Database
    -   Password Reset
    -   Inquiry / Help
    For each main category, identify relevant subcategories that provide more specific routing information.

6.  Add incident categories or subcategories.

    1.  Select **Add category** or **Add subcategory**.

    2.  Enter the category or subcategory name.

        The value is derived from the name.

    3.  Set the sequence number to define the display order in the **Sequence** field.

    4.  Confirm that language is set and **Set as active** is selected

    5.  Assign associated subcategories or categories as required.

7.  Select **Mark as configured** to confirm that the incident category setup is complete

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page. For more information, see [AI agents and agentic workflows in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/agents-ai-native-it-service-desk.md).


## Result

Incident categories and subcategories are now configured to route incidents to the appropriate teams based on incident type.

## What to do next

Next, configure agent inbox and routing rules to complete the incident assignment workflow.

**Parent Topic:**[Configuring Simplified Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-simplified-incident-management.md)

