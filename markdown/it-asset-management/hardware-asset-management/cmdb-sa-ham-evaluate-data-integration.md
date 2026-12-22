---
title: Evaluate HAM data integration coverage
description: Identify supported model categories and attributes from a Discovery pattern or Service Graph Connector to evaluate data coverage and upgrade requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/cmdb-sa-ham-evaluate-data-integration.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 2
keywords: [HAM data integration coverage, attribute coverage for model categories, Discovery pattern coverage, Service Graph Connector coverage, supported model categories and attributes]
breadcrumb: [Analyze data integrations, Use HAM advisor, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Evaluate HAM data integration coverage

Identify supported model categories and attributes from a Discovery pattern or Service Graph Connector to evaluate data coverage and upgrade requirements.

## Before you begin

Role required: sn\_cmdb\_admin

## Procedure

1.  Navigate to the CMDB success advisor landing page.

2.  On the HAM card, select **View insights**.

3.  Select the **Data integrations** tab.

4.  Find the Discovery pattern or Service Graph Connector by selecting the respective cards.

5.  Identify the status of your Discovery patterns and Service Graph Connectors to improve CMDB data coverage.

6.  Select the link in the **Supported CI classes** field of a data integration source.

7.  In the Supported model categories and attributes dialog box, review the attribute coverage details for model categories.

    The following details are available:

    -   Integration suggested vs. installed version
    -   Supported CI classes identified as model categories
    -   List of attributes and whether each is supported by the selected data integration source
8.  If the installed version is earlier than the suggested version, select the **View available versions** link to open Application Manager.

    **Note:** The **View available versions** link is available only when applicable for a data integration source. Access to Application Manager is controlled by its own roles. See [Application Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/application-manager.md).

9.  Determine which hardware asset attributes are being populated by the integration and whether an upgrade is needed to improve the data coverage.

    Available options for improving the data coverage are:

    -   For Discovery patterns, you can perform the following actions based on the applicable criteria:
        -   If you have the pd\_user, you can select **View pattern** for a Discovery pattern to view the pattern. For more information, see [Patterns and horizontal discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/c-UsingPatternsForHorizontalDiscovery.md).
        -   If you have the pd\_admin role, you can select **View pattern** for a Discovery pattern to understand its contribution and modify the pattern to maximize the attribute coverage. For more information, see [Patterns and horizontal discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/c-UsingPatternsForHorizontalDiscovery.md).
        -   Select **Install plugin** for a pattern that isn't installed to open the Application Manager for the plugin that provides the pattern.
    -   For Service Graph Connectors, you can perform the following actions based on the applicable criteria:
        -   Select **Install connector** to open Application Manager for the connector.
        -   If you have the cmdb\_inst\_admin role, select **Create connection** to configure a Service Graph Connector from SGC Central. For more information, see [Create a connection for a Service Graph Connector in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/sgcc-create-connection.md).
        -   If you have the cmdb\_inst\_admin role, select **View connections** to open and review details of existing installed connections importing hardware asset data within SGC Central. For more information, see [Viewing connections for a Service Graph Connector in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/sgcc-viewing-installed-connection.md).

