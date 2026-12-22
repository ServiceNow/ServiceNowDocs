---
title: Azure Subscriptions Discovery For Management Group pattern-based discovery
description: Discovery and Service Mapping Patterns finds Azure Subscription entities under Management Groups on your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/azure-sub-mgmt-group-pattern.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Azure Subscriptions Discovery For Management Group, Azure Subscriptions, Azure Management Groups, Azure discovery, Azure patterns]
breadcrumb: [Microsoft Azure discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Azure Subscriptions Discovery For Management Group pattern-based discovery

Discovery and Service Mapping Patterns finds Azure Subscription entities under Management Groups on your cloud environment. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Pattern-based discovery and mapping requirements

Verify the Azure discovery prerequisites section in [Microsoft Azure Cloud discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/azure-cloud-discovery-patterns.md).

## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the Azure Subscriptions Discovery For Management Group pattern.

<table id="table_cloud_service_account"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Account Id \[account\_id\]

</td><td>

Subscription name or account ID.-   Subscription account: The Azure subscription name
-   Management account: The management group account ID

</td></tr><tr><td>

Name \[name\]

</td><td>

Name of the account.-   Subscription account: The display name of the subscription
-   Management account: The service account name

</td></tr><tr><td>

Discovery credentials \[discovery\_credentials\]

</td><td>

Azure credential from the Credentials \[discovery\_credentials\] table.

</td></tr><tr><td>

Datacenter URL \[datacenter\_url\]

</td><td>

The Azure management endpoint URL for the account.

</td></tr><tr><td>

Datacenter Type \[datacenter\_type\]

</td><td>

The type of datacenter: **Azure Datacenter \[cmdb\_ci\_azure\_datacenter\]**.

</td></tr><tr><td>

Parent account \[parent\_account\]

</td><td>

References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table \(Management account\).

</td></tr><tr><td>

Is management account \[is\_master\_account\]

</td><td>

Indicates whether this is a management group account. -   **true**: Management account
-   **false**: Subscription account

</td></tr><tr><td>

Object ID \[object\_id\]

</td><td>

Subscription name or account ID.-   Subscription account: The Azure subscription name
-   Management account: The management group account ID

</td></tr><tr><td>

Life Cycle Stage \[life\_cycle\_stage\]

</td><td>

Life cycle stage of the account.Subscription account: Derived from the subscription state in Azure.

-   **Operational**: The subscription state is Enabled or Past Due.
-   **End of Operation**: The subscription state is Warned or Disabled.
-   **End of Life**: The subscription state is Expired.

 Management account: **Operational**

</td></tr><tr><td>

Life Cycle Stage Status \[life\_cycle\_stage\_status\]

</td><td>

Life cycle stage status of the account.Subscription account: Derived from the subscription state in Azure.

-   **In Use**: The subscription state is Enabled.
-   **Billing Past Due**: The subscription state is Past Due.
-   **Action Required**: The subscription state is Warned.
-   **On Hold**: The subscription state is Disabled.
-   **Retired**: The subscription state is Expired.

 Management account: **In Use**

</td></tr><tr><td>

Operational status \[operational\_status\]

</td><td>

Operational status of the account.Subscription account: Derived from the subscription state in Azure.

-   **Operational**: The subscription state is Enabled or Past Due.
-   **Non-Operational**: The subscription state is Warned, Disabled, or Expired.

 Management account: **Operational**

</td></tr></tbody>
</table>## CI references

The Azure Subscriptions Discovery For Management Group pattern creates these references to support Azure Subscriptions Discovery For Management Group discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI/Table|Field|Referenced CI|
|--------|-----|-------------|
|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(Subscription account\)|Parent account \[parent\_account\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(Management account\)|
|Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] \(Subscription account\)|

## Azure Tag discovery

The Azure Subscriptions Discovery For Management Group pattern collects tags and populates them in the Key Value \[cmdb\_key\_value\] table.

|Field|Description|
|-----|-----------|
|Key \[key\]|Tag name.|
|Value \[value\]|Tag value.|
|Configuration item \[configuration\_item\]|References the Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\] table \(Subscription account\).|

**Parent Topic:**[Microsoft Azure Cloud discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/azure-cloud-discovery-patterns.md)

