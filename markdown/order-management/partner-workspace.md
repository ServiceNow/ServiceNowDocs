---
title: CRM Workspace
description: Partner admins, agents, and managers can manage partner programs and partnerships on the CRM Workspace to triage cases and requests from users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/partner-workspace.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# CRM Workspace

Partner admins, agents, and managers can manage partner programs and partnerships on the CRM Workspace to triage cases and requests from users.

## Workspace capabilities

Use the CRM Workspace to give Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\), Enterprise Partner Manager \(sn\_prm.enterprise\_partner\_rel\_manager\), and Enterprise Partner agent \(sn\_prm.enterprise\_partner\_agent\) access to the tools they need. These tools help address customer questions and resolve customer queries.

You can perform the following actions using the CRM Workspace.

|Task|Description|
|----|-----------|
|[Create Channel Partner record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-channel-partner-record.md)|Create and track channel partner records on workspace to manage and store all information related to the channel partners.|
|[View Channel Partner information on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-channel-partner-information-on-partner-workspace.md)|View all the details, cases, and other entities associated with a channel partner.|
|[Create Partner Programs on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partner-programs-on-workspace.md)|Create partner programs on the workspace to define the structured initiatives that channel partners can join.|
|[Create Partnerships on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partnerships-on-workspace.md)|Establish a relationship between channel partners and partner programs on the workspace.|
|[Register Partner Staff on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/register-partner-staff-on-workspace.md)|Register a new partner member or transfer existing staff within a partner organization.|
|[Create cases for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-cases-for-channel-partners.md)|Create customer service cases for channel partners to manage customer queries and offer resolution.|

## Roles for each task

|Task|Role required|
|----|-------------|
|[Create Channel Partner record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-channel-partner-record.md)|Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\)|
|[View Channel Partner information on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-channel-partner-information-on-partner-workspace.md)|Enterprise Partner Manager \(sn\_prm.enterprise\_partner\_rel\_manager\) or Enterprise Partner agent \(sn\_prm.enterprise\_partner\_agent\)|
|[Create Partner Programs on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partner-programs-on-workspace.md)|Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\)|
|[Create Partnerships on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partnerships-on-workspace.md)|Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\)|
|[Register Partner Staff on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/register-partner-staff-on-workspace.md)|Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\). The Enterprise Partner Manager \(sn\_prm.enterprise\_partner\_rel\_manager\) of the channel partner can also register partner staff.|
|[Create cases for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-cases-for-channel-partners.md)|Enterprise Partner Manager \(sn\_prm.enterprise\_partner\_rel\_manager\) or Enterprise Partner agent \(sn\_prm.enterprise\_partner\_agent\)|

## Lists in the workspace

In the list view, the Partner Relationship Management group contains these lists:

-   Channel Partners
-   Partnerships
-   Partner Programs
-   Program Segments
-   Cases
-   Criteria

For deal registrations, the workspace also provides Deal Registration lists and Deal Registration Tasks lists. Deal Registration lists include All, Draft, Submitted, Assigned to me, Pending approval, Approved, Closed, and Deal Registration Types. Deal Registration Tasks lists include All and My Deal Registration Tasks.

## Channel partner record

When you open a channel partner record in the workspace, the record has the following tabs: Details, Partner Overview, Members, Cases, Partnerships, Child Channel Partners, Sold Products, Install Base Items, and Deal Registrations. The **More** menu has the Opportunities, Quotes, Customer Orders, Partner Criteria, and Orders tabs. Use **Register Partner Staff** on the record to add or transfer partner staff.

-   **[Configure Channel Partner table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-channel-partner-table.md)**  
With the Partner Relationship Management application, you can use the channel partner \[sn\_prm\_channel\_partner\] table to manage and store information related to channel partners.
-   **[Configure Partner Program table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-table.md)**  
Configure the Partner Program \[sn\_prm\_partner\_program\] table in the Partner Relationship Management application to manage structured initiatives for channel partners.
-   **[Configure Partner Program Relationship table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-relationship-table.md)**  
With the Partner Relationship Management application, you can establish a relationship between channel partners and partner programs.
-   **[Configure Program Segment Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-mapping.md)**  
Establish a mapping between a program and a segment on the program segment mapping \(sn\_prm\_program\_segment\_mapping\) table to determine which segment belongs to which partner program.
-   **[Configure Program Segment Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-criteria.md)**  
Create records in the program segment criteria \(sn\_prm\_program\_segment\_criteria\) table based on different records on the entity criteria \(sn\_req\_criteria\_customer\_condition\) table and segments.
-   **[Configure Program Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-criteria.md)**  
Establish a mapping between the partner program \(sn\_prm\_partner\_program\_relationship\) table and the entity criteria \(sn\_req\_criteria\_customer\_condition\) table.
-   **[Create Channel Partner record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-channel-partner-record.md)**  
Create and track channel partner records on the partner workspace to manage and store all information related to the channel partners.
-   **[Create Partner Programs on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partner-programs-on-workspace.md)**  
Enable channel partners to participate in structured initiatives designed to drive revenue, enhance market reach, and build customer relationships by creating partner programs on the workspace.
-   **[Create Partnerships on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partnerships-on-workspace.md)**  
With the Partner Relationship Management application, you can establish a relationship between channel partners and partner programs on the workspace.
-   **[Create cases for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-cases-for-channel-partners.md)**  
Create customer service cases for channel partners to manage customer queries and offer resolution.

**Parent Topic:**[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

**Related topics**  


[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

