---
title: Add aisles and spaces to a stockroom in the Enterprise Asset Workspace
description: Add details of aisles and spaces in a stockroom to provide granular location details of an asset in that stockroom. The aisle and space details enable you to locate and pick an asset in the stockroom.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/add-aisle-space-stockroom-eam-ws.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manage enterprise asset picking, Create and manage enterprise asset inventory, Managing enterprise asset inventory and contracts, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add aisles and spaces to a stockroom in the Enterprise Asset Workspace

Add details of aisles and spaces in a stockroom to provide granular location details of an asset in that stockroom. The aisle and space details enable you to locate and pick an asset in the stockroom.

## Before you begin

Role required: inventory\_user

## About this task

A space is associated with an aisle in the stockroom. You can add a space only after you have added a minimum of one aisle to the stockroom.

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Asset Workspace** &gt; **Inventory**.

2.  Select the **All stockrooms** tab.

3.  Select a stockroom.

4.  Select the **Aisle and spaces** tab.

    The list of existing aisles and spaces in that stockroom is displayed.

5.  Add aisles to the selected stockroom.

    1.  Select **Add aisle**.

        The Add aisle dialog box appears.

    2.  In the **Aisle** field, enter an identifier for the aisle.

        You can enter any string value in this field. For example, `aisle_0001`.

        **Note:** Identifiers for aisles don't have to be unique. You can use the same identifier across multiple aisles.

    3.  To add more aisles, select the Add icon \[Omitted image "add-aisle-icon.png"\] Alt text: and then enter an identifier for the aisle in the **Aisle** field.

    4.  Select **OK**.

    The aisle is added to the list in the **Aisle and spaces** tab.

6.  Add a space to an aisle in the stockroom.

    1.  Select **Add space**.

        The Add space dialog box appears.

    2.  In the **Aisle** field, select the aisle for which you want to add a space.

    3.  In the **Space** field, enter an identifier for the space.

        You can enter any string value in this field. For example, `space_0001`.

        **Note:** Identifiers for spaces don't have to be unique. You can use the same identifier across multiple spaces.

    4.  To add more spaces, select the Add icon \[Omitted image "add-aisle-icon.png"\] Alt text: and then enter an identifier for the space in the **Space** field.

    5.  Select **OK**.

    -   The space is added to the list in the **Aisle and spaces** tab.
    -   The display name of the space automatically populates based on the values that you entered in the **Aisle** and **Space** fields. For example, the display name of the space whose aisle is aisle\_001 and space is space\_001 is **aisle\_001 - space\_001**.

**Parent Topic:**[Manage enterprise asset picking within your stockrooms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/manage-asset-picking-stockroom-eam-ws.md)

**Related topics**  


[Enable the Asset pick task for your stockroom in the Enterprise Asset Workspace]()

[View the open enterprise asset pick tasks for your stockroom]()

