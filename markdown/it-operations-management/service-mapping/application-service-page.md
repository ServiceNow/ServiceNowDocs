---
title: Application service page
description: The application service page enables you to review and update a mapped application service, and to request or review information from its owner.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/application-service-page.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: reference
last_updated: "2026-10-23"
reading_time_minutes: 3
keywords: [application service page, Questionnaire]
breadcrumb: [Service Mapping reference, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Application service page

The application service page enables you to review and update a mapped application service, and to request or review information from its owner.

## Basic info

|Field|Description|
|-----|-----------|
|Name|Name of the application service.|
|Owner|User who owns the application service and reviews its map.|
|Process status|Stage of the application service in the mapping process: Data Gathering, Finished Questionnaire, In Progress, In Review, Rejected, or Approved.|

## Entry points

The Entry points list shows the entry points of the application service. Select **Add Entry Point** to add one.

## Related data

|Tab|Description|
|---|-----------|
|Additional Info|Additional details about the application service, such as its criticality, status, and group membership.|
|Questionnaire|Planned custom entry points and components of the application service, entered by the owner in response to a request for data. For the procedure to provide this information, see [Provide entry points](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/provide-entry-point-info-owner.md).|
|Reject Messages|Comments that the owner adds when rejecting the service map. For the procedure to implement the requested changes, see [Fine-tune service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-implement-business-service-maps.md).|
|Worknotes|Work notes about the application service, shown only for services that aren't calculated.|

## Additional Info tab

|Field|Description|
|-----|-----------|
|Business criticality|Importance of the application service to the business: 1 - most critical, 2 - somewhat critical, 3 - less critical, or 4 - not critical.|
|Operational status|Operating status of the application service: Operational, Non-Operational, Repair in Progress, DR Standby, Ready, Retired, Pipeline, or Catalog.|
|Comments|Free-text notes about the application service.|
|Traffic based discovery|Option for using traffic-based discovery for the application service. For the procedure to enable it, see [Enable traffic-based discovery for a service instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/enable-traffic-based-discovery-business-service.md).|

The Application Service Group Members list shows the application service groups that the application service belongs to. Every application service also belongs to the All group.

## Actions menu

|Command|Description|Process status afterward|
|-------|-----------|------------------------|
|Request For Data|Opens the Request for data window, where you ask the owner for entry point information. For the procedure to request the information, see [Request entry point information for service mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/request-info-entry-points.md).|Data Gathering|
|Send For Review|Sends the application service map to the owner for review. For the procedure to send a map for review, see [Send service maps for review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/send-business-service-for-review.md).|In Review|
|Submit Questionnaire|Submits the owner's answers to the request for data and closes the data request task.|In Progress|
|Reject Service Map|Rejects the service map with a comment from the owner. For the procedure to review a map, see [Review service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-service-map.md).|Rejected|
|Approve Service Map|Approves the application service map.|Approved|

Users with the service\_mapping\_admin role see all five commands. Users with the sm\_app\_owner role see only Submit Questionnaire, Approve Service Map, and Reject Service Map. Commands that don't apply to the current Process status are disabled.

## Page buttons

|Button|Description|
|------|-----------|
|Delete Service|Deletes the application service, with its planned custom entry points, components, and group memberships, after you confirm in the Remove application service window.|
|Update|Saves the changes that you made to the application service.|
|View Map|Opens the map of the application service.|

**Parent Topic:**[Service Mapping reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-reference.md)

