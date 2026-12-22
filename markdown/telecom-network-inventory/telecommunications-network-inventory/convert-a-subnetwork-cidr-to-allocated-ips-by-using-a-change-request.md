---
title: Create Allocated IPs for a subnet by using a change request
description: Create an Allocated IP record for every address in the CIDR of an existing IP Network Subnet, for IPv4 or IPv6, from an IP Address Allocation change request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/convert-a-subnetwork-cidr-to-allocated-ips-by-using-a-change-request.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Using Design &amp; Assign Network, Use, Telecommunications Network Inventory]
---

# Create Allocated IPs for a subnet by using a change request

Create an Allocated IP record for every address in the CIDR of an existing IP Network Subnet, for IPv4 or IPv6, from an IP Address Allocation change request.

## Before you begin

Role required: `sn_ni_core.inventory_agent`

Network Inventory Advanced must be active.

A change request that uses the IP Address Allocation change model exists. For more information, see [Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md).

The IP Network Subnet is active \(Life Cycle Stage = Operational and Life Cycle Stage Status = In Use\), has no Allocated IP addresses, and holds 64 or fewer addresses \(/26 or smaller for IPv4, /122 or smaller for IPv6\).

## About this task

When you select the subnet, the system checks it in the background. The subnet must be active, must not already have Allocated IP addresses, and must be within the size limit. If a check fails, the form shows the error when you select **Submit**. If the checks pass, **Submit** shows the confirmation prompt.

## Procedure

1.  In the change request, open the **Change Tasks** related list, and then select the change task.

2.  Select the **Task Attributes** tab.

3.  For **Operation Type**, select **Convert IP Network Subnet CIDR to Allocated IP**.

4.  In the **IP Network Subnet** field, search for and select the subnet.

5.  Select **Submit**.

    The system prompts: "You are about to allocate \{N\} IP addresses for \{CIDR\}? Do you want to continue?"

6.  Select **OK** to continue, or **Cancel** to return to the form without creating anything.

    The system creates an Allocated IP record for each address in the subnet. The message "&lt;subnet name&gt; is updated successfully" appears and the change task closes. The Allocated IP records are stored in the Allocated IP Address table \(`cmdb_ci_allocated_ip_address`\), one record for each address, and belong to the subnet. A Members relationship is also created for each record, with the subnet as the parent and the Allocated IP record as the child. The system flags reserved addresses automatically. For the reserved-address rules, see [Bulk allocation limits for allocated IP addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/bulk-allocation-limits-for-allocated-ip-addresses.md).


## What to do next

Optional: to add network inventory attributes, open the record and select **Set Inventory Attributes**.

**Parent Topic:**[Instantiating your network inventory by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.md)

**Related topics**  


[Allocate IP address slots in a subnetwork](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/allocate-ip-address-slots-in-a-subnetwork.md)

[Bulk allocation limits for allocated IP addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/bulk-allocation-limits-for-allocated-ip-addresses.md)

[Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md)

