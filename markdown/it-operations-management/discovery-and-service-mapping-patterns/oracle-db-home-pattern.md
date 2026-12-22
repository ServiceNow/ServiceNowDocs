---
title: OCI DB Home pattern-based discovery
description: Discovery and Service Mapping Patterns finds Database Homes \(DB Homes\) in your OCI environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-db-home-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-10-28"
reading_time_minutes: 2
keywords: [Oracle OCI - DB Home \(LP\), DB Home, Database Home, OCI discovery, Oracle patterns]
breadcrumb: [OCI discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# OCI DB Home pattern-based discovery

Discovery and Service Mapping Patterns finds Database Homes \(DB Homes\) in your OCI environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Pattern-based discovery and mapping requirements

-   **Verify the REST API permissions**

    Download the [Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx) so you can grant user permissions required for running the Discovery patterns. In addition to permissions, the spreadsheet also includes useful information such as pattern names, types, CI Classes, and links to vendor documentation. New patterns are available quarterly, so check periodically to be sure you have the latest version of the spreadsheet.

-   **Verify the OCI discovery prerequisites**

    For more information, see the prerequisites section in [Oracle Cloud Infrastructure \(OCI\) discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cloud-infrastructure-discovery.md).

-   **Configure the Discovery schedule to support GovCloud**

    Discovering OCI GovCloud accounts requires using a datacenter URL when setting up an OCI service account. For more information, see [Create OCI service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/create-oci-service-accounts.md).


## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the Oracle OCI - DB Home \(LP\) pattern.

**Note:** By default, the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to false, and Exadata DB Homes are discovered as Cloud Resource CIs. If you set it to true, Exadata DB Homes are discovered as OCI DB Home \[cmdb\_ci\_oci\_db\_home\] CIs and not as Cloud Resource CIs, and their relationships are created by the Exadata patterns instead. This pattern continues to discover the other DB Homes and their relationships. For more information, see [Use dedicated Exadata classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-oracle-exadata-db-classes.md).

|Field|Description|
|-----|-----------|
|Name \[name\]|Name of the Database Home.|
|Object ID \[object\_id\]|Oracle Cloud Identifier \(OCID\) of the Database Home.|
|Version \[version\]|Oracle Database version of the Database Home.|
|Resource type \[resource\_type\]|Type of the cloud resource. The value is set to **ORACLE - OCI - DB Home**.|

## CI relationships

The Oracle OCI - DB Home \(LP\) pattern creates the following relationship to support OCI DB Home discovery.

**Note:** If you set the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property to true, the Exadata patterns create the relationships of Exadata DB Homes instead. In that case, this pattern creates the following relationships only for the other DB Homes.

|CI|Relationship|CI|
|---|------------|---|
|Cloud Resource \[cmdb\_ci\_cmp\_resource\]|Hosted on::Hosts|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|

**Parent Topic:**[Oracle Cloud Infrastructure \(OCI\) discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cloud-infrastructure-discovery.md)

