---
title: Link service instances
description: You can manually link two service instances by adding a reference to one service instance into another service instance. The service that contains the reference, becomes a dependent service. The service that you include as a reference is a contained service. You can link service instances to create dependencies for impact monitoring in Event Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/link-services-to-services.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Fine-tune service instances, Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Link service instances

You can manually link two service instances by adding a reference to one service instance into another service instance. The service that contains the reference, becomes a dependent service. The service that you include as a reference is a contained service. You can link service instances to create dependencies for impact monitoring in Event Management.

## Before you begin

You can edit discovered and manually created service instances.

**Important:** You cannot fine-tune or edit tag-based and dynamic services from the map.

Ensure that you know the name and the service type of the service instance, to which you want to add a reference.

Role required: app\_service\_admin or service\_mapping\_admin

## About this task

To create a link, add a reference to the relevant service instance as an outgoing connection of the relevant CI inside another service instance. For example, you can add the UK Portal service instance as a link to the Online Store service instance. In this case, the Online Store service becomes dependent on the UK Portal service that it contains. The Online Store service reflects discovery errors for its contained service in the Edit map mode, as well as alerts in Event Management.

\[Omitted image "linked-services-dependent-contained.png"\] Alt text: Linked service instance

When you link a service instance to another service instance, the information about the CI, to which you linked the service, is updated in the CMDB. The CMDB recognizes other service instances that use the same applicative flow, and adds the contained service instance to these service instances by analogy. The same logic applies when you remove a contained service instance: The system removes it from all service instances where you either manually linked this service or the system linked this service by analogy.

When using Service Mapping, you may want to link service instances to create:

-   A dependency between two service instances.
-   A placeholder for a map branch that Service Mapping failed to discover. If you create or customize a pattern to discover the configuration item \(CI\) serving as an entry point for the contained service instance, Service Mapping can discover this contained service.
-   An indication that an service instance contains a branch, which Service Mapping cannot discover.

You can add an service instance as a contained service to as many service instance as necessary.

## Procedure

1.  Navigate to **Service Mapping** &gt; **Application Services**.

2.  Click **View map** next to the relevant service instance.

3.  If needed, click **Edit** to ensure that the map is in Edit mode.

4.  Right-click the CI to which you want to link a service instance as a reference.

5.  Select **Add A CI**.

6.  In the Add a CI dialog box, select the service instance you want to add as a contained service:

<table id="table_pks_kwh_vcb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

CI Type

</td><td>

Select the relevant service type from this list: -   `Tag-Based Application Service`
-   `Mapped Application Service` for discovered or manually created service instances
-   `Calculated Application Service` for dynamic services
-   `Dynamic CI Group`


</td></tr><tr><td>

CI Name

</td><td>

Select the name of the service instance that you want to link as a contained service.

</td></tr></tbody>
</table>7.  Click **Submit**.

    The icon for the contained service appears on the map.


**Parent Topic:**[Fine-tune service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-implement-business-service-maps.md)

**Related topics**  


[Application services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/application-services.md)

[View dependent application services in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-linked-services.md)

[View contained application services in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-contained-services.md)

