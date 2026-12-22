---
title: Service Mapping flow
description: Learn about high-level tasks users having different roles perform in Service Mapping.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/service-mapping-flow.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Service Mapping flow

Learn about high-level tasks users having different roles perform in Service Mapping.

In Service Mapping, users collaborate to map, review, and monitor an organization's service instances.

**Note:** For a complete list of Service Mapping roles, see [Components installed with Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/components-installed-with-service-mapping.md).

A typical Service Mapping workflow has the following stages:

1.  The administrator performs basic obligatory configurations to set up Service Mapping. See [Configuring Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-setup.md) for more details.
2.  The administrator maps organization service instances in bulk. In addition, the administrator may map some service instances individually. See [Map multiple service instances suggested by classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-business-services-in-bulk.md) for more information about mapping services in bulk.
3.  The administrator fixes service instance errors in bulk, as described in [Fix service instance errors in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-bus-serv-errors-by-category.md).
4.  The administrator reviews the results of the initial mapping, resolving errors in individual service instances. See [Fix errors in individual service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-or-ignore-errors-business-service-map.md) for more details.
5.  The administrator sends fixed service instances to the service instance owner for review. See [Send service maps for review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/send-business-service-for-review.md) for more information.
6.  The service instance owner checks that the service instance maps are complete and all major components comprising it are correctly represented. If necessary, the owner leaves comments, referred to as reject messages, on service instance maps for the Service Mapping administrator to implement. See [Review service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-service-map.md).
7.  The administrator uses the feedback from the service instance owner to fine-tune the service maps, and then resends them to the owner for review. For more information about fine-tuning a service map, see [Fine-tune service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-implement-business-service-maps.md).
8.  If the revised service instance maps are satisfactory, the service instance owner approves them. If not, the owner requests further fixes, which the administrator must address. See [Review service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-service-map.md).
9.  The administrator finalizes the service instances by configuring access and setting advanced attributes, such as criticality. To learn more, see [Service instance completion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/advanced-business-service-definitions.md).
10. After the service instance definition is complete, the Service Mapping user can view service maps. To learn more about maintaining the service instances using Service Mapping, see [Service instance analysis and maintenance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_SvcPlanningAndAnalysisUsingMaps.md).

\[Omitted image "SMMapFlow.png"\] Alt text: Service Mapping flow

In addition to these tasks, there may be a need to customize patterns that Service Mapping uses to discover devices and applications forming service instances. Users must have the pd\_admin role to customize patterns. In the base system, the service\_mapping\_admin role contains the pd\_role. Customizing patterns requires basic knowledge of programming.

**Parent Topic:**[Exploring Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-get-started.md)

**Related topics**  


[Control access to service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/control-user-access-to-business-services.md)

