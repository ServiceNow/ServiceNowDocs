---
title: Configure Community Service Portal header menus
description: Configure Community Service Portal header menus to create a consistent user experience across all your end-user facing service portals using a modern interface and a unified navigation menu structure.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/communities/configure-unified-theme-portal.html
release: brazil
product: Communities
classification: communities
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Community Service Portal, Configuring communities, Communities, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Community Service Portal header menus

Configure Community Service Portal header menus to create a consistent user experience across all your end-user facing service portals using a modern interface and a unified navigation menu structure.

## Before you begin

Role required: The admin role for your service portal, for example, sp\_admin.

**Important:**

Starting with the Brazil release, Communities is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

## About this task

Add a theme and header menu to your service portal to define its look and behavior.

## Procedure

1.  Navigate to **All** &gt; **Service Portals** &gt; **Portals** and click the module for the portal you want to modify.

2.  In the information message on the Page form indicating that you have to change the current application to edit the record, select **here**.

    You have to be in the **Communities** application to edit.

3.  In the **Theme** field, enter `CSM Default`.

4.  In the **Main Menu** field, enter `CSM Unified Portal Header Menu`.

5.  Click the information icon next to the **Main menu** field and click **Open Record**.

6.  Click the Settings icon and **System Settings** &gt; **Developer**.

7.  Change the **Application** to **Customer Service Management Unified Theme** and click the Refresh icon.

    You only have to change this setting once.

    The **New** button is displayed next to **Menu Item**.

8.  To display the names of the menu items, personalize the Menu Items related list and add **Display name**.

9.  Click **New** from the Menu Items related list.

10. Fill in the fields on the form.

    |Field|Description|
    |-----|-----------|
    |Label|Name that appears for the item in the menu.|
    |Parent Menu|This field should already contain the name of the menu you are adding items to. You can change the value as required to other menus.|
    |Parent Menu Item|Use this field to nest menu items within other menu items.|
    |Order|Value that determines where the item appears in the menu in relation to other menu items.|
    |Type|The kind of page the item links to. For example, you can link to another page in the portal, or an external URL. Form fields vary depending on the option you select from this list.|
    |Page|Name of the portal page the item links to.|
    |Condition|Determines what conditions are required for menu items to show in the header.|
    |Glyph|Icon that appears beside the menu item|

11. Select **Submit**.


**Parent Topic:**[Community Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/communities/community-service-portal.md)

