---
title: Configure Elasticsearch connectors for MPN health status collection
description: Configure a connector instance to collect health status data from a mobile private network \(MPN\) Elastic index and optionally customize the health status rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/configure-mpn-rag-status-collection.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [RAG status, connector instance, MPN]
breadcrumb: [Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure Elasticsearch connectors for MPN health status collection

Configure a connector instance to collect health status data from a mobile private network \(MPN\) Elastic index and optionally customize the health status rules.

## Before you begin

-   [Create Basic Auth Credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/create-credentials-basic-auth.md)
-   [Create HTTP\(S\) Connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/create-https-connection.md)

Each radio and core server CI must have a `name` that matches the `resource_id` of its health status record and a `correlation_id` that matches the record's `assurance_id`. Both values must match so that the correct CI is selected when the same element name exists in more than one site. If no CI matches, the health status is still calculated, but it isn't associated with a CI. For more information, see [Metric-to-CI binding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/metric-to-ci-binding-tsom-sgc.md).

The MID Server must have Access Control \(ACL\) records for each of the following tables:

-   `sn_tsom_em_conns_kpi_definitions` \(KPI and Health Definitions table\)
-   `cmdb_ci_network_service_instance`
-   `cmdb_ci_app`

For more information, see [Set up a MID Server role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_SetupMIDServerRole.md).

Roles required: `tsom_assurance_admin` and assigned roles for MID Server

## About this task

Use health status collection to monitor the health of radio and core server components in your MPN and to identify and respond to issues.

The connector instance for health status collection is created automatically but is inactive by default.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

2.  Select **Nokia MPN Pull Connector**.

3.  In the Connector Instances related list, select **Nokia MPN Health Status**.

4.  Review the **Event collection schedule** field.

    This value defaults to 60 seconds. Change it if you need a different polling interval for this instance.

5.  Add a MID Server.

    1.  In the **MID Servers for Connectors** section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Save your selection by selecting the green check mark.

6.  Customize the health status rules.

    Health rules are records in the KPI and Health Definitions \[`sn_tsom_em_conns_kpi_definitions`\] table. Filter the table for **Record Type** **is** `health_rule`. There is one active record for each component type: `Nokia / radio` and `Nokia / core_server`. To customize a rule, edit the JSON in the **Rule Set** field. The field has a limit of 8000 characters.

    **Note:**

    If the Rule Set contains invalid JSON, the system skips health status evaluation for that component type and logs an error. If no active health rule exists for a component type, the system raises an event with Unknown status.

7.  Select the **Active** check box to activate the connector instance.

8.  Select **Update**.


## Result

The connector instance begins polling the configured MPN Elastic index and calculates a health status for each radio and core server component by using the active rule set.

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

**Related topics**  


[Mobile private network health status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/rag-status-overview.md)

[MPN health status rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/mpn-rag-status-rule-reference.md)

[Configure elastic event pull connectors for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-mpn-connectors-for-events-and-metrics.md)

[Metric-to-CI binding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/metric-to-ci-binding-tsom-sgc.md)

