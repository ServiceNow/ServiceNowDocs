---
title: Amazon EC2 VPC Endpoint Service pattern-based discovery
description: Discovery and Service Mapping Patterns finds AWS services on your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/aws-ec2-vpc-endpoint-service.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [AWS, Discovery, ITOM, Pattern]
breadcrumb: [AWS discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Amazon EC2 VPC Endpoint Service pattern-based discovery

Discovery and Service Mapping Patterns finds AWS services on your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Pattern-based discovery and mapping requirements

-   **Verify the AWS discovery prerequisites**

    For more information, see the prerequisites section in [AWS discovery using patterns]().

-   **Remove resources from the Resource Inclusion List table**

    Verify that the relevant resource isn't listed in the Resource Inclusion List \[sa\_cloud\_inventory\_resource\_whitelist\] table to avoid duplicate discovery. For more information on removing resources from the Resource Inclusion List, see [AWS Resource Inventory discovery with Patterns]().

-   **Enable the relevant pattern**

    The pattern for this service is disabled by default. Starting with Visibility Content version 6.28.0, activating or deactivating a pattern won't be considered a customization, and it will continue to receive updates. Patterns that were previously activated or deactivated will reset to the latest predefined version after upgrading while retaining the last active field value. For more information on enabling patterns, see [Activate a disabled pattern]().

-   **Configure the Discovery schedule to support GovCloud**

    Discovering AWS GovCloud \(US\) accounts requires using a datacenter URL when setting up an AWS service account. For more information, see [Create AWS service accounts]().


Discovery and Service Mapping Patterns application populates data in both CMDB and non-CMDB tables.

## Data stored in non-CMDB tables

Discovery and Service Mapping Patterns application populates data in the non-CMDB table when running the Amazon AWS - Elastic Compute Cloud VPC Endpoint Service - Extended Inventory \(LP\) pattern.

You can review the non-CMDB AWS tables by navigating to **All** &gt; **Configuration** &gt; **AWS**. You can also search the navigation filter for the specific pattern name.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Object Id \[object\_id\]

</td><td>

The Amazon Resource Name \(ARN\) uniquely identifying the VPC Endpoint Service. The ARN consists of the AWS region, account ID, and service ID in the following format: **arn:aws:ec2:&lt;region&gt;:&lt;accountId&gt;:vpc-endpoint-service/&lt;service\_id&gt;.**

</td></tr><tr><td>

Name \[name\]

</td><td>

The name assigned to the VPC endpoint service.

</td></tr><tr><td>

Configuration Item \[configuration\_item\]

</td><td>

References the Cloud Gateway \[cmdb\_ci\_cloud\_gateway\] table.

</td></tr><tr><td>

Is Customer Managed \[is\_customer\_managed\]

</td><td>

Indicates whether the VPC Endpoint Service is managed by a customer or AWS.

</td></tr><tr><td>

Service ID \[service\_id\]

</td><td>

The unique identifier for the VPC endpoint service.

</td></tr><tr><td>

Service Type \[service\_type\]

</td><td>

The type of the VPC endpoint service. For example: Interface or Gateway.

</td></tr></tbody>
</table>## Data stored in CMDB tables

Discovery and Service Mapping Patterns application populates data in the CMDB when running the Amazon AWS - Elastic Compute Cloud VPC Endpoint Service - Extended Inventory \(LP\) pattern.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Object ID \[object\_id\]

</td><td>

The ARN uniquely identifying the VPC Endpoint Service. The ARN consists of the AWS region, account ID, and service ID in the following format: **arn:aws:ec2:&lt;region&gt;:&lt;accountId&gt;:vpc-endpoint-service/&lt;service\_id&gt;.**

</td></tr><tr><td>

Name \[name\]

</td><td>

The name assigned to the VPC endpoint service.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. Default value is Installed.

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. Default value is Operational.

</td></tr><tr><td>

Description \[short\_description\]

</td><td>

Type of resource. The value is set to **AWS::Elastic Compute Cloud::VPC Endpoint Service**.

</td></tr></tbody>
</table>## CI relationships and references

The Amazon AWS - Elastic Compute Cloud VPC Endpoint Service - Extended Inventory \(LP\) pattern creates these relationships and references to support Amazon EC2 VPC Endpoint Service discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI|Relationship|CI|
|---|------------|---|
|Cloud Gateway \[cmdb\_ci\_cloud\_gateway\]|Hosted on::Hosts|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|

|Table|Field|Referenced CI|
|-----|-----|-------------|
|AWS Elastic Compute Cloud - VPC Endpoint Service \[cmdb\_aws\_elastic\_cloud\_compute\_vpc\_endpoint\_service\]|Configuration Item \[configuration\_item\]|Cloud Gateway \[cmdb\_ci\_cloud\_gateway\]|

## AWS tag discovery

The pattern collects tags and populates them in the Key Value \[cmdb\_key\_value\] table.

|Field|Description|
|-----|-----------|
|Key \[key\]|Tag name.|
|Value \[value\]|Tag value.|

**Parent Topic:**[AWS discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/data-discovered-aws-patterns.md)

