---
title: Data model for Deal Registration Management
description: Learn about the tables in the Deal Registration data model, which track the deals that channel partners submit and the line items linked to each deal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/data-model-for-deal-registration-management.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Configure Deal Registration, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Data model for Deal Registration Management

Learn about the tables in the Deal Registration data model, which track the deals that channel partners submit and the line items linked to each deal.

## Deal Registration data model overview

Add data in the deal registration tables to maintain and track partner-submitted deals and the line items linked to each deal registration. Deal types and their association to partner programs control which deals a partner can register.

|Table|Name|
|-----|----|
|Deal Registration|sn\_prm\_dr\_deal\_registration|
|Deal Registration Line Item|sn\_prm\_dr\_deal\_registration\_line\_item|
|Deal Registration Type|sn\_prm\_dr\_deal\_registration\_type|
|Program Deal Registration Type Relationship|sn\_prm\_dr\_program\_deal\_registration\_type\_relationship|
|Deal Registration Task|sn\_prm\_dr\_deal\_registration\_task|

|Task|Role|Description|
|----|----|-----------|
|[Configure Deal Registration table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-table.md)|Deal registration writer \(sn\_prm\_dr.deal\_reg\_writer\)|Configure the Deal Registration table to track a deal's life cycle through states.|
|[Configure Deal Registration Line table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-line-table.md)|Deal registration writer \(sn\_prm\_dr.deal\_reg\_writer\)|Configure the Deal Registration Line Item table to manage product-level details for a single deal. Each line references a product offering \(sn\_prd\_prm\_product\_offering\).|
|[Configure Deal Registration Type table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-type-table.md)|Deal registration admin \(sn\_prm\_dr.deal\_reg\_admin\)|Configure the Deal Registration Type table to define the kinds of deals that partners can register.|
|[Configure Partner Program Deal Type Relationship table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-deal-type-relationship-table.md)|Deal registration admin \(sn\_prm\_dr.deal\_reg\_admin\)|Configure the Program Deal Registration Type Relationship table to ensure that deal types are associated with the appropriate partner programs.|
|[Configure Deal Registration Approval Rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/deal-registration-approvals-overview.md)|Deal registration admin \(sn\_prm\_dr.deal\_reg\_admin\)|Use the [Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-advanced-approval-for-sales.md) to define approval rules, approval conditions, and approver sequences for deal registrations.|

**Parent Topic:**[Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)

**Related topics**  


[Data model for Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-partner-relationship-management.md)

[Roles and components of Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-deal-registration-management.md)

