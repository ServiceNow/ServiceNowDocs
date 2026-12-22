---
title: Employee Center global header
description: The global header is the first row in the Employee Center portal header. The global header contains menus that enable you to navigate to the My To-dos page, My Requests page, More menu, user profile, and Tours.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/employee-experience-foundation/config-global-header.html
release: brazil
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Admin configurations, Configuring Employee Center, Employee Center, Employee Center \(Pro\), Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Employee Center global header

The global header is the first row in the Employee Center portal header. The global header contains menus that enable you to navigate to the My To-dos page, My Requests page, More menu, user profile, and Tours.

\[Omitted image "global-header-menus.png"\] Alt text: Globar header in the Employee Center

The global header consists of the following options.

<table id="table_wgm_lsg_5qb"><thead><tr><th>

Option

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Brand logo

</td><td>

Logo of the company.

</td></tr><tr><td>

Search bar

</td><td>

Enables you to search for the taxonomy content. This option is disabled by default.

</td></tr><tr><td>

My Tasks

</td><td>

Opens the To-dos page.

</td></tr><tr><td>

My Requests

</td><td>

Opens the My Requests page.

</td></tr><tr><td>

More

</td><td>

Shows the additional menu items that you want to add.**Note:** Add any new menu items to the EC Header under the **More** option. Currently, Filtered or Scripted menu items are not supported as Filtered or Scripted List must be top-level Menu Item.

.

</td></tr><tr><td>

Cart

</td><td>

Shows the items that you have added to the cart. This option is disabled by default.

</td></tr><tr><td>

Wishlist

</td><td>

Shows items that you intend to buy later. This option is disabled by default.

</td></tr><tr><td>

Tours

</td><td>

Opens guides tours that demonstrate how to use a feature. For example, an administrator can create a task demo with callouts to demonstrate how to perform the task.

</td></tr></tbody>
</table>You can enable or disable these options by configuring additional options in JSON format for the Employee Center menu record.

**Note:** For performance reasons, the header request count for My Requests is disabled by default.

