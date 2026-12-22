---
title: Oracle Exadata cloud as a service pattern-based discovery
description: Discovery and Service Mapping Patterns finds Oracle Exadata infrastructures, database \(DB\) servers, clusters, cluster nodes, DB homes, and database instances in your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-exadata-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-11-25"
reading_time_minutes: 16
keywords: [Oracle OCI - Exadata Infra \(LP\), Oracle OCI - Exadata DB Server \(LP\), Oracle OCI - Exadata DB Cluster \(LP\), Oracle OCI - Exadata DB Node \(LP\), Oracle OCI - Exadata DB Home \(LP\), Oracle OCI - Exadata DB Instance \(LP\), OCI Exadata, OCI discovery, OCI patterns]
breadcrumb: [OCI discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Oracle Exadata cloud as a service pattern-based discovery

Discovery and Service Mapping Patterns finds Oracle Exadata infrastructures, database \(DB\) servers, clusters, cluster nodes, DB homes, and database instances in your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Oracle Exadata data model

Discovery uses the following patterns for Oracle Exadata discovery:

-   Oracle OCI - Exadata Infra \(LP\)
-   Oracle OCI - Exadata DB Instance \(LP\)
-   Oracle OCI - Exadata DB Cluster \(LP\)
-   Oracle OCI - Exadata DB Home \(LP\)
-   Oracle OCI - Exadata DB Node \(LP\)
-   Oracle OCI - Exadata DB Server \(LP\)

The Oracle Exadata patterns introduce the following CI classes that are part of the data model.

|CI class|Extends from|
|--------|------------|
|OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|Virtual Machine Object \[cmdb\_ci\_vm\_object\]|
|OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|Virtual Machine Object \[cmdb\_ci\_vm\_object\]|
|OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Oracle Cluster \[cmdb\_ci\_oracle\_cluster\]|
|OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|Oracle Cluster Node \[cmdb\_ci\_oracle\_cluster\_node\]|
|OCI DB Home \[cmdb\_ci\_oci\_db\_home\]|Application \[cmdb\_ci\_appl\]|

\[Omitted image "MMASSET0022691-oracle-exadata-data-model.svg"\] Alt text: Oracle Exadata data model

## Pattern-based discovery and mapping requirements

-   **Verify the REST API permissions**

    Download the [Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx) so you can grant user permissions required for running the Discovery patterns. In addition to permissions, the spreadsheet also includes useful information such as pattern names, types, CI Classes, and links to vendor documentation. New patterns are available quarterly, so check periodically to be sure you have the latest version of the spreadsheet.

-   **Verify the OCI discovery prerequisites**

    For more information, see the prerequisites section in [Oracle Cloud Infrastructure \(OCI\) discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cloud-infrastructure-discovery.md).

-   **Configure the Discovery schedule to support GovCloud**

    Discovering OCI GovCloud accounts requires using a datacenter URL when setting up an OCI service account. For more information, see [Create OCI service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/create-oci-service-accounts.md).

-   **Discover Exadata DB Homes and databases in Exadata classes**

    You can discover Exadata DB Homes as OCI DB Home \[cmdb\_ci\_oci\_db\_home\] CIs and Exadata databases as Oracle Instance \[cmdb\_ci\_db\_ora\_instance\] CIs. Set the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property to `true` to enable this. By default, the property is set to false and these are discovered as Cloud Resource \[cmdb\_ci\_cmp\_resource\] and Cloud DataBase \[cmdb\_ci\_cloud\_database\] CIs. For more information, see [Use dedicated Exadata classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-oracle-exadata-db-classes.md).


## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the following patterns.

-   **Oracle OCI - Exadata Infra \(LP\)**

<table id="table_001"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The name of the Exadata infrastructure.

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

The Oracle Cloud Identifier \(OCID\) of the Exadata infrastructure.

</td></tr><tr><td>

Availability Domain \[availability\_domain\]

</td><td>

The availability domain that the Exadata infrastructure is located in.

</td></tr><tr><td>

Shape \[shape\]

</td><td>

The model name of the Exadata infrastructure.

</td></tr><tr><td>

DB Server Type \[database\_server\_type\]

</td><td>

The database server model type of the Exadata infrastructure.

</td></tr><tr><td>

Storage Server Type \[storage\_server\_type\]

</td><td>

The storage server model type of the Exadata infrastructure.

</td></tr><tr><td>

Compute Server Count \[compute\_server\_count\]

</td><td>

The number of database servers in the Exadata infrastructure.

</td></tr><tr><td>

Storage Server Count \[storage\_server\_count\]

</td><td>

The number of storage servers in the Exadata infrastructure.

</td></tr><tr><td>

Compute Model \[compute\_model\]

</td><td>

The compute model of the Exadata infrastructure, either Elastic CPU \(ECPU\) or Oracle CPU \(OCPU\).

</td></tr><tr><td>

CPU Count \[cpu\_count\]

</td><td>

The total number of central processing unit \(CPU\) cores allocated.

</td></tr><tr><td>

Memory \(GB\) \[memory\_gb\]

</td><td>

The memory allocated, in gigabyte \(GB\).

</td></tr><tr><td>

Data Storage \(TB\) \[data\_storage\_tb\]

</td><td>

The size of the data disk group, in terabyte \(TB\).

</td></tr><tr><td>

Max CPU Count \[max\_cpu\_count\]

</td><td>

The total number of CPU cores available.

</td></tr><tr><td>

Max Memory \(GB\) \[max\_memory\_gb\]

</td><td>

The total memory available, in GB.

</td></tr><tr><td>

Infrastructure Hosting Type \[infrastructure\_hosting\_type\]

</td><td>

Indicates how the infrastructure is hosted. The value is set to Cloud.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Retired, when the resource is deleted in Oracle Cloud Infrastructure \(OCI\)


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the resource is being provisioned, updated, or terminated
-   Repair in Progress, when the resource is in a failed or unavailable state
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the OCI Datacenter \[cmdb\_ci\_oci\_datacenter\] table.

</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table.

</td></tr></tbody>
</table>-   **Oracle OCI - Exadata DB Server \(LP\)**

<table id="table_003"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The name of the DB server.

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

The OCID of the DB server.

</td></tr><tr><td>

CPU Count \[cpu\_count\]

</td><td>

The number of CPU cores enabled on the DB server.

</td></tr><tr><td>

Memory \(MB\) \[memory\_mb\]

</td><td>

The memory allocated on the DB server, in MB.

</td></tr><tr><td>

DB Node Storage \(GB\) \[db\_node\_storage\_gb\]

</td><td>

The local node storage allocated on the DB server, in GB.

</td></tr><tr><td>

Max DB Node Storage \(GB\) \[max\_db\_node\_storage\_gb\]

</td><td>

The total local node storage available on the DB server, in GB.

</td></tr><tr><td>

Compute Model \[compute\_model\]

</td><td>

The compute model of the DB server, either ECPU or OCPU.

</td></tr><tr><td>

Patching Status \[patching\_status\]

</td><td>

The status of the patching operation on the DB server.

</td></tr><tr><td>

Infrastructure Hosting Type \[infrastructure\_hosting\_type\]

</td><td>

Indicates how the infrastructure is hosted. The value is set to Cloud.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the resource is being provisioned, updated, or terminated
-   Repair in Progress, when the resource is in a failed or unavailable state
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the OCI Datacenter \[cmdb\_ci\_oci\_datacenter\] table.

</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table.

</td></tr></tbody>
</table>-   **Oracle OCI - Exadata DB Cluster \(LP\)**

<table id="table_005"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The name of the cloud virtual machine \(VM\) cluster.

</td></tr><tr><td>

Cluster ID \[cluster\_id\]

</td><td>

The OCID of the cloud VM cluster.

</td></tr><tr><td>

Hostname \[hostname\]

</td><td>

The hostname of the cloud VM cluster.

</td></tr><tr><td>

DNS Domain \[dns\_domain\]

</td><td>

The domain name of the cloud VM cluster.

</td></tr><tr><td>

Cluster Version \[cluster\_version\]

</td><td>

The Oracle Grid Infrastructure software version.

</td></tr><tr><td>

License Model \[license\_model\]

</td><td>

The Oracle license model that applies to the cloud VM cluster. The value is License Included or Bring Your Own License.

</td></tr><tr><td>

CPU Core Count \[cpu\_core\_count\]

</td><td>

The number of CPU cores enabled on the cloud VM cluster.

</td></tr><tr><td>

OCPU Count \[ocpu\_count\]

</td><td>

The number of OCPU cores enabled on the cloud VM cluster.

</td></tr><tr><td>

Memory \(GB\) \[memory\_gb\]

</td><td>

The memory allocated to the cloud VM cluster, in GB.

</td></tr><tr><td>

Shape \[shape\]

</td><td>

The model name of the Exadata hardware that runs the cloud VM cluster.

</td></tr><tr><td>

Compute Model \[compute\_model\]

</td><td>

The compute model of the cloud VM cluster, either ECPU or OCPU.

</td></tr><tr><td>

Node Count \[node\_count\]

</td><td>

The number of nodes in the cloud VM cluster.

</td></tr><tr><td>

Data Storage \(TB\) \[data\_storage\_tb\]

</td><td>

The size of the data disk group allocated to the cloud VM cluster, in TB.

</td></tr><tr><td>

Disk Redundancy \[disk\_redundancy\]

</td><td>

The type of redundancy configured for the cloud VM cluster, either NORMAL \(2-way\) or HIGH \(3-way\).

</td></tr><tr><td>

Storage Management Type \[storage\_management\_type\]

</td><td>

Indicates whether the cluster storage is managed by Oracle Automatic Storage Management \(ASM\) or Exascale.

</td></tr><tr><td>

Correlation ID \[correlation\_id\]

</td><td>

The OCID of the Exadata infrastructure that the cloud VM cluster runs on.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the resource is being provisioned, updated, or terminated
-   Repair in Progress, when the resource is in a failed or unavailable state
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the OCI Datacenter \[cmdb\_ci\_oci\_datacenter\] table.

</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table.

</td></tr></tbody>
</table>-   **Oracle OCI - Exadata DB Node \(LP\)**

<table id="table_007"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The hostname of the DB node.

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

The OCID of the DB node.

</td></tr><tr><td>

Hostname \[hostname\]

</td><td>

The hostname of the DB node.

</td></tr><tr><td>

CPU Core Count \[cpu\_core\_count\]

</td><td>

The number of CPU cores enabled on the DB node.

</td></tr><tr><td>

Memory \(GB\) \[memory\_gb\]

</td><td>

The memory allocated to the DB node, in GB.

</td></tr><tr><td>

DB Node Storage \(GB\) \[db\_node\_storage\_gb\]

</td><td>

The local node storage allocated to the DB node, in GB.

</td></tr><tr><td>

Fault Domain \[fault\_domain\]

</td><td>

The fault domain that the DB node is in.

</td></tr><tr><td>

Correlation ID \[correlation\_id\]

</td><td>

The OCID of the DB server that hosts the DB node.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the resource is being provisioned, updated, or terminated
-   Repair in Progress, when the resource is in a failed or unavailable state
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr><tr><td>

Logical Datacenter \[logical\_datacenter\]

</td><td>

References the OCI Datacenter \[cmdb\_ci\_oci\_datacenter\] table.

</td></tr><tr><td>

Cloud Service Account \[cloud\_service\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table.

</td></tr></tbody>
</table>-   **Oracle OCI - Exadata DB Home \(LP\)\***

<table id="table_009"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The name of the Database Home.

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

The OCID of the Database Home.

</td></tr><tr><td>

Version \[version\]

</td><td>

The Oracle Database version.

</td></tr><tr><td>

Installation directory \[install\_directory\]

</td><td>

The location of the Oracle Database Home.

</td></tr><tr><td>

Lifecycle Details \[lifecycle\_details\]

</td><td>

Additional information about the current lifecycle state of the Database Home.

</td></tr><tr><td>

Last Patch History \[last\_patch\_history\_entry\_id\]

</td><td>

The OCID of the last patch history entry. The value is updated when a patch operation starts.

</td></tr><tr><td>

KMS Key ID \[kms\_key\_id\]

</td><td>

The OCID of the OCI Vault encryption key that is used for transparent data encryption \(TDE\).

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the resource is being provisioned, updated, or terminated
-   Repair in Progress, when the resource is in a failed or unavailable state
-   Retired, when the resource is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr></tbody>
</table>    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().

-   **Oracle OCI - Exadata DB Instance \(LP\)\***

<table id="table_011"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name \[name\]

</td><td>

The name of the database.

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

The OCID of the database.

</td></tr><tr><td>

SID \[sid\]

</td><td>

The unique name of the database within an Oracle Data Guard group.

</td></tr><tr><td>

Version \[version\]

</td><td>

The version of the database.

</td></tr><tr><td>

KMS Key ID \[kms\_key\_id\]

</td><td>

The OCID of the OCI Vault encryption key that is used for transparent data encryption \(TDE\).

</td></tr><tr><td>

KMS Key Version ID \[kms\_key\_version\_id\]

</td><td>

The OCID of the key container version used in transparent data encryption \(TDE\) operations.

</td></tr><tr><td>

Storage Encrypted \[storage\_encrypted\]

</td><td>

Indicates whether the database storage is encrypted with a key from the Key Management service. The value is true or false.

</td></tr><tr><td>

Automated Backup \[automated\_backup\]

</td><td>

Indicates whether automatic backups are enabled for the database. The value is true or false.

</td></tr><tr><td>

Install Status \[install\_status\]

</td><td>

Install status of the resource. The value is one of the following:-   Installed
-   Pending Install, while the database is provisioning
-   Retired, when the database is deleted in OCI


</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the resource. The value is one of the following:-   Operational
-   Non-Operational, while the database is being provisioned, updated, or terminated, or has failed
-   Retired, when the database is deleted in OCI


</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

The stage of the resource in its life cycle, such as Operational or End of Life.

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

The status of the resource within its life cycle stage, such as In Use, In Maintenance, or Retired.

</td></tr></tbody>
</table>    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().

    **Note:**

    This pattern doesn't populate the Edition \[edition\] field of Oracle Instance \[cmdb\_ci\_db\_ora\_instance\] table. To populate it, run IP-based Discovery. For more information, see [Create an IP-based Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/t-dawCreateNewDiscoSchedule.md).


## CI relationships and references

The patterns create the following relationships and references to support OCI Exadata discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

-   **Oracle OCI - Exadata Infra \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|Hosted on::Hosts|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|Uses::Used by|OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|Logical Datacenter \[logical\_datacenter\]|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|

-   **Oracle OCI - Exadata DB Server \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|Contains::Contained by|OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|Logical Datacenter \[logical\_datacenter\]|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|

-   **Oracle OCI - Exadata DB Cluster \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Hosted on::Hosts|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Hosted on::Hosts|OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\]|
    |Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|Uses::Used by|OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Logical Datacenter \[logical\_datacenter\]|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|

-   **Oracle OCI - Exadata DB Node \(LP\)**

    |CI|Relationship|CI|
    |---|------------|---|
    |OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|Members::Member of|OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|
    |OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|Hosted on::Hosts|OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|Logical Datacenter \[logical\_datacenter\]|OCI Datacenter \[cmdb\_ci\_oci\_datacenter\]|
    |OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|Cloud Service Account \[cloud\_service\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\]|

-   **Oracle OCI - Exadata DB Home \(LP\)\***

    |CI|Relationship|CI|
    |---|------------|---|
    |OCI DB Home \[cmdb\_ci\_oci\_db\_home\]|Hosted on::Hosts|OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|OCI DB Home \[cmdb\_ci\_oci\_db\_home\]|

    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().

-   **Oracle OCI - Exadata DB Instance \(LP\)\***

    |CI|Relationship|CI|
    |---|------------|---|
    |Oracle Instance \[cmdb\_ci\_db\_ora\_instance\]|Runs on::Runs|OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\]|
    |Oracle Instance \[cmdb\_ci\_db\_ora\_instance\]|Uses::Used by|OCI DB Home \[cmdb\_ci\_oci\_db\_home\]|

    |CI|Field|Referenced CI|
    |---|-----|-------------|
    |Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|Oracle Instance \[cmdb\_ci\_db\_ora\_instance\]|

    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().


## OCI tag discovery

The pattern extension sections collect tags and populate them in the Key Value \[cmdb\_key\_value\] table.

-   **Oracle OCI - Exadata Infra \(LP\)**

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the OCI Exadata Infrastructure \[cmdb\_ci\_oci\_exadata\_infrastructure\] table.|

-   **Oracle OCI - Exadata DB Server \(LP\)**

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the OCI Exadata DB Server \[cmdb\_ci\_oci\_exadata\_db\_server\] table.|

-   **Oracle OCI - Exadata DB Cluster \(LP\)**

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the OCI Exadata Cluster \[cmdb\_ci\_oci\_exadata\_cluster\] table.|

-   **Oracle OCI - Exadata DB Node \(LP\)**

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the OCI Exadata Cluster Node \[cmdb\_ci\_oci\_exadata\_cluster\_node\] table.|

-   **Oracle OCI - Exadata DB Home \(LP\)\***

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the OCI DB Home \[cmdb\_ci\_oci\_db\_home\] table.|

    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().

-   **Oracle OCI - Exadata DB Instance \(LP\)\***

    |Field|Description|
    |-----|-----------|
    |Key \[key\]|Tag name.|
    |Value \[value\]|Tag value.|
    |Configuration item \[configuration\_item\]|References the Oracle Instance \[cmdb\_ci\_db\_ora\_instance\] table.|

    \*This pattern runs only when the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property is set to true. For more information, see [Use dedicated Exadata classes]().


-   **[Use dedicated Exadata classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-oracle-exadata-db-classes.md)**  
Use a system property to control whether Oracle Exadata DB Homes and databases are discovered in dedicated Exadata classes.

**Parent Topic:**[Oracle Cloud Infrastructure \(OCI\) discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cloud-infrastructure-discovery.md)

**Related topics**  


[OCI DB Home pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-db-home-pattern.md)

[Oracle Exadata and OCI databases discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-exadata-database-pattern.md)

