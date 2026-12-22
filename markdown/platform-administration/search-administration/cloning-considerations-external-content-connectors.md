---
title: Cloning considerations for External Content Connectors
description: After you clone an instance, external content connectors that require authentication need their credentials reconfigured on the target instance before they can work again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/search-administration/cloning-considerations-external-content-connectors.html
release: australia
product: Search Administration
classification: search-administration
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, External Content Connectors, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Cloning considerations for External Content Connectors

After you clone an instance, external content connectors that require authentication need their credentials reconfigured on the target instance before they can work again.

## How cloning affects external content connectors

Customers often clone an instance to evaluate changes. The cloning process doesn't copy credential records for external content connectors, so you must reconfigure them manually on the target instance. An external content connector that requires authentication doesn't work until you reconfigure its credentials.

After a clone completes, the system automatically runs a post-clone recovery script for External Content Connectors. For each external content connector that requires authentication, the script does the following:

-   Resets the connector to the not\_configured state.

    **Note:** This state prevents the connector from running until its connection settings are reconfigured.

-   Clears references to any credentials that the connector used on the clone source instance.
-   Clears external content connector system property values that are specific to the clone source instance.

## Connectors that don't need reconfiguration

Connectors that don't use per-instance credentials retain their configuration on the clone target instance. The system copies their configuration from the clone source instance, so they continue to work as before. The following connector types don't have credentials that need to be reconfigured after cloning:

-   [ServiceNow product documentation external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/servicenow-product-documentation-external-content-connector.md)
-   [Webcrawler external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/webcrawler-external-content-connector.md)

## Tables excluded from the clone process

Some External Content Connectors tables contain instance-specific runtime data. The clone process doesn't copy data in these tables over from the clone source instance to the clone target instance. For the list of tables that don't get their data copied over, see [External Content Connectors tables excluded from instance clones](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/tables-excluded-instance-clone-external-content-connectors.md).

## What to do after you clone an instance

When you open the External Content Connectors user interface after a clone, it tells you if connectors have missing credential records, so you know which connectors to reconfigure. To reconfigure credentials for a connector that requires authentication, see [Reconfigure external content connectors after cloning an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/reconfigure-ext-cont-connectors-after-instance-clone.md).

You can also see details of connectors that are missing credential records on the connector health dashboard. For details on the connector health dashboard, see [Resolve health issues for an external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/resolve-health-issues-external-content-connector.md).

-   **[Reconfigure external content connectors after cloning an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/reconfigure-ext-cont-connectors-after-instance-clone.md)**  
Restore external content connectors that require authentication on a cloned instance by reconfiguring their connection settings and credentials.
-   **[External Content Connectors tables excluded from instance clones](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/tables-excluded-instance-clone-external-content-connectors.md)**  
The instance cloning process doesn't copy data from the following External Content Connectors tables to the clone target instance.

**Parent Topic:**[Configuring External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/configuring-ext-cont-connectors.md)

