---
title: Service instance mapping using classic Service Mapping
description: You can perform initial mapping of multiple or single service instances in your organization using a method that best suits you.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/c\_DefineMapBusinessServices.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Service instance mapping using classic Service Mapping

You can perform initial mapping of multiple or single service instances in your organization using a method that best suits you.

You can map service instances after you complete the Service Mapping setup.

\[Omitted image "SMMapFlowDiscoverBulk.png"\] Alt text: Initial mapping of business services as part of the Service Mapping workflow

A typical organization has hundreds of service instances. Mapping each of them individually can be time and effort consuming. With Service Mapping, you can map most IT services in bulk. Mapping multiple service instances at once is very effective, but is not precise. You may need to individually map service instances omitted during bulk mapping.

A discovery method depends on how you have been managing your service instances prior to mapping them and what information about them you gathered:

-   [Map multiple service instances suggested by classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-business-services-in-bulk.md)

    Service Mapping uses load balancers on your network to identify possible service instances \(candidates\). You can map all or selected candidate in bulk, creating multiple service instances in a single operation. This method suits your organization if you do not have much information about service instances.

-   [Map service instances using tags with classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-service-tag.md)

    If your organization uses tags for asset management, you can use these tags to map service instances. Unlike other mapping methods, tag-based mapping does not require configuring credentials or providing users with elevated rights. You can effectively use tags to map multiple service instances.

-   [Map multiple service instances from a CSV file using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/import-business-services-csv.md)

    This method suits you if your organization has performed cross-organization mapping and analysis and collected some information about planned service instances. If so, you can organize the collected information in a specific order and save it as a CSV file. Service Mapping extracts information from this file and creates potential service instances referred to as service candidates.

-   [Map a single service instance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_DefineNewBusinessService.md)

    You can map individual, single service instances one by one by defining attributes for each service instance. Use this mapping method for service instances Service Mapping cannot discover during bulk mapping. You must know or plan to find out service instance attributes necessary for mapping.


-   **[Map multiple service instances suggested by classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-business-services-in-bulk.md)**  
You can map multiple service instances identified and suggested by Service Mapping in a single operation. This method suits your organization if you do not have much information about service instances.
-   **[Map service instances using tags with classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-service-tag.md)**  
Use tags that help categorize and organize configuration items \(CIs\) in your organization to map service instances. Tag-based mapping doesn't require configuring credentials or providing users with elevated rights.
-   **[Map multiple service instances from a CSV file using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/import-business-services-csv.md)**  
This method suits you if your organization has performed cross-organization mapping and analysis and collected some information about planned service instances. If so, you can organize the collected information in a specific order and save it as a CSV file. Service Mapping extracts information from this file and creates potential service instances referred to as service candidates.
-   **[Map a single service instance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_DefineNewBusinessService.md)**  
In addition to mapping service instances in bulk, you can map individual, single service instances by defining attributes for each service instance. Use this mapping method if you already know or are planning to find out service instance details. You must have Service Mapping enabled to map or review service instances.
-   **[Fix service instance errors in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-bus-serv-errors-by-category.md)**  
Service Mapping classifies errors by their root cause, for example, missing credentials or task timeout. For a fast and efficient process, fix errors belonging to the same category in bulk.
-   **[Fix errors in individual service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-or-ignore-errors-business-service-map.md)**  
You can address discovery issues in each service map individually.
-   **[Review and approval of service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/business-service-approval.md)**  
After the Service Mapping administrator maps IT services and fixes errors in them, the administrator and the owner collaborate to review and approve the service maps. The review and approval process is available only for discovered and manually created service instances.
-   **[Fine-tune service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-implement-business-service-maps.md)**  
As an administrator, you tweak and fine-tune maps based on comments from the service instance owner.
-   **[Service instance completion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/advanced-business-service-definitions.md)**  
After a service instance is reviewed and approved, you can define attributes that enhance its discovery, reflect its importance, and control access to it.
-   **[Service instance analysis and maintenance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_SvcPlanningAndAnalysisUsingMaps.md)**  
Service Mapping creates maps to help you see the architecture and organization of service instances. These maps are useful for planning change or migration, as well as analyzing the continuity and availability of services.

**Parent Topic:**[Using Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/using-service-mapping.md)

