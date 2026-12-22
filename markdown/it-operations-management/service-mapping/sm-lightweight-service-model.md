---
title: Service Mapping Lightweight Service Model
description: The Lightweight Service Model is an optimized architecture for storing and determining service topology. It maintains current service data without storing historical snapshots, reducing storage overhead and improving performance for large configuration item inventories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/sm-lightweight-service-model.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-08-10"
reading_time_minutes: 3
keywords: [service mapping, lightweight service, service architecture, service model, service topology]
breadcrumb: [Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Service Mapping Lightweight Service Model

The Lightweight Service Model is an optimized architecture for storing and determining service topology. It maintains current service data without storing historical snapshots, reducing storage overhead and improving performance for large configuration item inventories.

## Comparison with the traditional model

The Lightweight Service Model is an alternative architecture for Dynamic service instances and Tag-Based service instances in Service Mapping. Unlike the traditional model, which maintains a complete history of service topology snapshots, the Lightweight Service Model stores only the current state of service topology.

|Traditional model|Lightweight Service Model|
|-----------------|-------------------------|
|Stores complete history of service topology snapshots|Stores only current service topology data|
|Historical records are available for all past updates|No historical snapshots retained; the history timeline isn't available|
|Slower update cycles due to historical data management|Faster update cycles|
|Can query past service topology states and change history|Can query current state only, with direct access to service topology data|

## Benefits of the Lightweight Service Model

Service Mapping AI capabilities enable creating services at scale. While scaling up the mapping, the Lightweight Service Model becomes crucial for scaling up the performance.

When a service operates under the Lightweight Service Model, service topology updates are significantly faster because the system doesn't maintain historical snapshot data. In addition, storage requirements are reduced because only current service topology data is stored.

## Creating Lightweight services

By default, Dynamic and Tag-Based services use the traditional model. When the **sn\_app\_service\_ext.sm.lightweight.by\_default** system property is `true`, these services are created as Lightweight. The property takes effect only on instance releases that support the Lightweight Service Model. For the full procedure, see [Enable Lightweight services by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/enable-lightweight-services-by-default.md).

When the property is `true`, the following services are created as Lightweight:

-   Dynamic and Tag-Based services that you create in Common Service Data Model \(CSDM\).
-   Services that you create from the Tag-based Service Mapping list in the Service Mapping workspace.
-   Services that you create from tag-based candidates in the Unified Service wizard.

Dynamic services that a Service Graph Connector creates are also Lightweight when the connector source is listed in the **sn\_sm\_scoped\_app.sgc\_discovery\_sources** system property. Separate multiple sources with commas.

Manual services are created as regular services. A manual service that you convert to Dynamic also stays a regular service, and you can then convert it to Lightweight.

The Lightweight Service Model isn't supported on instances where the Domain Separation plugin is active.

For more information on how to create a Lightweight service, see [Create a Lightweight service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/create-lightweight-service.md). To change or remove a Lightweight service, see [Edit a Lightweight service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/edit-lightweight-service.md) and [Delete a Lightweight service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/delete-lightweight-service.md).

## Converting a service to Lightweight Service Model

Conversion to the Lightweight Service Model is permanent and one-way. After you convert a service to Lightweight Service Model, you can't reverse this change. Historical snapshots that were stored under the traditional model are deleted and can't be restored.

When you convert a service to Lightweight, the system deletes the service's container, environment, and layer records. It then stores the current topology as flat records in the Service Edges \[sm\_service\_edge\] table. When Event Management is installed, custom impact rules move to the Impact Rule \[em\_impact\_rule\] table.

The service types that can be converted to Lightweight are Tag-Based and Dynamic.

\[Omitted image "lightweight-screenshot.png"\] Alt text: Convert to Lightweight link

Use the Lightweight Service Model related link to convert a service. For the full procedure, see [Convert a service instance to Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/convert-service-instance-lightweight.md).

**Related topics**  


[Convert a service instance to Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/convert-service-instance-lightweight.md)

