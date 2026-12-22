---
title: View CIs in a service instance
description: View a complete list of CIs that make up a service instance, including CIs not shown on the service map: tracked configuration files, endpoints, processes, and network devices.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/view-ci-list.html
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

# View CIs in a service instance

View a complete list of CIs that make up a service instance, including CIs not shown on the service map: tracked configuration files, endpoints, processes, and network devices.

## Before you begin

Role required: service\_mapping\_admin or service\_mapping\_user

## About this task

By default, service maps show application CIs and connections between them. The rest of the CIs behind applications and connections between them are hidden. The CI list displays the following additional CIs:

-   Servers that host applications.
-   Network devices like routers or switches.
-   Processes running on hosting servers. Processes are used for identification and classification of applications.
-   Tracked configuration files for applications that are part of the service.
-   Endpoints belonging to the applications. Endpoints contain information necessary for connecting to applications, like hosts and ports.
-   The service instance CI for this service instance.

The CI lists for empty service instances, that do not contain any CIs contain only one CI: For the service instance itself.

## Procedure

1.  Navigate to **All** &gt; **CSDM** &gt; **Manage Technology Management Services** &gt; **Service Instance**.

2.  Navigate to **Application Services** &gt; **View:csdm\_view** &gt; **View** &gt; **Default view**.

    \[Omitted image "app-service-change-view.png"\] Alt text: Change service instance to default view

3.  Click the name of the service instance for which you want to view the list of CIs.

    The discovery state of the selected service must be **Done**.

4.  Click **List CIs** under Related Links.

    \[Omitted image "application-service-list-cis.png"\] Alt text: List CIs link under Related Links

5.  View the complete list of CIs that are part of the selected service instance.

6.  Click the back button on your browser to return to the Mapped Application Service page when you have finished reviewing the list of CIs.

7.  Select **View map** to navigate to the service map.


**Parent Topic:**[Service instance analysis and maintenance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/c_SvcPlanningAndAnalysisUsingMaps.md)

