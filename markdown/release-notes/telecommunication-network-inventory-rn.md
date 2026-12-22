---
title: Telecommunication Network Inventory release notes
description: The ServiceNow Telecommunications Network Inventory application enables network planners to model physical, logical, or virtual networks, support datacenter infrastructure management, and perform design and assign services. See the following sections for release notes by version.The IP Address Allocation change request now follows the hierarchy of IP Address Blocks, IP Network Subnets, and Allocated IP addresses. You can also add a shelf with multiple equipment to a rack, set the rack slot numbering direction for a rack or cabinet, and record the carrier for a telephone number.Telecommunications Network Inventory now supports facility models in inventory templates and provides direct visibility into network interfaces and physical connections from rack and cabinet records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/telecommunication-network-inventory-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Telecommunications, Media, and Technology release notes, Product release notes]
---

# Telecommunication Network Inventory release notes

The ServiceNow® Telecommunications Network Inventory application enables network planners to model physical, logical, or virtual networks, support datacenter infrastructure management, and perform design and assign services. See the following sections for release notes by version.

## About Telecommunication Network Inventory

-   Model and manage physical, logical, and virtual network assets across your telecom infrastructure
-   Design and assign network services with end-to-end visibility across equipment, connections, racks, and IP address space.
-   Visualize network topology, physical connections, and rack configurations to support faster network planning and operational decision-making.
-   Support datacenter infrastructure management with rack space planning, allocation, and visualization.

See [Telecommunications Network Inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/telecom-network-inventory.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Network Inventory Advanced plugin \(sn\_ni\_adv\) by requesting it from the ServiceNow Store. For installation details, see [Install Telecommunications Network Inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/installing-telecommunications-network-inventory.md). Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website to view all the available apps and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


**Parent Topic:**[Telecommunications, Media, and Technology release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/technology-industry-rn-landing.md)

## Version 13.3

The IP Address Allocation change request now follows the hierarchy of IP Address Blocks, IP Network Subnets, and Allocated IP addresses. You can also add a shelf with multiple equipment to a rack, set the rack slot numbering direction for a rack or cabinet, and record the carrier for a telephone number.

### What's new

-   **[IP addresses allocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/exploring-ip-addresses-allocation.md)**

    The IP Address Allocation change request now follows the hierarchy of IP Address Blocks, IP Network Subnets, and Allocated IP addresses. On the change task, you can create an IP Address Block, create an IP Network Subnet under a parent block or subnet, or convert the CIDR of an IP Network Subnet to Allocated IP addresses. Each operation supports IPv4 and IPv6, and the form checks the CIDR, Managed Network, uniqueness, and active state of the parent or subnet before it creates a record.

-   **[Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md)**

    When you create an IP Network Subnet by using a change request, you can select Create IP Address Record to also create one IP Address record that represents the subnet and is linked to it by a Contains relationship.

-   **[Add or modify multiple equipment in a rack space](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/add-equipment-shelf-rack-slot.md)**

    Add a shelf to a rack and place multiple equipment on it in a single change task, or place and remove equipment on a shelf that is already in the rack. A shelf is a horizontal platform or tray mounted inside a server or network rack to hold equipment. Choose the shelf start position and the number of rack units to reserve. The form shows how many contiguous rack units are available and does not let you reserve more than that.

-   **[Visualizing a rack or cabinet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/visualization-of-rack.md)**

    Set the numbering direction of rack units for an individual rack or cabinet. Previously, you could set the direction only on the rack model. When you create a rack or cabinet by using a change request, select Bottom to top or Top to bottom in the Rack Slot Sequence field, or leave the field empty to use the direction of the rack model. The rack view then numbers the rack units in that direction.

-   **[Inventory number allocation fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/inventory-number-allocation-fields.md)**

    Record the carrier for an individual telephone number, which helps when a ported-in or ported-out number has a different carrier than its block. The Telephone Number Carrier field is optional. It appears as a column in the telephone number list and on the Network Inventory form view. In the Network Inventory Workspace list, the column is not shown by default; you can add it by using Edit List. Telephone numbers that belong to a block have this field empty by default, and their carrier still comes from the block.


### What's changed

-   **[Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/change_request_forms.md)**

    The Operation Type field on the IP Address Allocation change task now offers Create IP Address Block, Create IP Network Subnet, and Convert IP Network Subnet CIDR to Allocated IP. On the subnet form, the Name field is now Subnet name and the IP pool field is now Parent.

-   **[Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md)**

    Creating an IP Network Subnet by using a change request now requires an active parent. The parent must have Life Cycle Stage = Operational and Life Cycle Stage Status = In Use.

-   **[Create Allocated IPs for a subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/convert-a-subnetwork-cidr-to-allocated-ips-by-using-a-change-request.md)**

    Converting an IP Network Subnet CIDR to Allocated IP addresses by using a change request now works on the one subnet you select. The system asks you to confirm the number of IP addresses to create, creates up to 64 addresses \(a /26 subnet for IPv4, a /122 subnet for IPv6\), and stops with a message if the subnet is not active or already has Allocated IP addresses.

-   **[AI in Telecommunication Network Inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/ai-in-telecommunication-network-inventory.md)**

    Skills, agentic workflows, and AI agents are inactive by default. To activate a skill, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To activate an AI agent or an agentic workflow, see [Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-aia-new.md).


## Version 13.0

Telecommunications Network Inventory now supports facility models in inventory templates and provides direct visibility into network interfaces and physical connections from rack and cabinet records.

### What's new

-   **[Viewing rack or cabinet equipment details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/viewing-rack-or-cabinet-equipment-details.md)**

    View all network interfaces and physical connections for equipment in a rack or cabinet directly from the rack or cabinet record.

-   **[Create an inventory template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/create-inventory-templates.md)**

    You can now create inventory templates that reference facility models. The full flow: facility model, inventory template, change request, and change task is now supported end to end.

-   **[Query range access for TNI tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/query-range-access-for-tni-tables.md)**

    Added query range access control lists to 23 TNI tables. These include 14 NI Core tables, 2 CMDB CI class model tables, 6 TNI CMDB CI tables, and the Phone Territory table. Authenticated users with existing read roles automatically receive query range access. No new roles are required.


### What's changed

-   **[Define a network model relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/create-network-model-relationships.md)**
    -   Hardware models visible in Inventory Template picker: Template Managers can now select hardware models \(cmdb\_hardware\_product\_model\) from the Inventory Model picker when creating or editing an inventory template. Previously, models of this type were not visible in the picker if they were not tagged with a TNI inventory category. Hardware models created anywhere in the model catalog are now always included in the picker.
    -   Parent Model selection retained when relationship type changes: When a Catalog Manager changes the relationship type after already selecting a Parent Model, the selected model value is now retained if it is a valid model type. Previously, changing the relationship type could clear a validly selected Parent Model value.
-   **[Create an equipment model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/create-equipment-models.md)**

    All model types are made visible in Model Relationship Parent Model picker: Catalog Managers can select any model type, including hardware models and product models, as the Parent Model when creating a model relationship, regardless of which relationship type is selected.


