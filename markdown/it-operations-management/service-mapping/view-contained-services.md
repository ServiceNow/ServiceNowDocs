---
title: View contained service instances in classic Service Mapping
description: A contained service instance is a reference included into another, dependent service instance. You can open the contained service map directly from within the dependent service map.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/view-contained-services.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Service instance analysis and maintenance using classic Service Mapping, Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# View contained service instances in classic Service Mapping

A contained service instance is a reference included into another, dependent service instance. You can open the contained service map directly from within the dependent service map.

## Before you begin

Roles required: service\_mapping\_user

## About this task

The service that contains a reference to another service instance, becomes a dependent service. The service that you include as a reference is a contained service.

\[Omitted image "linked-services-dependent-contained.png"\] Alt text: Map showing a contained service.

## Procedure

1.  Open the service instance map.

    1.  Navigate to **All** &gt; **CSDM** &gt; **Manage Technology Management Services** &gt; **Service Instance**.

    2.  Select the needed service instance.

    3.  On the service instance page, select **View Map**.

2.  Right-click the CI that is the contained service, and select **Show contained service**.

    The map shows an automatic redirection to the web address for the contained service. No additional tabs need to open.


**Parent Topic:**[Service instance analysis and maintenance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/c_SvcPlanningAndAnalysisUsingMaps.md)

