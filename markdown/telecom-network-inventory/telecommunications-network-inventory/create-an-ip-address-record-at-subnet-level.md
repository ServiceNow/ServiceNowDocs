---
title: Create an IP Address record at subnet level
description: Create a single IP Address record that represents an entire IP Subnetwork as one Configuration Item. The IP Address record uses the subnetwork'ss CIDR as its value, rather than a single host address. This method is used when the subnetwork is bound to a service, port, customer, or interface as a single entity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-record-at-subnet-level.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Manage IP addresses, Inventory number allocation, Define inventory records, Use, Telecommunications Network Inventory]
---

# Create an IP Address record at subnet level

Create a single IP Address record that represents an entire IP Subnetwork as one Configuration Item. The IP Address record uses the subnetwork'ss CIDR as its value, rather than a single host address. This method is used when the subnetwork is bound to a service, port, customer, or interface as a single entity.

## Before you begin

Install all required Telecommunications Network Inventory plugins.

The IP Subnetwork must be in an active state \(Life Cycle Stage = Operational and Life Cycle Stage Status = In Use\).

The IP Subnetwork must not have any existing IP Address records created from allocated IPs. If it does, delete those records first, or use this method on a different subnetwork.

Role required: sn\_ni\_core.dc\_ops\_agent, sn\_ni\_core.inventory\_agent

## About this task

This task is the at-subnet-level allocation method. The system creates one IP Address record whose value is the subnetwork's CIDR \(for example, `10.10.1.0/26`\). The record represents the subnetwork as a single CMDB Configuration Item and is linked to the subnetwork through a Contains relationship.

The two IP allocation methods \(from allocated IPs and at subnet level\) are mutually exclusive on a given subnetwork. After the first IP Address record is created by either method, the other method is locked for that subnetwork until all IP Address records are deleted. For more information, see [CMDB relationships for IP address records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cmdb-relationships-for-ip-address-records.md).

This method does not require the subnetwork's allocated IP records to be created first. The IP Address record is bound directly to the subnetwork, not to any individual address slot.

You can also create this IP Address record while you create an IP Network Subnet by using an IP Address Allocation change request. The form includes the **Create IP Address Record** option. For the steps, see [Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Network Inventory Workspace** or **Service Operations Workspace**.

2.  Open the IP Subnetwork record.

    1.  Go to **Inventory Number Allocation** &gt; **IP Network Subnets**.

    2.  Select the subnetwork.

3.  Open the three-dot menu on the record.

4.  Select **Create IP Address Record**.

    **Note:** This menu item is separate from the Create IP Address Records button on the Allocated IP Address tab.

5.  In the confirmation dialog, review the subnetwork details.

6.  Select **OK** to confirm.

    The system creates the IP Address record and displays a confirmation banner:

    ```
    IP Address record created: {Name} ( {CIDR} )
    ```

7.  Review the new IP Address record on the **IP Address** tab.

    The tab count updates to 1. The IP Address record displays the following fields.

    |Field|Description|
    |-----|-----------|
    |Name|The subnetwork's CIDR. Ffor example, `10.10.1.0/26`.|
    |IP Address|The subnetwork's CIDR.|
    |IP version|IP version, such as IPv4 or IPv6. This matches the subnetwork's protocol.|


## Result

The system writes one CMDB relationship: IP Subnetwork → Contains → IP Address. This links the IP Address record to the parent subnetwork. The system does not write a Manages relationship because the IP Address record is not bound to a specific allocated IP slot. For more information, see [CMDB relationships for IP address records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cmdb-relationships-for-ip-address-records.md).

## What to do next

Bind the IP Address record to the service, port, customer, or interface it represents by populating the **Owned By Configuration Item** field on the record.

**Parent Topic:**[Manage IP addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/manage-ip-addresses.md)

**Related topics**  


[Create an IP Address record from allocated IPs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-ip-address-records-from-allocated-ips.md)

[CMDB relationships for IP address records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cmdb-relationships-for-ip-address-records.md)

[IP Address form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-address-form.md)

[Create an IP Subnetwork record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-record.md)

