---
title: Configuring Segment Management
description: ServiceNow Store Segment Management is a Store application that lets you group entities into segments and track their progression toward the next tier.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-segment-management.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring Segment Management

ServiceNow® Store Segment Management is a Store application that lets you group entities into segments and track their progression toward the next tier.

sn\_seg The Segment Management application \(sn\_seg\) provides a general framework to create and manage segments and segmentation across various domains. Admins and users with various roles must perform the following configuration tasks to set up the Segment Management application.

|Task|Description|Role|
|----|-----------|----|
|[Install Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-segment-management.md)|Install the Segment Management application \(sn\_seg\) from ServiceNow® Store.|admin|
|[Data model for Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-segment-management.md)|Add records in the segment \[sn\_seg\_segment\] table to create segments for the entities that you want to group. Enter a name and select **Active** so that the segment is available for selection. The segment number is generated automatically.|sn\_seg.segment\_mgmt\_writer or sn\_seg.segment\_mgmt\_admin|
|[Roles and components of Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-segment-management.md)|Assign functional roles to users to maintain and configure segment data. Available roles are sn\_seg.segment\_mgmt\_admin, sn\_seg.segment\_mgmt\_writer, and sn\_seg.segment\_mgmt\_data\_viewer. Each role includes the access of the role that follows it.|admin|

-   **[Install Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-segment-management.md)**  
Install the Segment Management plugin \(sn\_seg\), along with demo data and installations for ServiceNow® Store applications and plugins.
-   **[Roles and components of Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-segment-management.md)**  
The Segment Management application uses roles to provide access to information, identify internal and external users, maintain data security, and establish different types of relationships between segments and partners.

**Parent Topic:**[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

**Related topics**  


[Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md)

[Install Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-segment-management.md)

