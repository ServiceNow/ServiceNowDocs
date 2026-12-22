---
title: IP addresses allocation
description: Using the IP address allocation, you can create, view, and update IP Address Blocks and IP Subnetworks. You can also manage allocated IP addresses and IP addresses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/exploring-ip-addresses-allocation.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 10
breadcrumb: [IP address management, Inventory number allocation, Explore, Telecommunications Network Inventory]
---

# IP addresses allocation

Using the IP address allocation, you can create, view, and update IP Address Blocks and IP Subnetworks. You can also manage allocated IP addresses and IP addresses.

The following diagram shows how IP Address Blocks, IP Network Subnets, Allocated IPs, and IP Addresses relate, and which IP Address Allocation change request operation creates each one.

\[Omitted image "ip-allocation-hierarchy.png"\] Alt text: An IP Address Block is the parent of IP Network Subnets through the Parent pool field. An IP Network Subnet can be the parent of nested IP Network Subnets through the same field. An IP Network Subnet is related to Allocated IPs by a Members relationship and to IP Addresses by a Contains relationship. An Allocated IP is related to an IP Address by a Managed by relationship. Three change request functions create these records.

## IP address tables

-   **IP Address Block**

    A top-level range of IP addresses expressed as a CIDR. The user interface label IP Address Block refers to the underlying Managed IP Pool class. For the fields, see [IP Address Block form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-address-block-form.md). For the CIDR rules, see [CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md).

-   **IP Subnetwork**

    An operational subdivision of an IP Address Block. An IP Subnetwork can itself be the parent of further nested IP Subnetworks, which lets you subdivide IP address space to any depth. For the fields, see [IP Subnetwork form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-subnetwork-form.md). For the rules that apply to subnetworks, see [Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md).

-   **Allocated IP address**

    A single address slot within an IP Subnetwork's CIDR. Allocated IP address records carry two flags. **Is Reserved** is set automatically for structurally unassignable addresses. **Is Managed** is set automatically when an IP Address record is created from this slot.

-   **IP address**

    The active CMDB record for an address. It can represent a single host address within a subnetwork, created from an allocated IP. Alternatively, it can represent the entire subnetwork by using the subnetwork's CIDR as its value.

-   **Managed Network**

    A network scope within which an IP Address Block's CIDR must be unique. The same CIDR may exist in different Managed Networks without conflict. The Managed Network assigned to an IP Address Block propagates to its IP Subnetworks and cannot be changed at a lower level. For more information, see [Create a managed network](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_managed_network.md).


## IP allocation methods

An IP Subnetwork uses one of two methods to create IP address records. The two methods are mutually exclusive: A subnetwork may use one or the other, but never both at the same time.

-   From allocated IPs: The user selects one or more allocated IP records on a subnetwork and creates a corresponding IP address record for each selected slot. Each new IP address record uses the host address as its value. This method is appropriate when individual addresses are being assigned to devices, interfaces, or services.
-   At subnet level: A single IP address record is created for the subnetwork as a whole. The IP address record uses the subnetwork's CIDR as its value, rather than a single host address. This method is appropriate when the subnetwork is bound to a service, port, customer, or interface.

After the first IP address record is created on a subnetwork by either method, the other method is locked for that subnetwork. To switch methods, delete the existing IP address records. Deleting IP address records preserves the underlying allocated IP slots.

## Ways to work with IP address records

You can create and manage IP Address Blocks, IP Network Subnets, and Allocated IP addresses in two ways. Both ways use the same CIDR rules, hierarchy rules, active-state requirements, and bulk allocation limits.

-   From the records: Work directly from an IP Address Block or an IP Subnetwork record in Network Inventory Workspace. You can create IP Address Blocks and subnetworks \(including nested subnetworks\), allocate IP address slots in bulk, and create IP Address records from selected Allocated IPs or for a subnetwork as a whole. For the steps, see [Create an IP Address Block record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-record.md), [Create an IP Subnetwork record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-record.md), [Allocate IP address slots in a subnetwork](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/allocate-ip-address-slots-in-a-subnetwork.md), [Create an IP Address record from allocated IPs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-ip-address-records-from-allocated-ips.md), and [Create an IP Address record at subnet level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-record-at-subnet-level.md).
-   By using a change request: Use an IP Address Allocation change request. On the change task, you can create an IP Address Block, create an IP Network Subnet under a parent block or subnet, or create Allocated IP addresses for a subnet. When you create a subnet, you can also create one IP Address record for it. For the steps, see [Create an IP Address Block by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-by-using-a-change-request.md), [Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md), and [Create Allocated IPs for a subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/convert-a-subnetwork-cidr-to-allocated-ips-by-using-a-change-request.md).

## Active state required for operations

A record must be in an active state before child records or IP allocations can be created against it. A record is active when the Life Cycle Stage is **Operational** and the Life Cycle Stage Status is **In Use**. Any other combination of values prevents the creation of subnetworks beneath the record or the allocation of addresses from it. For the rules that apply when you create a subnetwork, see [Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md).

## Reserved addresses

When allocated IP records are generated for a subnetwork, addresses that are structurally unassignable are flagged automatically with **Is Reserved** = **True**. The rule differs by protocol. For IPv4, the first address \(the network address\) and the last address \(the broadcast address\) are reserved. A /31 IPv4 subnet reserves no addresses \(RFC 3021\); a /32 IPv4 subnet reserves no addresses. For IPv6, only the first address — the Subnet Router Anycast address \(RFC 4291\) — is reserved. IPv6 has no broadcast address. A /128 IPv6 subnet reserves no addresses. For the size limit for bulk allocation and the messages that appear, see [Bulk allocation limits for allocated IP addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/bulk-allocation-limits-for-allocated-ip-addresses.md).

## CMDB relationships

Every IP Address record participates in standard ServiceNow CMDB relationships. The relationships created depend on the method used. When IP Address records are created from selected Allocated IPs, the system writes two relationships per record. The first is a Managed by relationship, with the Allocated IP record as the parent and the IP Address record as the child, linking the new record to its source slot. The second is an IP Subnetwork Contains IP Address relationship, linking it to the subnetwork. When a single IP Address record is created at the subnetwork level, only the IP Subnetwork Contains IP Address relationship is created.

Both relationship types are visible on each IP Address record's Related Items panel and in the Dependency View.

**Related topics**  


[Create an IP Address Block record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-record.md)

[Create an IP Subnetwork record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-record.md)

[Allocate IP address slots in a subnetwork](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/allocate-ip-address-slots-in-a-subnetwork.md)

[Create an IP Address record from allocated IPs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-ip-address-records-from-allocated-ips.md)

[Create an IP Address record at subnet level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-record-at-subnet-level.md)

[Create a managed network](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_managed_network.md)

[CIDR validation rules for IP Address Blocks and IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.md)

[Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md)

[Bulk allocation limits for allocated IP addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/bulk-allocation-limits-for-allocated-ip-addresses.md)

[IP Address Block form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-address-block-form.md)

[IP Subnetwork form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-subnetwork-form.md)

