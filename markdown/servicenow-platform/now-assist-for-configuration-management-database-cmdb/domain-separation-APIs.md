---
title: CMDB APIs \(CMDB SDK\)
description: Use CMDB APIs to create, update, and read operations on the CMDB. Domain separation is supported in CMDB APIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/domain-separation-APIs.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB APIs \(CMDB SDK\)

Use CMDB APIs to create, update, and read operations on the CMDB. Domain separation is supported in CMDB APIs.

## CMDB APIs \(CMDB SDK\)

Use the following CMDB APIs to create, update, and read operations on the CMDB:

-   [CMDBGroupAPI - Scoped](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_CMDBGroupAPIScoped.md)
-   [CMDBTransformUtil - Global](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_CMDBTransformUtilAPI.md)
-   [CMDBUtil - Global](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_CMDBUtilAPI.md)
-   [IdentificationEngineScriptableApi](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_IdentEngineScriptAPI.md)
-   [IdentificationEngine - Scoped](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/IdentificationEngineScopedAPI.md)

## Domain separation in CMDB APIs

Domain separation enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can control several aspects of this separation, including which users can see and access data.



CMDB APIs are used for accessing the CMDB from a script. CMDB stores the CI and relation information; CMDB is domain separated.

CMDB APIs support the following operations:

-   Create a new CI:

    This operation goes through the Identification and Reconciliation Engine which supports domain separation when creating a CI. The domain of the caller is used for this operation.

-   Update an existing CI:

    This operation goes through the Identification and Reconciliation Engine which supports domain separation when creating a CI. The domain of the caller is used for this operation.

-   Create/Delete relations:

    The cmdb\_rel\_ci table is not domain separated.

-   Query CMDB CI/Query CMDB table:

    Results are filtered by the domain\(s\) visible to the caller.

-   Query CMDB metadata table:

    Metadata information is not domain separated.


## Setting up domain separation for CMDB APIs

If domain separation is enabled for CMDB, then it is also available for CMDB APIs.

## Data separation

Data is stored and domain separated in CMDB. There is no additional work needed from the CMDB API perspective.

## Configuring a domain-separated environment

The configuration is done at the CMDB level.

## If a domain column is present for base system application tables

See the [Domain separation in CMDB Health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-health-domain-separation.md) topic.

## Tenant domains and application data

There is no application-specific data to manage with CMDB.

**Related topics**  


[Domain separation and Configuration Management Database \(CMDB\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/domain-separation-cmdb.md)

