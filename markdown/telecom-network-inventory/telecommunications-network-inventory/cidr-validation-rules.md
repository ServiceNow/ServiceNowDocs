---
title: CIDR validation rules for IP Address Blocks and IP Subnetworks
description: The CIDR value entered on an IP Address Block or IP Subnetwork record is validated when the record is saved. Invalid CIDR values are rejected with an inline error message; the record cannot be saved until the value passes all rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/cidr-validation-rules.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Reference, Telecommunications Network Inventory]
---

# CIDR validation rules for IP Address Blocks and IP Subnetworks

The CIDR value entered on an IP Address Block or IP Subnetwork record is validated when the record is saved. Invalid CIDR values are rejected with an inline error message; the record cannot be saved until the value passes all rules.

The same validation applies to both IPv4 and IPv6, with the protocol-specific differences noted in each rule.

On the IP Address Allocation change request, these messages appear under the CIDR field when you leave it.

## Format and value rules

These rules apply to every CIDR value, whether on an IP Address Block or an IP Subnetwork.

<table id="format-value-rules-table"><thead><tr><th>

Rule

</th><th>

What’s checked

</th><th>

Rejected example

</th><th>

Error message

</th></tr></thead><tbody><tr><td>

Valid CIDR format

</td><td>

The value is well-formed CIDR notation: an IP address, a slash, and a prefix length.

</td><td>

192.168.1.0 \(no prefix\)

</td><td>

"Invalid CIDR format: Valid CIDR should contain exactly one slash" \(the same message appears for IPv6\)

</td></tr><tr><td>

Valid prefix range

</td><td>

IPv4 prefix is 1–32. IPv6 prefix is 1–128.

</td><td>

10.0.0.0/55 \(or any prefix of /0\)

</td><td>

"Invalid CIDR format: Prefix must be a number between 1 and 32 inclusive" \(IPv4\)"Invalid IPv6 CIDR format: Prefix must be a number between 1 and 128 inclusive" \(IPv6\)

</td></tr><tr><td>

Valid IP address

</td><td>

The address portion is a syntactically valid IPv4 or IPv6 address.

</td><td>

192.168.1.300/24 \(octet &gt; 255\)

</td><td>

"Invalid CIDR format: Please enter valid IP Address"

</td></tr><tr><td>

Valid IPv6 characters

</td><td>

An IPv6 address contains only hexadecimal characters.

</td><td>

2001:db8:zz::/48

</td><td>

"Invalid IPv6 CIDR format: Address contains non-hexadecimal characters"

</td></tr><tr><td>

Host bits zero

</td><td>

The address portion is the network address — all host bits are zero relative to the prefix.

</td><td>

172.16.5.10/24 \(should be 172.16.5.0/24\)

</td><td>

"Invalid CIDR format: Must be a valid IPv4/IPv6 network address matching the prefix"

</td></tr></tbody>
</table>**Parent Topic:**[Telecommunications Network Inventory reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/telecommunications-network-inventory-reference.md)

**Related topics**  


[Hierarchy rules for IP Subnetworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/hierarchy-rules-for-ip-subnetworks.md)

[Create an IP Address Block record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-record.md)

[Create an IP Subnetwork record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-record.md)

[IP Address Block form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-address-block-form.md)

[IP Subnetwork form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/ip-subnetwork-form.md)

