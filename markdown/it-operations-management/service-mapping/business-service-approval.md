---
title: Review and approval of service maps
description: After the Service Mapping administrator maps IT services and fixes errors in them, the administrator and the owner collaborate to review and approve the service maps. The review and approval process is available only for discovered and manually created service instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/business-service-approval.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Review and approval of service maps

After the Service Mapping administrator maps IT services and fixes errors in them, the administrator and the owner collaborate to review and approve the service maps. The review and approval process is available only for discovered and manually created service instances.

You must have Service Mapping enabled to map or review service instances.

Users who perform review and approval have the roles of a Service Mapping administrator and an Service Mapping administrator is responsible for mapping, fixing, and maintaining service instances. The service instance owner checks that the service instance maps are complete and all major components comprising it are correctly represented. If necessary, the owner leaves comments, referred to as reject messages, on service instance maps for the Service Mapping administrator to implement.

The review and approval process is performed in the following stages:

1.  After the initial mapping of service instances, the administrator fixes errors and sends individual service instances for review. The system creates a service process task assigned to the service instance owner and sends an email notification about it.If the owner has no email address, no notification is sent, but the owner can still open the task from the list of tasks assigned to them.
2.  The service instance owner checks that the service instance maps are complete and all major components comprising it are correctly represented. If necessary, the owner leaves comments, referred to as reject messages, on service instance maps for the Service Mapping administrator to implement. The service process task assigned to the owner closes. The system sends an email notification to the administrator that the owner posted comments.
3.  The administrator receives the email notification, views owner requests and implements them.
4.  The administrator resends the service instance maps for review. The system again creates a service process task assigned to the service instance owner and sends an email notification about it.
5.  If the revised service instance maps are satisfactory, the service instance owner approves them. If not, the owner requests further fixes, which the administrator must address.

To see documentation for a review phase, click the relevant box in the diagram.

![Approval flow for individual service instances](../image/ApproveBSFlow.png)

The process of service instance review may take some time as it requires making changes and repeatedly running the mapping process on the service instance. Typically, it takes several iterations to arrive at the desired result.

Once the owner approves a service instance, the service instance status changes to Approved and it appears in the list of completed service instances on the **Home** page.

-   **[Send service maps for review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/send-business-service-for-review.md)**  
After you map a service instance, send it to the service instance owner for review to make sure that the map is accurate.
-   **[Review service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-service-map.md)**  
As the service instance owner for the service map, you receive an email notification that the service map is assigned to you for review. Review mapping results for correctness and either provide your feedback or approve the service map. The review and approval process is available only for discovered and manually created service instances.

**Parent Topic:**[Service instance mapping using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_DefineMapBusinessServices.md)

**Related topics**  


[Map multiple service instances suggested by classic Service Mapping]()

[Map service instances using tags with classic Service Mapping]()

[Map multiple service instances from a CSV file using classic Service Mapping]()

[Map a single service instance using classic Service Mapping]()

[Fix service instance errors in bulk]()

[Fix errors in individual service maps]()

[Fine-tune service instances]()

[Service instance completion]()

[Service instance analysis and maintenance using classic Service Mapping]()

