---
title: Customize a Workforce Optimization for ITSM page using the Next Experience UI Builder
description: Clone an existing Workforce Optimization for ITSM page and customize it based on your needs using the Next Experience UI Builder.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/customize-wfo-itsm-page.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Advanced configurations, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Customize a Workforce Optimization for ITSM page using the Next Experience UI Builder

Clone an existing Workforce Optimization for ITSM page and customize it based on your needs using the Next Experience UI Builder.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: workspace\_admin or ui\_builder\_admin

## About this task

All Workforce Optimization for ITSM Next Experience UI Builder pages and page variants are read-only. You can copy a page variant and then customize it. You can create a page variant from scratch or use a page template. For more information, see [Create a variant of a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-variant.md).

**Note:** After you copy and customize a page variant, any automatic updates applied to the original read-only page variant will not be applied to the page variant that you have customized.

To open your configurable workspace experience in UI Builder, see [Open a Configurable Workspace experience in UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/open-your-configurable-workspace-experience-in-ui-builder.md)

For a list of all workspaces ServiceNow offers to target specific users, see [List of workspaces](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/list-of-workspaces.md).

## Procedure

1.  Navigate to **All** &gt; **UI Builder**.

2.  In the UI Builder screen, select **Manager Workspace**.

3.  In the **Page** menu, select the page you want to edit.

    For example, Landing Page or Work Scheduler.

4.  In the **Variants** section, select the menu icon \(\[Omitted image "menu-icon.png"\] Alt text: menu-icon\) of the variant you would like to copy select **Duplicate**.

5.  In the variant that you've duplicated, select the menu icon \(\[Omitted image "menu-icon.png"\] Alt text: menu-icon\) and select **Edit page variant settings**.

6.  In the Edit settings pop-up window, do the following:

    -   In the **Variant name** field, enter a unique name for the variant.
    -   If you would like to use a different page template, in the **Page template** field, select the page template.
    -   Select **Save** to keep the changes.

        If you do not want to make any updates, select **Cancel** or select **Delete** to delete the variant.

7.  Select the menu icon \(\[Omitted image "menu-icon.png"\] Alt text: menu-icon\) and select **Edit conditions**.

    -   To add or edit conditions for the variant, in the **Variant Conditions** field, and add your preferred conditions for the variant.
    -   To display the variant in Workforce Optimization for ITSM, in the **Order** field, set the preferred order number.
8.  Select **Done**.


**Parent Topic:**[Advanced configurations for Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/advanced-configuration-workforce-optimization-itsm.md)

**Related topics**  


[Configuring the Next Experience UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/next-experience-ui-admin.md)

