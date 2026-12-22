---
title: External Content Connectors tables excluded from instance clones
description: The instance cloning process doesn't copy data from the following External Content Connectors tables to the clone target instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/search-administration/tables-excluded-instance-clone-external-content-connectors.html
release: australia
product: Search Administration
classification: search-administration
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Cloning considerations for External Content Connectors, Configure, External Content Connectors, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# External Content Connectors tables excluded from instance clones

The instance cloning process doesn't copy data from the following External Content Connectors tables to the clone target instance.

## Excluded tables

These tables contain instance-specific runtime data that doesn't need to be cloned. When you configure and run external content connectors on the clone target instance, the system populates these tables with the relevant data.

-   External Content Connector Change Processing DEK \[sn\_ext\_conn\_cp\_dek\]
-   External Content Connector Content Processing State \[sn\_ext\_conn\_content\_processing\_state\]
-   External Content Connector Crawl Events \[sn\_ext\_conn\_connector\_crawl\_event\]
-   External Content Connector Crawl Statistics \[sn\_ext\_conn\_connector\_crawl\_statistics\]
-   External Content Connector Crawl Store \[sn\_ext\_conn\_crawl\_store\] External Content Connector Crawl User \[sn\_ext\_conn\_crawl\_user\]
-   External Content Connector Crawl User \[sn\_ext\_conn\_crawl\_user\]
-   External Content Connector Crawl User Mapping Statistics \[sn\_ext\_conn\_connector\_crawl\_user\_mapping\_statistics\]
-   External Content Connector Health Check \[sn\_ext\_conn\_connector\_health\_check\]
-   External Content Connector Job \[sn\_ext\_conn\_connector\_job\]
-   External Content Connector Job Queue \[sn\_ext\_conn\_connector\_job\_queue\]
-   External Content Connector Job Queue for the MID Server \[sn\_ext\_conn\_connector\_job\_queue\_mid\]
-   External Content Connector Schedule \[sn\_ext\_conn\_connector\_schedule\]
-   External Content Connector Starting Points \[sn\_ext\_conn\_connector\_start\_point\]
-   External Content Connector Store Backup \[sn\_ext\_conn\_connector\_store\_backup\]
-   External Content Connector Summary \[sn\_ext\_conn\_admin\_connector\_summary\]
-   External Content Connector Usage \[sn\_ext\_conn\_connector\_usage\]
-   External Content Connector User Mapping Script Test Executions \[sn\_ext\_conn\_user\_mapping\_script\_test\_executions\]

For details on how cloning affects external content connectors, see [Cloning considerations for External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/cloning-considerations-external-content-connectors.md).

**Parent Topic:**[Cloning considerations for External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/cloning-considerations-external-content-connectors.md)

