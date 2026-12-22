---
title: TNI CI Attributes form
description: The TNI CI Attributes form enables you to create the Telecommunications Network Inventory attribute details for a network inventory in the Telecommunications Network Inventory application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/ci-attribue-form.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Reference, Telecommunications Network Inventory]
---

# TNI CI Attributes form

The TNI CI Attributes form enables you to create the Telecommunications Network Inventory attribute details for a network inventory in the Telecommunications Network Inventory application.

<table id="table_gcm_h11_5vb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration item

</td><td>

Configuration item \(CI\) of the network inventory asset.

</td></tr><tr><td>

Network domain

</td><td>

Domain of ownership and responsibility for this network asset or connection. Select one of the following options:

-   **Mobility**

Represents wireless devices and connections.

-   **Telco**

Represent the edge or access networks.

-   **Core**

Represents the core network infrastructure.


</td></tr><tr><td>

Inventory category

</td><td>

Type of inventory.

</td></tr><tr><td>

Inventory template

</td><td>

Inventory template if any.

</td></tr><tr><td>

Equipment CLLI

</td><td>

Assigned equipment Common Location Identifier Code \(CLLI\) for this network asset. The North American telecommunications industry uses the CLLI code to specify the location and function of telecommunications equipment.

</td></tr><tr><td>

Rack Slot Sequence

</td><td>

Direction in which the rack units of this rack or cabinet are numbered in the rack view. Select **Bottom to top** or **Top to bottom**. If you leave the field empty, the rack or cabinet uses the RU numbering direction of its rack model. This field appears only for racks and cabinets.

</td></tr><tr><td>

Site

</td><td>

Network site or data center in which the network inventory asset is installed. Click the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) and select a network site. To learn more, see [be43dd816efb936e2eb2535d35766c61b2d804a6.dita](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/define-tni-sites.md).

</td></tr><tr><td>

Distinguished name

</td><td>

Alternate name reference for the network asset that is based on the concatenated names and IDs from the other related network assets.

</td></tr><tr><td>

Type

</td><td>

Optional user-defined type code that you use to categorize the types of the various network entities or assets. Select the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) and select a type code.

</td></tr><tr><td>

Role

</td><td>

Optional user-defined role code that you use to categorize the roles or purposes of the various network entities or assets. Select the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) and select a role code.

</td></tr><tr><td>

Function

</td><td>

Optional user-defined function code that you use to categorize the functions of the various network entities or assets. Select the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) and select a function code.

</td></tr><tr><td>

Unit position

</td><td>

Unit position of this network asset.

</td></tr><tr><td>

Access identifier

</td><td>

Not applicable.

</td></tr><tr><td>

Date of last maintenance

</td><td>

Date that this network asset was last serviced.

</td></tr><tr><td>

Is Alarmable

</td><td>

Option that designates if an alarm system can be assigned to this network asset.

</td></tr><tr><td>

Replaceable

</td><td>

Option that designates if this network asset can be replaced if it malfunctions or is affected by a network outage.

</td></tr><tr><td>

Spare

</td><td>

Option that designates if this network asset is a spare.

</td></tr><tr><td>

Operation notes

</td><td>

Free-form operation note text for this network asset. For example, `Check diesel fuel for generator`.

</td></tr></tbody>
</table>**Parent Topic:**[Telecommunications Network Inventory reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/telecommunications-network-inventory-reference.md)

**Related topics**  


[Create a telecommunications equipment instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/define-equipment-type.md)

