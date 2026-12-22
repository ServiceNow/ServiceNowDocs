---
title: Service instance analysis and maintenance using classic Service Mapping
description: Service Mapping creates maps to help you see the architecture and organization of service instances. These maps are useful for planning change or migration, as well as analyzing the continuity and availability of services.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/c\_SvcPlanningAndAnalysisUsingMaps.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Service instance analysis and maintenance using classic Service Mapping

Service Mapping creates maps to help you see the architecture and organization of service instances. These maps are useful for planning change or migration, as well as analyzing the continuity and availability of services.

The maps are useful in the following cases:

-   **Planning the migration of an entire service instance or its segments**

    Use the map to see which configuration items \(CIs\) need relocating or which CIs become redundant.

-   **Planning the upgrade or replacement of a CI**

    Check the map to see what other CIs are affected when the CI is non-operational during maintenance. You can assess and plan the downtime or make provisions to avoid the downtime.

    Because the same CI may be used for multiple service instances, check the CI using the Dependency Views application. With this application, you can see all service instances that a CI belongs to.

-   **Analyzing a service instance for high availability and continuity**

    Use the map to identify CIs crucial for the service performance. Decide if you want to fortify these CIs by creating clusters.

-   **Troubleshooting service instances**

    Use the map to understand the impact of an issue and determine which CI is causing the problem.


-   **[Service maps in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_UndestandMaps.md)**  
Maps offer you a visualization of data on configuration items \(CIs\) comprising service instances, and relations and connections between these CIs.
-   **[View CI attributes in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_ViewCIDetails.md)**  
A service map displays attributes for each configuration item \(CI\) that is part of the service instance, as well as for the service instance itself. The attributes come from the CMDB.
-   **[View CI connection attributes in Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-connector-properties.md)**  
You can view attributes of connections between configuration items \(CIs\) in service maps in classic Service Mapping.
-   **[View service instance change history in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_ViewCIChanges.md)**  
You can view the changes made to a service instance as a whole and to the individual configuration items \(CIs\) comprising the service. Change history is useful for maintenance, planning, or troubleshooting procedures.
-   **[Compare service instance versions in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_CompareBS.md)**  
You can see a summary of service instance changes at a glance by comparing two versions of a service instance. This feature is useful for checking the service instance status before and after a certain change or problem.
-   **[View dependent service instances in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-linked-services.md)**  
Check which service instances depend on a service instance and open maps for dependent service instances.
-   **[View contained service instances in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-contained-services.md)**  
A contained service instance is a reference included into another, dependent service instance. You can open the contained service map directly from within the dependent service map.
-   **[Check CI dependencies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_CheckWhatBusinessServicesCIPartOf.md)**  
You can see if a particular configuration item \(CI\) is part of other service instances and check if it depends on other CIs.
-   **[View the network or storage path in classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_CheckNtwrkStrgPath.md)**  
You can drill down to see objects behind a connection on a map for troubleshooting service performance or maintaining your network. This feature is not available for manually created services or for services on instances using Edge Encryption.
-   **[View CIs in a service instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/view-ci-list.md)**  
View a complete list of CIs that make up a service instance, including CIs not shown on the service map: tracked configuration files, endpoints, processes, and network devices.
-   **[Convert service maps into PDFs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/convert-service-into-pdf.md)**  
You may want to create a PDF for a map to share information about the service content with other people. PDFs are especially useful during the review and approve process for service instances discovered by Service Mapping.
-   **[Modify view for a service map](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/modify-map-view.md)**  
Customize a map view to display relevant information and increase clarity.

**Parent Topic:**[Service instance mapping using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_DefineMapBusinessServices.md)

**Related topics**  


[Map multiple service instances suggested by classic Service Mapping]()

[Map service instances using tags with classic Service Mapping]()

[Map multiple service instances from a CSV file using classic Service Mapping]()

[Map a single service instance using classic Service Mapping]()

[Fix service instance errors in bulk]()

[Fix errors in individual service maps]()

[Review and approval of service maps]()

[Fine-tune service instances]()

[Service instance completion]()

