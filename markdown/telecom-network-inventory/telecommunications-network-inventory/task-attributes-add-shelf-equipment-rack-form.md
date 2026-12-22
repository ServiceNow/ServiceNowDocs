---
title: Task attributes in the Add/Remove Multiple Equipment to Rack Slot form
description: Fields on the Task Attributes tab of the Add/Remove Multiple Equipment to Rack Slot Along with Shelf change model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/task-attributes-add-shelf-equipment-rack-form.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Reference, Telecommunications Network Inventory]
---

# Task attributes in the Add/Remove Multiple Equipment to Rack Slot form

Fields on the **Task Attributes** tab of the Add/Remove Multiple Equipment to Rack Slot Along with Shelf change model.

A shelf is a horizontal platform or tray mounted inside a server or network rack to hold equipment.

<table id="table_add_shelf_equipment_rack_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Site

</td><td>

Network site that contains the rack.

</td></tr><tr><td>

Rack

</td><td>

Existing rack to update. The list shows the racks at the selected site.

</td></tr><tr><td>

Action

</td><td>

Operation to perform. **Add Shelf and Place Equipment on it** adds a new shelf to the rack and places equipment on it. This is the default. **Place or Remove Equipment to Shelf** places equipment on, or removes equipment from, a shelf that is already mounted in the rack.

</td></tr><tr><td>

Shelf

</td><td>

Shelf to use. With **Add Shelf and Place Equipment on it**, the list shows shelves at the site of the selected rack that are not yet mounted. With **Place or Remove Equipment to Shelf**, the list shows shelves that are mounted in the selected rack, and selecting one fills in **Shelf Start RU**, **RU to Block**, **Blocked RU range**, and **Equipment items**. If the selected shelf has no equipment, a message says so and you enter **RU to Block** yourself. The shelves come from the Shelf table \(`cmdb_ci_container_shelf`\). If the list is empty, check that the shelf belongs to the same network site as the rack and is not already mounted in a rack, or, when you place or remove equipment, that the shelf is mounted in the selected rack.

</td></tr><tr><td>

Shelf Start RU

</td><td>

Rack unit where the shelf is placed. The shelf takes this one rack unit, and the equipment is placed on the reserved rack units above it. Required when you add a shelf. The list shows only empty rack units; occupied and reserved rack units are not offered. Read-only when you place or remove equipment on a shelf. Select the rack unit from the list. The form does not accept a value that you type but do not select from the list.

</td></tr><tr><td>

RU to Block

</td><td>

Number of rack units to reserve above **Shelf Start RU** for the equipment. The value must be at least 1. A message under the field shows how many contiguous rack units are available above the start position, and you cannot reserve more than that. To reserve more, choose a lower start position. When you place equipment on a shelf that has no equipment, the field is empty and you enter the value yourself.

</td></tr><tr><td>

Blocked RU range

</td><td>

Read-only. The rack units reserved above the start position, based on **RU to Block**. For example, a start position of RU-24 and an **RU to Block** of 3 shows RU-25 to RU-27.

</td></tr><tr><td>

Equipment items

</td><td>

Equipment to place on the shelf. You can select more than one. Required when you add a shelf; optional when you place or remove equipment on a shelf. The list does not offer equipment that is already installed in a rack. To remove equipment from a shelf, remove it from this field and select **Submit**.**Note:** The equipment must not already be installed in a rack. You can add up to 20 equipment in one submit.

</td></tr></tbody>
</table>**Parent Topic:**[Telecommunications Network Inventory reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/telecommunications-network-inventory-reference.md)

**Related topics**  


[Add or modify multiple equipment in a rack space](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-shelf-rack-slot.md)

