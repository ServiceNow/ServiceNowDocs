---
title: Data mapping for Microsoft Intune
description: Data from the Microsoft Intune data sources is mapped and transformed into the ServiceNow CMDB Configuration Item \(CI\) class definitions using the Robust Transform Engine \(RTE\). Data is inserted into the ServiceNow CMDB using the Identification and Reconciliation Engine \(IRE\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-data-mapping-intune.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 1
breadcrumb: [Microsoft Intune, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Data mapping for Microsoft Intune

Data from the Microsoft Intune data sources is mapped and transformed into the ServiceNow CMDB Configuration Item \(CI\) class definitions using the Robust Transform Engine \(RTE\). Data is inserted into the ServiceNow CMDB using the Identification and Reconciliation Engine \(IRE\).

## Data mapping for Microsoft Intune

When you complete setting up the connection, you can configure the integration to periodically pull data from Microsoft Intune.

The following table lists the data sources, the staging tables, and the target tables as CMDB CI classes for Microsoft Intune.

<table id="table_data_mapping" class="custom-rows"><thead><tr><th class="filter">

Data source

</th><th>

Staging table

</th><th>

Target tables

</th></tr></thead><tbody><tr><td>

SG-Intune Software Removal

</td><td>

sn\_cmdb\_int\_util\_remove\_record

</td><td>

[Software \[cmdb\_ci\_spkg\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

</td></tr><tr><td>

SG-Intune Computer

</td><td>

sn\_intune\_integrat\_computer

</td><td>

[Network Adapter \[cmdb\_ci\_network\_adapter\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md) [Computer \[cmdb\_ci\_computer\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

 [Software \[cmdb\_ci\_spkg\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

 [IP Address \[cmdb\_ci\_ip\_address\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

</td></tr><tr><td>

SG-Intune Devices

</td><td>

sn\_intune\_integrat\_devices

</td><td>

[Software \[cmdb\_ci\_spkg\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md) [Handheld Computing Device \[cmdb\_ci\_handheld\_computing\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

 [IP Address \[cmdb\_ci\_ip\_address\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

 [Network Adapter \[cmdb\_ci\_network\_adapter\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

</td></tr><tr><td>

SG-Intune Software

</td><td>

sn\_intune\_integrat\_software

</td><td>

[Handheld Computing Device \[cmdb\_ci\_handheld\_computing\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md) [Computer \[cmdb\_ci\_computer\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

 [Software \[cmdb\_ci\_spkg\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-intune-classes.md)

</td></tr></tbody>
</table>You can use the IntegrationHub ETL app to view the data maps. See [IntegrationHub ETL](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integration-hub-etl/integrationhub-etl.md) for more information.

