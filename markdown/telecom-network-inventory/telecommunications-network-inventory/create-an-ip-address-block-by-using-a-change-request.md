---
title: Create an IP Address Block by using a change request
description: Create a top-level IPv4 or IPv6 IP Address Block from a change request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-by-using-a-change-request.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Using Design &amp; Assign Network, Use, Telecommunications Network Inventory]
---

# Create an IP Address Block by using a change request

Create a top-level IPv4 or IPv6 IP Address Block from a change request.

## Before you begin

Role required: `sn_ni_core.inventory_agent`

Network Inventory Advanced must be active.

A change request that uses the IP Address Allocation change model exists. For more information, see [Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md).

## Procedure

1.  In the change request, open the **Change Tasks** related list, and then select the change task.

2.  Select the **Task Attributes** tab.

3.  For **Operation Type**, select **Create IP Address Block**.

    **Create IP Address Block** is selected by default.

4.  Fill in the fields.

    For field descriptions, see the IP Address Allocation form tables in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md). For CIDR rules, see [CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md).

    If the CIDR is not valid, an error message appears under the **CIDR** field when you leave it.

5.  Select **Submit**.

    If the CIDR overlaps an existing IP Address Block, a warning asks whether to continue. Select **OK** to create the block, or **Cancel** to return to the form without creating it. If the CIDR duplicates an existing block, an error message appears and the system does not create the block.

    The system creates the IP Address Block. The message "&lt;block name&gt; is updated successfully" appears, the change task closes, the **Task Attributes** tab no longer appears, and the **Configuration item** field shows the new block. The block opens with the **Details**, **IP Subnetwork**, and **Packs** tabs.

    The IP Address Block is stored as one record in the Managed IP Pool table \(`cmdb_ci_ip_pool`\). No relationship records are created. IP Network Subnets that you create later are linked to the block through their **Parent** field.


## What to do next

Optional: to add network inventory attributes, open the record and select **Set Inventory Attributes**.

**Parent Topic:**[Instantiating your network inventory by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.md)

**Related topics**  


[Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md)

[Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md)

[CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md)

[Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md)

