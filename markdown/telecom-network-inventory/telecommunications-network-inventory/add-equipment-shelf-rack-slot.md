---
title: Add or modify multiple equipment in a rack space
description: Add a shelf \(a horizontal platform or tray mounted inside a server or network rack to hold equipment\) to a rack and place multiple equipment on it in one change task, or change the equipment on a shelf that is already in the rack.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-shelf-rack-slot.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Using Design &amp; Assign Network, Use, Telecommunications Network Inventory]
---

# Add or modify multiple equipment in a rack space

Add a shelf \(a horizontal platform or tray mounted inside a server or network rack to hold equipment\) to a rack and place multiple equipment on it in one change task, or change the equipment on a shelf that is already in the rack.

## Before you begin

Role required: `sn_ni_core.inventory_agent` or `sn_ni_core.dc_ops_agent`

The shelf is associated with the same network site as the rack.

The equipment is not already installed in a rack.

## Procedure

1.  Navigate to **Workspaces** &gt; **Network Inventory Workspace**.

2.  Select the list icon \(\[Omitted image "ni-workspace-list-icon.png"\] Alt text: List icon\).

3.  Navigate to **Changes** &gt; **All**.

4.  Select **New**.

5.  Select **Add/Remove Multiple Equipment to Rack Slot Along with Shelf**.

6.  Select **Next**.

    The system creates a change request with the change model filled in.

7.  On the **Details** tab, fill in the fields.

    For a description of the field values, see [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

8.  Select **Save**.

    The system creates a change task named Add Shelf and Equipment to Rack.

9.  On the **Change Tasks** tab, open the change task.

    The **Task Attributes** tab shows the Add/Remove Multiple Equipment to Rack Slot Along with Shelf form, with the introduction "Add a shelf across one or more rack slots and place multiple equipment items into selected rack slots in a single request."

10. On the **Task Attributes** tab, select a site.

11. In the **Rack** field, select the existing rack to update.

    The list shows the racks at the selected site.

12. Select an action:

    -   **Add Shelf and Place Equipment on it**: adds a new shelf to the rack and places equipment on it. This is the default.
    -   **Place or Remove Equipment to Shelf**: places equipment on, or removes equipment from, a shelf that is already mounted in the rack.
13. Fill in the remaining fields.

    For a description of the field values, see [Task attributes in the Add/Remove Multiple Equipment to Rack Slot form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/task-attributes-add-shelf-equipment-rack-form.md).

    **Note:** If you place equipment on a shelf that has no equipment, enter **RU to Block** yourself. The form shows a message when this applies.

14. Select **Submit**.

    The rack is updated, a confirmation message is displayed, the change task is closed, and the **Configuration item** field of the change task shows the rack.


## Result

The shelf and its equipment appear in the rack view at the selected start position. The reserved rack units above the shelf are linked to the equipment.

When you add a shelf, the system creates these Contains relationships, with the first record as the parent and the second as the child: the rack and the shelf, the start rack slot and the shelf, the shelf and each equipment, and each reserved rack slot and each equipment. It also creates a rack slot equipment attribute record \(`sn_ni_core_rack_slot_equipment_attribute`\) for each equipment that does not already have one. When you place or remove equipment on a shelf that is already in the rack, the system removes the existing relationships of the shelf and its equipment, creates them again from the equipment list that you submit, and deletes the rack slot equipment attribute records of any equipment that you removed. The shelf and each equipment are also added as affected configuration items on the change task.

**Parent Topic:**[Instantiating your network inventory by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.md)

**Related topics**  


[Task attributes in the Add/Remove Multiple Equipment to Rack Slot form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/task-attributes-add-shelf-equipment-rack-form.md)

[Add an equipment to rack or cabinet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-rack.md)

[Remove an equipment or shelf from a rack or cabinet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/remove-equipment-shelf-rack-cabinet.md)

[Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md)

