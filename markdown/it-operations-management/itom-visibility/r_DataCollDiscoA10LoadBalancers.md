---
title: A10 load balancer discovery
description: Discovery and Service Mapping uses patterns to collect information about A10 load balancers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/r\_DataCollDiscoA10LoadBalancers.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Load balancers, Network device discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# A10 load balancer discovery

Discovery and Service Mapping uses patterns to collect information about A10 load balancers.

**Note:** Probe-to-pattern migration is supported for the New York release and later. See the knowledge article [KB0694477](https://support.servicenow.com/kb_view.do?sysparm_article=KB0694477) for more information.

The following patterns support the A10 load balancer discovery:

-   A10 Load Balancer
-   A10 Load Balancer SSH
-   A10

The A10 IP Source NAT \(Network Address Translator\) is an extension of the A10 Load Balancer Pattern. The IP Source NAT Pattern extension discovers IP Source NAT pools. This extension is available on Store from the February 2023 release, Store version 1.0.98.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Prerequisites

-   **Credentials**

    Configure [SNMP credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/c_SNMPCredentials.md) or \(optionally\) [SSH credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/r_SSHCredentialsForm.md).

-   **Discovery and Service Mapping Patterns application**

    To discover A10 load balancer partitions, deploy Discovery and Service Mapping Patterns application 1.0.98 release from the ServiceNow Store.


## Data collected by Discovery during horizontal discovery

<table id="table_hsy_ql3_cy"><thead><tr><th>

Table and field

</th><th>

Description

</th></tr></thead><tbody><tr class="sub-head"><td class="sub-head" colspan="2">

A10 Load Balancer \[cmdb\_ci\_lb\_a10\]

</td></tr><tr><td>

Serial number \[serial\_number\]

</td><td>

Serial number of the load balancer.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

Load Balancer Interface \[cmdb\_ci\_lb\_interface\]

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the load balancer interface.

</td></tr><tr><td>

MAC Address \[mac\_address\]

</td><td>

MAC address of the load balancer interface, in the following format: 55:0d:f9:98:3i:ae.

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the load balancer interface.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

Load Balancer Pool \[cmdb\_ci\_lb\_pool\]

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the load balancer pool.

</td></tr><tr><td>

Load balancing method \[load\_balancing\_method\]

</td><td>

The method used by the load balancer.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

Load Balancer Pool Member \[cmdb\_ci\_lb\_pool\_member\]

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the pool member.

</td></tr><tr><td>

IP Address \[ip\_address\]

</td><td>

IP address of the pool member host.

</td></tr><tr><td>

Service port \[service\_port\]

</td><td>

Port used by the pool member.

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the load balancer pool members.

</td></tr><tr><td>

Pool \[pool\]

</td><td>

Pool member.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

Load Balancer Services \[cmdb\_ci\_lb\_service\]

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the load balancer, in the following format: &lt;LB name&gt;:&lt;LB port&gt;.

</td></tr><tr><td>

IP Address \[ip\_address\]

</td><td>

IP address of the FQDN.

</td></tr><tr><td>

Port \[port\]

</td><td>

Port of the load balancer.

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the load balancer service.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the load balancer service.

</td></tr><tr><td>

Pool \[pool\]

</td><td>

Pool member of the load balancer service.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

DNS \[cmdb\_ci\_dns\_name\]

</td></tr><tr><td>

Name \[name\]

</td><td>

DNS name.

</td></tr><tr><td>

IP Address \[ip\_address\]

</td><td>

DNS IP address.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

A10 Load Balancer Partition \[cmdb\_ci\_lb\_a10\_partition\]

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the partition.

</td></tr><tr><td>

Index \[index\]

</td><td>

Partition ID. An admin assigns this ID in the process of creating a partition.

</td></tr><tr><td>

Max Aflex \[max\_aflex\]

</td><td>

Maximum number of aFleX scripts that can belong to the partition.

</td></tr><tr><td>

Admin Count \[admin\_count\]

</td><td>

Number of admins assigned to the partition.

</td></tr><tr><td>

L3V \[l3v\]

</td><td>

Value indicating whether Layer 2/3 virtualization is enabled for the partition.

</td></tr><tr><td class="sub-head" colspan="2">

Network Adapter \[cmdb\_ci\_network\_adapter\]

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the network adapter.

</td></tr><tr><td>

Mac address \[mac\_address\]

</td><td>

MAC address of the network adapter.

</td></tr><tr><td>

Alias \[alias\]

</td><td>

Alias of the network adapter.

</td></tr><tr><td>

IP Address \[ip\_address\]

</td><td>

IP address of the network adapter.

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the network adapter.

</td></tr><tr><td>

Netmask \[netmask\]

</td><td>

Netmask of the network adapter.

</td></tr><tr><td>

PrimaryIP \[primaryIP\]

</td><td>

PrimaryIP address of the network adapter.

</td></tr><tr><td class="sub-head" colspan="2">

IP Address \[cmdb\_ci\_ip\_address\]

</td></tr><tr><td>

IP Address \[ip\_address\]

</td><td>

IP address.

</td></tr><tr><td>

Netmask \[netmask\]

</td><td>

Netmask to which the IP address belongs.

</td></tr><tr><td>

Version \[version\]

</td><td>

IP version.

</td></tr><tr><td>

Operational Status \[operational\_status\]

</td><td>

Operational status of the IP address.

</td></tr><tr><td class="sub-head" colspan="2">

SNAT IP Pool \[cmdb\_ci\_snat\_ip\_pool\]

</td></tr><tr><td>

NAT Pool Failed \[nat\_pool\_failed\]

</td><td>

The total misses in the pool.

</td></tr><tr><td>

HA Group \[ha\_group\]

</td><td>

High Availability group number associated with the NAT pool.

</td></tr><tr><td>

NET Mask \[net\_mask\]

</td><td>

Netmask of the NAT pool address range.

</td></tr><tr><td>

NAT Pool Total Free \[nat\_pool\_total\_free\]

</td><td>

The total of free addresses in the pool.

</td></tr><tr><td>

NAT Pool Total Used \[nat\_pool\_total\_usage\]

</td><td>

The total of used addresses in the pool.

</td></tr><tr><td>

NAT Pool Port Usage \[nat\_pool\_total\_used\]

</td><td>

The total port usage in the pool.

</td></tr><tr><td>

NAT Pool End Address \[nat\_pool\_end\_address\]

</td><td>

The IP NAT pool end address \(IPv4 or IPv6\).

</td></tr><tr><td>

NAT Pool Start Address \[nat\_pool\_start\_address\]

</td><td>

The IP NAT pool start address \(IPv4 or IPv6\).

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

A unique identifier for the NAT pool, assigned by the A10 device.

</td></tr><tr><td>

Configuration Item \[cmdb\_ci\]

</td><td>

References the A10 Load Balancer \[cmdb\_ci\_lb\_a10\] table.

</td></tr></tbody>
</table>\[Omitted image "A10-components.png"\] Alt text: A10 load balancer Dependency Views map

## CI relationships and references

These relationships and references are created to support A10 load balancer discovery: References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI|Relationship|CI|
|---|------------|---|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Owns::Owned by|Network Adapter \[cmdb\_ci\_network\_adapter\]|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Owns::Owned by|IP Address \[cmdb\_ci\_ip\_address\]|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Uses::Used by|Router Interface \[dscy\_router\_interface\]|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Owns::Owned by|Load Balancer Interface \[cmdb\_ci\_lb\_interface\]|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Owns::Owned by|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|
|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|Owns::Owned by|Load Balancer Pool Member \[cmdb\_ci\_lb\_pool\_member\]|
|Load Balancer Service \[cmdb\_ci\_lb\_service\]|Used by::Uses|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|
|Load Balancer Service \[cmdb\_ci\_lb\_service\]|Runs on::Runs|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|DNS Name \[cmdb\_ci\_dns\_name\]|Uses::Used by|IP Address \[cmdb\_ci\_ip\_address\]|
|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|Owns::Owned by|Source NAT IP Pool \[cmdb\_ci\_snat\_ip\_pool\]|

|CI/Table|Field|Referenced CI|
|--------|-----|-------------|
|Network Adapter \[cmdb\_ci\_network\_adapter\]|Configuration Item \[cmdb\_ci\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Router Interface \[dscy\_router\_interface\]|Configuration Item \[cmdb\_ci\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Load Balancer Interface \[cmdb\_ci\_lb\_interface\]|Load balancer \[load\_balancer\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|Load balancer \[load\_balancer\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Load Balancer Pool Member \[cmdb\_ci\_lb\_pool\_member\]|Pool \[pool\]|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|
|Load Balancer Pool Member \[cmdb\_ci\_lb\_pool\_member\]|Load balancer \[load\_balancer\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Load Balancer Service \[cmdb\_ci\_lb\_service\]|Pool \[pool\]|Load Balancer Pool \[cmdb\_ci\_lb\_pool\]|
|Load Balancer Service \[cmdb\_ci\_lb\_service\]|Load balancer \[load\_balancer\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|IP Address \[cmdb\_ci\_ip\_address\]|Nic \[nic\]|Network Adapter \[cmdb\_ci\_network\_adapter\]|
|Source NAT IP Pool \[cmdb\_ci\_snat\_ip\_pool\]|Configuration Item \[cmdb\_ci\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|
|Serial Number \[cmdb\_serial\_number\]|Configuration Item \[cmdb\_ci\]|A10 Load Balancer \[cmdb\_ci\_lb\_a10\]|

## Data collected by Service Mapping during top-down discovery

Service Mapping discovers the connections between the A10 load balancers and applications in the deployment.

**Parent Topic:**[Load balancer discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/c_LoadBalancers.md)

