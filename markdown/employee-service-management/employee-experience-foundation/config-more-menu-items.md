---
title: Add more menu items
description: Add your own list of items for user-related activities, such as My Assets, My Reservations, My Plans, My Surveys, and My Purchases on the More menu.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/employee-experience-foundation/config-more-menu-items.html
release: brazil
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Employee Center global header, Admin configurations, Configuring Employee Center, Employee Center, Employee Center \(Pro\), Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add more menu items

Add your own list of items for user-related activities, such as My Assets, My Reservations, My Plans, My Surveys, and My Purchases on the **More** menu.

## Before you begin

Role required: admin

Set the scope to Employee Center before configuring the More menu item.

\[Omitted image "more-menu.png"\] Alt text: More menu on the global header in the Employee Center

## About this task

In the More menu, you can add menu items for user-related activities, such as My Assets, My Reservations, My Plans, My Surveys, and My Purchases. You can enable or disable the More menu on the global header. You can see the **More** menu only when you add more than one menu items. If you add only one menu item in the **More** menu, the **More** menu is not displayed and the name of the menu item is displayed directly on the global header. For more information, see [Enable or disable global header options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/employee-experience-foundation/config-global-header-components.md).

You can configure the More menu to display menu items by installing their respective plugins. For Example, My Action Plans is displayed under the More menu when you install the Journey Accelerator plugin.

## Procedure

1.  Navigate to **All** &gt; **Service Portals** &gt; **Portals**.

    The Service Portal module displays the list of all the available portals.

2.  Click **Employee Center**.

3.  Next to the **Main menu** field, click **Preview this record** and open the record.

4.  In the Menu Items related list, click **More**.

5.  In the Menu Items related list, click **New**.

    **Note:** Add any new menu items to the EC Header under the **More** option. Currently, Filtered or Scripted menu items are not supported as Filtered or Scripted List must be top-level Menu Item.

6.  On the form, fill in the fields.

    For more information about the form fields and descriptions, see [Menu Item form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/employee-experience-foundation/menu-item-form.md).

7.  Click **Submit**.


