---
title: Assign colors to different allocations
description: Change the color that represents an allocation, such as a neighborhood, in Space Planning by updating its color mapping.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-central/assign-colors-to-different-allocations.html
release: brazil
product: Workplace Central
classification: workplace-central
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 2
breadcrumb: [Configure, Workplace Central, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Assign colors to different allocations

Change the color that represents an allocation, such as a neighborhood, in Space Planning by updating its color mapping.

## About this task

Space Planning uses color mappings to display allocations, such as neighborhoods, in different colors.

## Before you begin

Role required: admin

## Procedure

1.  Find the color name to assign.

    1.  Open the `sys_ux_theme_property` table.

    2.  Browse the available colors, such as green, blue, and purple.

    3.  Copy the name of the color to use.

        For example, `Datavis Color - Blue 8`.

2.  Open the color mapping table and group the records.

    1.  Open the `sn_wsd_core_color_mapping` table.

    2.  Select the **List controls** icon \(\[Omitted image "list-controls-icon.png"\] Alt text: List controls icon\).

    3.  Select **Group by** and in the list option select **Group name**.

        The records are organized by group name, for example, `neighborhoods`.

        \[Omitted image "color-mapping-group-by.png"\] Alt text: Group by color mappings to assign color to a group name.

3.  Update the color for each allocation.

    1.  Select a Group name option.

        For example, select Group name: Neighborhoods.

    2.  In the grouped list, find the row for the allocation, such as a neighborhood.

    3.  Select the **Color** field cell.

        \[Omitted image "color-change-group.png"\] Alt text: Select a color and paste the color mapping that you want to assign.

    4.  Select the search icon \(magnifying glass\).

    5.  Paste the color name that you copied in step 1, for example, `Datavis Color - Blue 8`.

    6.  Select the color from the search results.

    7.  Select the green check mark icon to confirm the update.

4.  Navigate to Workplace Central and select the **Space Planning** module.

5.  Select the **Floor plan** tab.

6.  Select a **Campus**, **Building**, and **Floor** from the menu.

7.  Select a **View By** option, such as **Space type**, **Neighborhood**, **Department**, or **Workplace Entity**.

8.  For example, select **Neighborhood** as the **View By** option, and then select a space on the map.

    \[Omitted image "allocate-spaces-color.png"\] Alt text: Allocate Spaces by neighborhood based on color mapping.

9.  Select **Allocate**.

10. From Edit Space Allocation, select **Allocation type** as **Neighborhoods** and select a neighborhood.

    \[Omitted image "allocate-neighbhorhood-spaces.png"\] Alt text: Select allocation type and select a neighborhood from Edit space allocation to assign a color to a selected neighborhood.

11. Select **Apply**.

12. The allocated neighborhood space shows the `Datavis Color - Blue 8` color that you assigned in step 3.

    \[Omitted image "neighborhood-showing-blue-color.png"\] Alt text: Allocated neighborhood space showing the color mapping.


## Result

Space Planning displays the allocation in the new color. You can select different allocation types, like Department, Cost Center, Workplace Entity, and so on to allocate different color mappings as required.

**Parent Topic:**[Configure Workplace Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-central/configure-workplace-central.md)

**Related topics**  


[Configure approvers of a scenario]()

[Install Workplace Central]()

