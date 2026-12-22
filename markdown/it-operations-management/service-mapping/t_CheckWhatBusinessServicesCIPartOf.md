---
title: Check CI dependencies
description: You can see if a particular configuration item \(CI\) is part of other service instances and check if it depends on other CIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/t\_CheckWhatBusinessServicesCIPartOf.html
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

# Check CI dependencies

You can see if a particular configuration item \(CI\) is part of other service instances and check if it depends on other CIs.

## Before you begin

Role required: admin, app\_service\_admin, app\_service\_user

## About this task

While Service Mapping shows position of a CI in a particular service instance, your organization may also use the same CI in other service instances. If you are planning to perform changes to this CI, make sure that the changes do not affect other service instances.

## Procedure

1.  In the map, right-click the relevant CI and select **Open dependency views**.

    The Dependency Views page opens in the new tab showing the selected CI in the center.

2.  Click **Details**.

    \[Omitted image "DependencyViewDetailsbutton.png"\] Alt text: The Details button on the Dependency Views page.

3.  Click the **Related Services** tab.

    The list of links to service instances containing this CI appear on the **Related Services** tab.

4.  To view the map of another service instance containing this CI, click the relevant link.


**Parent Topic:**[Service instance analysis and maintenance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/c_SvcPlanningAndAnalysisUsingMaps.md)

**Related topics**  


[Service instances \(Application services\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/application-services.md)

[Service maps in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/c_UndestandMaps.md)

[Dependency Views](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_BusinesssServiceManagementMaps.md)

