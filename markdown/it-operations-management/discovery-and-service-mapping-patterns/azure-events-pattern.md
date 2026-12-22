---
title: Azure Events pattern-based discovery
description: Discovery uses event patterns to update Microsoft Azure Cloud component data in near real-time. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-events-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-06-18"
reading_time_minutes: 8
keywords: [Azure Events, Azure event discovery, Azure patterns]
breadcrumb: [Microsoft Azure discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Azure Events pattern-based discovery

Discovery uses event patterns to update Microsoft Azure Cloud component data in near real-time. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Pattern-based discovery and mapping requirements

Verify the Azure discovery prerequisites section in [Microsoft Azure Cloud discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-cloud-discovery-patterns.md).

## Verify the REST API permissions

Download the [Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx) so you can grant user permissions required for running the Discovery patterns. In addition to permissions, the spreadsheet also includes useful information such as pattern names, types, CI Classes, and links to vendor documentation. New patterns are available quarterly, so check periodically to be sure you have the latest version of the spreadsheet.

## Events discovered by Discovery during horizontal discovery

Discovery uses patterns to find events created for Microsoft Azure Cloud components. If there are events that indicate the change of state in one of the Microsoft Azure Cloud components, it triggers the discovery of Microsoft Azure Cloud components using the patterns.

Event patterns monitor changes to Microsoft Azure Cloud resources and update the CIs that the parent discovery patterns populate.

<table id="table_fmp_4td_mmb"><thead><tr><th>

Pattern

</th><th>

CI

</th><th>

Parent pattern

</th></tr></thead><tbody><tr><td>

Azure Application LB Event

</td><td>

Cloud Load Balancer \[cmdb\_ci\_cloud\_load\_balancer\]

</td><td>

-   Azure - Application LB \(LP\).

For more information, see [Azure Application LB pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-application-lb-pattern.md).

-   Azure Application Gateway \(LP\).

For more information, see [Microsoft Azure Application Gateway discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-application-gateway-discovery.md).


</td></tr><tr><td>

Azure Availability Set Event

</td><td>

Availability Set \[cmdb\_ci\_availability\_set\]

</td><td>

Azure - Availability Set \(LP\).For more information, see [Azure availability sets discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-availability-sets-patterns.md).

</td></tr><tr><td>

Azure Classic LB Event

</td><td>

Cloud Load Balancer \[cmdb\_ci\_cloud\_load\_balancer\]

</td><td>

Azure - Classic LB \(LP\).For more information, see [Azure Classic Load Balancer pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-classic-load-balancer-pattern.md).

</td></tr><tr><td>

Azure DataBase Event

</td><td>

Cloud DataBase \[cmdb\_ci\_cloud\_database\]

</td><td>

Azure DataBase \(LP\).For more information, see [Azure Database pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-database-pattern.md).

</td></tr><tr><td>

Azure Express Route Circuit Event

</td><td>

Cloud Direct Connect \[cmdb\_ci\_cloud\_direct\_connect\]

</td><td>

Azure - Express Route Circuit \(LP\).For more information, see [Azure Express Route Circuit pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-express-route-circuit-pattern.md).

</td></tr><tr><td>

Azure Functions Event

</td><td>

Cloud Function \[cmdb\_ci\_cloud\_function\]

</td><td>

Azure - Functions \(LP\).For more information, see [Microsoft Azure Functions discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-function-discovery.md).

</td></tr><tr><td>

Azure Local Network Gateway Event

</td><td>

Virtual Private Gateway \[cmdb\_ci\_virtual\_pvt\_gateway\]

</td><td>

Azure - Local Network Gateway \(LP\).For more information, see [Azure Local Network Gateway pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-local-network-gateway-pattern.md).

</td></tr><tr><td>

Azure NAT Gateway Event

</td><td>

NAT Gateway \[cmdb\_ci\_nat\_gateway\]

</td><td>

Azure - NAT Gateway \(LP\).For more information, see [Azure NAT Gateway pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-nat-gateway-pattern.md).

</td></tr><tr><td>

Azure Network Event

</td><td>

Cloud Network \[cmdb\_ci\_network\]

</td><td>

Azure - Network and Subnet \(LP\).For more information, see [Azure Network and Subnet pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-network-subnet-pattern.md).

</td></tr><tr><td>

Azure NIC Event

</td><td>

Cloud Mgmt Network Interface \[cmdb\_ci\_nic\]

</td><td>

Azure - NIC \(LP\).For more information, see [Azure NIC pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-nic-pattern.md).

</td></tr><tr><td>

Azure Private DNS Zone Event

</td><td>

DNS Zone \[cmdb\_ci\_dns\_zone\]

</td><td>

Azure - Private DNS Zone \(LP\).For more information, see [Azure Private DNS Zone pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-private-dns-zone-pattern.md).

</td></tr><tr><td>

Azure Public IP Event

</td><td>

Cloud Public IP Address \[cmdb\_ci\_cloud\_public\_ipaddress\]

</td><td>

Azure - Public IP \(LP\).For more information, see [Azure Public IP pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-public-ip-pattern.md).

</td></tr><tr><td>

Azure Resource Group Event

</td><td>

Resource Group \[cmdb\_ci\_resource\_group\]

</td><td>

Azure - Resource Group \(LP\).For more information, see [Azure Resource Group pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-resource-group-pattern.md).

</td></tr><tr><td>

Azure Security Group Event

</td><td>

Compute Security Group \[cmdb\_ci\_compute\_security\_group\]

</td><td>

Azure - Security Group \(LP\).For more information, see [Azure Security Group pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-security-group-pattern.md).

</td></tr><tr><td>

Azure Storage Account Event

</td><td>

Cloud Storage Account \[cmdb\_ci\_cloud\_storage\_account\]

</td><td>

Azure - Storage Account \(LP\).For more information, see [Azure Storage Account pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-storage-account-pattern.md).

</td></tr><tr><td>

Azure Virtual Machine Event

</td><td>

Virtual Machine Instance \[cmdb\_ci\_vm\_instance\]

</td><td>

Azure - Virtual Machine \(LP\).For more information, see [Azure virtual machine pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-vm-pattern.md).

</td></tr><tr><td>

Azure Virtual Network Gateway Connection Event

</td><td>

Virtual Network Gateway Connection \[cmdb\_ci\_vpc\_gateway\_connection\]

</td><td>

Azure - Virtual Network Gateway Connection \(LP\).For more information, see [Azure Virtual Network Gateway Connection pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-vng-connection-pattern.md).

</td></tr><tr><td>

Azure Virtual Network Peerings Event

</td><td>

Virtual Network Peering \[cmdb\_ci\_vnet\_peering\]

</td><td>

Azure - Network and Subnet \(LP\).For more information, see [Azure Network and Subnet pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-network-subnet-pattern.md).

</td></tr><tr><td>

Azure VM Scale Set Event

</td><td>

Instance Scale Set \[cmdb\_ci\_instance\_scale\_set\]

</td><td>

Azure - VM Scale Set \(LP\).For more information, see [Azure Virtual Machine Scale Sets \(VMSS\) Instance discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/AzureVMScaleSetInstance.md).

</td></tr></tbody>
</table>**Parent Topic:**[Microsoft Azure Cloud discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-cloud-discovery-patterns.md)

