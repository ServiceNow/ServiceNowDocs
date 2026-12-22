---
title: Create an IP Network Subnet by using a change request
description: Create an IPv4 or IPv6 IP Network Subnet under a parent IP Address Block or IP Network Subnet by using a change request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Using Design &amp; Assign Network, Use, Telecommunications Network Inventory]
---

# Create an IP Network Subnet by using a change request

Create an IPv4 or IPv6 IP Network Subnet under a parent IP Address Block or IP Network Subnet by using a change request.

## Before you begin

Role required: `sn_ni_core.inventory_agent`

Network Inventory Advanced must be active.

A change request that uses the IP Address Allocation change model exists. For more information, see [Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md).

The parent IP Address Block or IP Network Subnet is active \(Life Cycle Stage = Operational and Life Cycle Stage Status = In Use\).

## About this task

Create an IP Network Subnet, for IPv4 or IPv6, under a parent IP Address Block or IP Network Subnet from an IP Address Allocation change request. You can also create an IP Address record for the subnet.

## Procedure

1.  In the change request, open the **Change Tasks** related list, and then select the change task.

2.  Select the **Task Attributes** tab.

3.  For **Operation Type**, select **Create IP Network Subnet**.

4.  In the **Parent** field, search for and select the parent IP Address Block or IP Network Subnet.

    If the parent has a Managed Network, the **Managed Network** field is filled in from the parent and is read-only. The **CIDR** field shows the hint "Must be a subnet of \{parent CIDR\}".

5.  Fill in the remaining fields.

    For field descriptions, see the IP Address Allocation form tables in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md). For CIDR rules, see [CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md) and [Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md).

    If the CIDR is not valid, is outside the parent range, or is identical to the parent, an error message appears under the **CIDR** field when you leave it.

6.  To create one IP Address record that represents the subnet, select **Create IP Address Record**.

    The IP Address record uses the subnet CIDR as its value and is linked to the subnet by a Contains relationship. This option is not available when the subnet is not **Operational** and **In Use**.

7.  Select **Submit**.

    If the CIDR duplicates a subnet under the same parent, an error message appears and the system does not create the subnet. If the CIDR overlaps another subnet under the same parent, a warning asks whether to continue. Select **OK** to create the subnet, or **Cancel** to return to the form. If the parent is not active, an error message appears.

    The system creates the IP Network Subnet. The message "&lt;subnet name&gt; is updated successfully" appears, the change task closes, the **Task Attributes** tab no longer appears, and the **Configuration item** field shows the new subnet. If you selected **Create IP Address Record**, the system also creates the IP Address record and relates it to the subnet.

    The IP Network Subnet is stored as one record in the Managed IP Network Subnet table \(`cmdb_ci_ip_network_subnet`\). It is linked to its parent IP Address Block or IP Network Subnet through the **Parent** field. If you selected **Create IP Address Record**, the IP Address record is stored in the IP Address table \(`cmdb_ci_ip_address`\), and a Contains relationship is created with the subnet as the parent and the IP Address record as the child. No other relationship records are created.


## What to do next

Optional: to add network inventory attributes, open the record and select **Set Inventory Attributes**.

**Parent Topic:**[Instantiating your network inventory by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.md)

**Related topics**  


[Create an IP Address record at subnet level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-record-at-subnet-level.md)

[CMDB relationships for IP address records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cmdb-relationships-for-ip-address-records.md)

[Create an IP Address Block by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-by-using-a-change-request.md)

[Create Allocated IPs for a subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/convert-a-subnetwork-cidr-to-allocated-ips-by-using-a-change-request.md)

[Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md)

[CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md)

