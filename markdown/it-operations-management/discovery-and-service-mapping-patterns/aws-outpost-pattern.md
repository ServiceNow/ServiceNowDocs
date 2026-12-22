---
title: AWS Outpost pattern-based discovery
description: Discovery and Service Mapping Patterns finds AWS Outposts, Outpost sites, and Outpost devices in your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/aws-outpost-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 11
keywords: [AWS Outpost Infrastructure \(LP\), AWS Outpost - Device \(LP\), AWS Outpost - Site \(LP\), AWS Outpost, AWS discovery, AWS patterns]
breadcrumb: [AWS discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# AWS Outpost pattern-based discovery

Discovery and Service Mapping Patterns finds AWS Outposts, Outpost sites, and Outpost devices in your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Shared Outposts

AWS Outposts resources can be shared. The AWS account that owns an Outpost can share it, and its sites, with other accounts in the same AWS organization. The owner account is the service account that owns the Outpost resources. A consumer account is a service account that uses the resources shared with it. The Cloud Service Account field of the discovered configuration items \(CIs\) references the owner account.

## AWS Outpost data model

Discovery uses the following patterns for AWS Outpost discovery:

-   Amazon AWS Outpost Infrastructure \(LP\)
-   Amazon AWS Outpost - Device \(LP\)
-   Amazon AWS Outpost - Site \(LP\)

The AWS Outpost patterns introduce the following CI classes that are part of the data model.

|CI class|Extends from|
|--------|------------|
|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|Virtual Machine Object \[cmdb\_ci\_vm\_object\]|
|AWS Outpost Device \[cmdb\_ci\_aws\_outpost\_device\]|Virtual Machine Object \[cmdb\_ci\_vm\_object\]|
|AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|Virtual Machine Object \[cmdb\_ci\_vm\_object\]|

The following diagram illustrates the tables and relationships that the Discovery and Service Mapping Patterns application creates when discovering AWS Outpost resources.

\[Omitted image "MMASSET0022690-aws-outpost-data-model.svg"\] Alt text: AWS Outpost data model

## Pattern-based discovery and mapping requirements

-   **Verify the REST API permissions**

    Download the [Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx) so you can grant user permissions required for running the Discovery patterns. In addition to permissions, the spreadsheet also includes useful information such as pattern names, types, CI Classes, and links to vendor documentation. New patterns are available quarterly, so check periodically to be sure you have the latest version of the spreadsheet.

-   **Verify the AWS discovery prerequisites**

    For more information, see the prerequisites section in [AWS discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/data-discovered-aws-patterns.md).


## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the following patterns.

The AWS Outpost Infrastructure \(LP\) and AWS Outpost - Site \(LP\) patterns run once for each AWS datacenter. Each run returns all the Outposts or sites in that datacenter. The AWS Outpost - Device \(LP\) pattern runs once for each discovered Outpost, to list the devices in that Outpost. For example, a datacenter with 100 Outposts triggers 100 runs of the Device pattern.

-   **Amazon AWS Outpost Infrastructure \(LP\)**

<table id="table_001"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Object ID \[object\_id\]

</td><td>

The Amazon Resource Name \(ARN\) of the Outpost.

</td></tr><tr><td>

Outpost ID \[outpost\_id\]

</td><td>

The ID of the Outpost.

</td></tr><tr><td>

Name \[name\]

</td><td>

The name of the Outpost.

</td></tr><tr><td>

Description \[short\_description\]

</td><td>

The description of the Outpost.

</td></tr><tr><td>

Availability Zone ID \[availability\_zone\_id\]

</td><td>

The ID of the availability zone that the Outpost is in.

</td></tr><tr><td>

Hardware Type \[hardware\_type\]

</td><td>

The type of hardware that the Outpost supports. The value is one of the following:

-   Rack
-   Server


</td></tr><tr><td>

Infrastructure Hosting Type \[infrastructure\_hosting\_type\]

</td><td>

How the infrastructure is hosted. The value is set to Hybrid.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Pending Install: The Outpost is provisioning
-   Installed: The resource is discoverable
-   Retired: The resource is deleted from the cloud


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational: The Outpost is provisioning
-   Retired: The resource is deleted from the cloud


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle. The value is one of the following:

-   Operational: The Outpost is provisioning or active
-   End of Life: Discovery no longer finds the Outpost


</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage. The value is one of the following:

-   In Use: The Outpost is active
-   In Maintenance: The Outpost is provisioning
-   Retired: Discovery no longer finds the Outpost


</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table. The value is the owner account.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the AWS Datacenter \[cmdb\_ci\_aws\_datacenter\] table.

</td></tr></tbody>
</table>-   **Amazon AWS Outpost - Device \(LP\)**

    The pattern discovers devices only for Outposts that are owned by the account that runs discovery.

<table id="table_003"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Object ID \[object\_id\]

</td><td>

The ID of the asset in AWS.

</td></tr><tr><td>

Name \[name\]

</td><td>

The name of the device, which is the asset ID.

</td></tr><tr><td>

Device Type \[device\_type\]

</td><td>

The type of device. For example: Compute, Storage, Switch, Networking, or PowerShelf.

</td></tr><tr><td>

Infrastructure Hosting Type \[infrastructure\_hosting\_type\]

</td><td>

How the infrastructure is hosted. The value is set to Hybrid.

</td></tr><tr><td>

Rack ID \[rack\_id\]

</td><td>

The ID of the rack that the device is installed in.

</td></tr><tr><td>

Rack Elevation \[rack\_elevation\]

</td><td>

The position of the device in the rack, measured in rack units.

</td></tr><tr><td>

Host ID \[host\_id\]

</td><td>

The ID of the Dedicated Host on the device.

</td></tr><tr><td>

CPU Count \[cpu\_count\]

</td><td>

The maximum number of virtual CPU \(vCPUs\) possible for the device.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Pending Install: The device is installing
-   Retired: The device is retiring or is no longer found by discovery


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational: The device is installing, isolated, or retiring
-   Retired: The device is no longer found by discovery


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle. The value is one of the following:

-   Operational: The device is installing, active, or isolated
-   End of Operation: The device is retiring
-   End of Life: Discovery no longer finds the device


</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage. The value is one of the following:

-   In Use: The device is active
-   In Maintenance: The device is installing or isolated
-   Pending Retirement: The device is retiring
-   Retired: Discovery no longer finds the device


</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table. The value is the owner account.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the AWS Datacenter \[cmdb\_ci\_aws\_datacenter\] table.

</td></tr></tbody>
</table>-   **Amazon AWS Outpost - Site \(LP\)**

<table id="table_005"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Object ID \[object\_id\]

</td><td>

The ARN of the site.

</td></tr><tr><td>

Site ID \[site\_id\]

</td><td>

The ID of the site.

</td></tr><tr><td>

Name \[name\]

</td><td>

The name of the site.

</td></tr><tr><td>

Description \[short\_description\]

</td><td>

The description of the site.

</td></tr><tr><td>

Location \[location\]

</td><td>

References the Location \[cmn\_location\] table.

</td></tr><tr><td>

Site \[site\]

</td><td>

References the Site \[cmdb\_ci\_site\] table.

</td></tr><tr><td>

Infrastructure Hosting Type \[infrastructure\_hosting\_type\]

</td><td>

How the infrastructure is hosted. The value is set to Hybrid.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:

-   Installed
-   Retired: The site is no longer found by discovery


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:

-   Operational
-   Retired: The site is no longer found by discovery


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle. The value is one of the following:

-   Operational: The site is active
-   End of Life: Discovery no longer finds the site


</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage. The value is one of the following:

-   In Use: The site is active
-   Retired: Discovery no longer finds the site


</td></tr><tr><td>

Power Draw \(kVA\) \[power\_draw\_kva\]

</td><td>

The power draw available at the hardware placement position for the rack. For example: POWER\_10\_KVA or POWER\_15\_KVA.

</td></tr><tr><td>

Power Phase \[power\_phase\]

</td><td>

The power option that you can provide for hardware.

</td></tr><tr><td>

Power Connector \[power\_connector\]

</td><td>

The power connector for the hardware.

</td></tr><tr><td>

Power Feed Drop \[power\_feed\_drop\]

</td><td>

The position of the power feed, either above or below the rack.

</td></tr><tr><td>

Uplink \(Gbps\) \[uplink\_gbps\]

</td><td>

The uplink speed that the rack supports for the connection to the Region. For example: UPLINK\_100G.

</td></tr><tr><td>

Uplink Count \[uplink\_count\]

</td><td>

The number of uplinks for each Outpost network device. For example: UPLINK\_COUNT\_2.

</td></tr><tr><td>

Fiber Optic Cable Type \[fiber\_optic\_cable\_type\]

</td><td>

The type of fiber used to attach the Outpost to the network.

</td></tr><tr><td>

Optical Standard \[optical\_standard\]

</td><td>

The type of optical standard used to attach the Outpost to the network.

</td></tr><tr><td>

Max Supported Weight \(lbs\) \[max\_supported\_weight\_lbs\]

</td><td>

The maximum rack weight that the site can support. For example: NO\_LIMIT.

</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table. The value is the owner account.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the AWS Datacenter \[cmdb\_ci\_aws\_datacenter\] table.

</td></tr></tbody>
</table>    |Field|Description|
    |-----|-----------|
    |Site identifier \[site\_identifier\]|The ID of the site.|
    |Name \[name\]|The name of the site.|
    |Location \[location\]|References the Location \[cmn\_location\] table.|


## AWS Outpost views

To view discovered Outpost resources in one place, navigate to **All** &gt; **Configuration** &gt; **AWS** and select one of the following modules:

-   AWS Outpost Infrastructure
-   AWS Outpost Site
-   AWS Outpost Device
-   AWS Outpost Virtual Machines
-   AWS Outpost Databases

The first three modules list resources that the AWS Outpost patterns discover. AWS Outpost Virtual Machines and AWS Outpost Databases list the existing virtual machine and database records that are hosted on an Outpost. The Amazon AWS - Virtual Server \(LP\), Amazon AWS ElastiCache, and Amazon AWS Relational Database Service patterns discover those resources and relate them to the Outpost.

## Dependency Views map

On the Dependency Views map, you can view discovered AWS Outpost resources and the relationships between them.

\[Omitted image "aws-outpost-dependency-view.png"\] Alt text: AWS Outpost CIs and connections on a Dependency Views map

## CI relationships and references

The patterns below create the following relationships and references to support AWS Outpost discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

**Note:**

Other patterns create additional relationships between the Outpost and its associated resources. For details, see the relationships section in each topic:

-   [Amazon ElastiCache discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/amazon-aws-elasticache-discovery.md)
-   [Amazon Relational Database Service \(Amazon RDS\) discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/aws-rds-discovery.md)
-   [AWS Storage pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/aws-storage-pattern.md)
-   [AWS subnet pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/aws-subnet-pattern.md)
-   [AWS virtual server pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/aws-virtual-server-pattern.md)

-   **Amazon AWS Outpost Infrastructure \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|Connects to::Connected by|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|
    |AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|Hosted on::Hosts|AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(owner account\)|Owns::Owned by|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(consumer account\)|Uses::Used by|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(owner account\)|
    |AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|Logical Datacenter \[logical\_datacenter\]|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|

-   **Amazon AWS Outpost - Device \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]|Contains::Contained by|AWS Outpost Device \[cmdb\_ci\_aws\_outpost\_device\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |AWS Outpost Device \[cmdb\_ci\_aws\_outpost\_device\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(owner account\)|
    |AWS Outpost Device \[cmdb\_ci\_aws\_outpost\_device\]|Logical Datacenter \[logical\_datacenter\]|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|

-   **Amazon AWS Outpost - Site \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|Managed by::Manages|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(owner account\)|Owns::Owned by|AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(consumer account\)|Uses::Used by|AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(owner account\)|
    |AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|Logical Datacenter \[logical\_datacenter\]|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|
    |AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|Site \[site\]|Site \[cmdb\_ci\_site\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\]|


## AWS tag discovery

-   **Amazon AWS Outpost Infrastructure \(LP\)**

    The pattern extension section collects tags and populates them in the Key Value \[cmdb\_key\_value\] table.

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\] table.|

-   **Amazon AWS Outpost - Site \(LP\)**

    The pattern extension section collects tags and populates them in the Key Value \[cmdb\_key\_value\] table.

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the AWS Outpost Site \[cmdb\_ci\_aws\_outpost\_site\] table.|


**Parent Topic:**[AWS discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/data-discovered-aws-patterns.md)

