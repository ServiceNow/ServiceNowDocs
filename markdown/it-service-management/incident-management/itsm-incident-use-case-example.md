---
title: Incident Management use case
description: Incident Management helps restore normal service operation while minimizing impact to your business and maintaining the quality of your data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-management/itsm-incident-use-case-example.html
release: brazil
product: Incident Management
classification: incident-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Applying CSDM guidelines to Incident Management, Configuring Incident Management, Incident Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Incident Management use case

Incident Management helps restore normal service operation while minimizing impact to your business and maintaining the quality of your data.

## Incident Management scenario

Use Incident Management to create an incident that captures information about the asset-related configuration items \(CIs\). An incident keeps a record of the updated, repaired, swapped, or retired CIs.

By keeping track of the assets, you can tell where the assets are located, how they are used, and when changes were made to them. This information helps you systematically monitor and manage the assets in your company.

A primary CI is associated with an incident. Use a dependency view to identify other CIs that are affected by the incident. Associate the affected CIs with an incident record to find out how the incident affects other dependent CIs.

Following the CSDM framework provides value to Incident Management in the following ways:

-   Incident Management shows the impact of incidents on services and service offerings.
-   Incident Management dynamically routes incidents.
-   Incident Management identifies all affected services.

## Results of the use case

The CSDM framework provides context for incidents—both the CIs involved in the incident and the services that it affects.

Use the Incident form to see the impact of an incident and restore affected services. Complete the following steps:

1.  Populate the Impacted Services related list \[task\_cmdb\_ci\_service\] with the services and service offerings that are related to the populated CI.
2.  \(Optional\) Use the **Service** and **Service Offering** attributes to help narrow the list of available CIs.

    **Note:** Narrowing the list of available CIs is not a feature of the base system. To narrow the list, you need to configure the Incident form.

3.  Populate the **Configuration item** attribute \[configuration\_item\] with the CI or the affected service. You can then use the CI to identify details for incident routing. For example, you can use the CI data like Support Group and provide information about the service impact by using dependency relationships.
4.  \(Optional\) Add the Affected CI related list \[task\_ci\] to identify the CIs that might have caused the incident. You can populate this list in two ways:

    -   Select CIs manually using the search field in the related list.
    -   Select an application service in the **Configuration item** field. Dependent CIs from the service dependency map automatically appear in the Impacted Services related list.
    **Note:** The auto population of CI depends on the completeness of your CSDM service model and CI relationship data.


\[Omitted image "incident-form-use-case.png"\] Alt text: Incident form showing fields and related list

**Parent Topic:**[Applying CSDM guidelines to Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-management/itsm-incident-use-case-product-view.md)

