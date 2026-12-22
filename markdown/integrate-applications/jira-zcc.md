---
title: Jira \(REST\)
description: The Jira connector enables access to issue tracking, project management, and workflow data from your Jira instance without moving or copying data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/jira-zcc.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Jira connector, REST connector, zero-copy connector, issue tracking, project management]
breadcrumb: [Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Jira \(REST\)

The Jira connector enables access to issue tracking, project management, and workflow data from your Jira instance without moving or copying data.

Connection admins set up connections to Jira in the Zero Copy Connector Hub and grant data stewards access. Data stewards use the connection to create data fabric tables and map data from Jira. Users can then access Jira data through the table list view or GlideRecord scripts. For details, see [Managing data fabric tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/managing-data-fabric-tables-zcc.md).

**Note:**

This connector is available starting with Australia patch 6.

Jira is a REST connector. Before you set up this connection, review [REST connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/rest-connectors.md) for prerequisites, authentication requirements, and API consumption considerations.

## Known limitations

The Projects table does not support filtering, sorting, or column selection pushdown to the source system. Because the Jira Projects endpoint does not support the same query parameters as other Jira tables, these operations are evaluated locally.

## Supported data types

|Jira|Data fabric table|
|----|-----------------|
|varchar|String|
|bigint|Long Integer String|
|boolean|True/False|
|timestamp \[3\]|Basic Date/Time|

**Related topics**  


[Create a Jira connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-jira-connection-zcc.md)

