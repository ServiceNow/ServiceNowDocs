---
title: CSDM implementation stage — Crawl
description: In the Crawl stage, you work on base-system CMDB tables that are associated with IT Service Management \(ITSM\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/common-service-data-model-csdm/csdm-implement-crawl-stage.html
release: brazil
product: Common Service Data Model \(CSDM\)
classification: common-service-data-model-csdm
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Implement, Common Service Data Model \(CSDM\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CSDM implementation stage — Crawl

In the Crawl stage, you work on base-system CMDB tables that are associated with IT Service Management \(ITSM\).

## Benefits of the operations that you perform in the Crawl stage

-   The operations provide the minimum CMDB support requirements for Incident Management and Change Management.
-   Setting up APM is faster because your business application data is in the correct place in the CMDB.
-   The operations build the foundation for using DevOps because your Agile development component data is populated and ready to relate to your applications.
-   Service Mapping is ready to use for mapping entry points because your service instance data is populated.
-   The operations build the foundation for using TLM risk details, a capability of APM.

    The operations prepare you to manage and monitor the life cycles and versions of the underlying technologies of the business applications in your enterprise.

    The data enables you to identify outdated or at-risk software using APM, Service Mapping and Software Asset Management \(SAM\) Professional.


## Tables that you work on during the Crawl stage

**Important:** Future products and product enhancements depend on the data that you prepare in each of the tables.

During this stage, you work on the following base-system CMDB tables:

-   Business Application \[cmdb\_ci\_business\_app\] table
-   Mapped Application Service \[cmdb\_ci\_service\_discovered\] table.
-   Application \[cmdb\_ci\_appl\] table \(discoverable\)
-   Server/host \(discoverable\)

**Note:** Some of the classes that you implement in this stage are logical CIs. Logical CIs aren’t created through Discovery, so their **Model ID** values might not refer to product model \(application model, service model, or software model\) records. To help you to migrate to a product-centric management paradigm, each instance of a logical CI should be associated with a product model. See [Auto-generate product models for logical CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/common-service-data-model-csdm/csdm-auto-create-prod-model-for-ci.md).

\[Omitted image "implementation-stage-crawl.png"\] Alt text: Tables that you work on during the Crawl stage.

Start by focusing on applications and the application-related data in these areas and tables:

-   **Business Application \[cmdb\_ci\_business\_app\] table**

    A business application is a base-system CMDB table that stores your inventory, application portfolio, and their metadata.

    **Note:** Because this table holds conceptual data, not operational CIs, it is not used by ITSM Incident Management, Problem Management, or Change Management processes.

-   **Agile Development Component \[cmdb\_ci\_sdlc\_component\] table**

    An Agile development component is a CI that represents a unique development effort of code. It represents parts of a larger business application or digital product broken down into its individually developed components. In other words, the Agile development component is a software element of a larger application or technology. Agile development component CI records in the Agile Development Component \[cmdb\_ci\_sdlc\_component\] table enable the DevOps product to provide enhanced capabilities for visualizing and managing your application development pipeline.

    The table represents the software part or element of a larger whole for applications and infrastructure. Related material may serve as representative of developmental details. It can be used if you must identify the stratification of a business application or digital product.

    **Note:** Because the table holds logical data, not operational CIs, it is not used by ITSM Incident Management, Problem Management, or Change Management processes.

-   **Service Instance \[cmdb\_ci\_service\_auto\] table \(formerly Application Service table\)**

    The service instance is typically the system that a caller identifies when they report an issue with an application.

    A mapped service instance is a base-system CMDB table that identifies the related business application in use. The service instance ties all the elements of the CSDM together where applications are present.

    You might have several service instances representing each deployment based on the environment \(development, QA, production\) and location or geography \(North America, Asia Pacific\).

    Because service instances are logical in nature, they should use the Logical life-cycle value pairs. Service instances follow the same life-cycle guidance as any other logical CI.

    See [Use Service instance \(Application Services\) dashboard to monitor health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/app-service-dashboard.md).

-   **Application \[cmdb\_ci\_appl\] table**

    An application is a base-system CMDB table that represents the discoverable instance of an application: code related to a process in use on a host. This table isn't an inventory of your applications. Because of the high level of complexity involved, don't try to manually populate the application table. Discovery creates and maintains this table.

    **Important:** The application table \[cmdb\_ci\_appl\] isn't an inventory or portfolio of your applications. Don't make the mistake of storing managed application details in the application table. Those details \(inventory or application portfolio objects\) belong in the business application table \(as documented in [Design &amp; Planning domain in the CSDM model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/common-service-data-model-csdm/design-domain.md)\).

    The application might be identified as the root cause of an incident. However, if you're not using Event Management, the application might not be the initial cause.

    If you're using Discovery, applications are automatically related to their host, which provides an impact hierarchy from server-to-host applications.


**Parent Topic:**[Implementing the CSDM framework in stages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/common-service-data-model-csdm/csdm-implementation-stages.md)

