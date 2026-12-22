---
title: Configure Deal Registration
description: Setup Deal Registration by installing it and completing the configuration tasks that enable channel partners to register deals and your teams to review and approve them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-deal-registration.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Deal Registration

Setup Deal Registration by installing it and completing the configuration tasks that enable channel partners to register deals and your teams to review and approve them.

## Before you begin

Confirm the following before starting the setup:

-   The application and all associated ServiceNow Store applications have valid entitlements.
-   You have reviewed the Deal Registration \(sn\_prm\_dr\) listing in the ServiceNow Store for information on dependencies and release compatibility.

## Configuration sequence

Complete the following tasks to set up Deal Registration:

1.  [Install Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-deal-registration-management.md) — Install the Deal Registration application \(sn\_prm\_dr\) from the ServiceNow Store.

2.  [Roles and components of Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-deal-registration-management.md) — Review the roles that provide access to Deal Registration, and assign them to internal and partner users.

3.  [Data model for Deal Registration Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-deal-registration-management.md) — Set up deal registration types and associate them with partner programs so that partners can register the right deals. The Deal registration admin role \(sn\_prm\_dr.deal\_reg\_admin\) can create records in these tables.

4.  Using the Deal registration admin role \(sn\_prm\_dr.deal\_reg\_admin\), open **Deal Registration &gt; Properties**. Set the default number of days for the exclusivity expiry date and review the fields shown in the deal activity stream. The exclusivity expiry date sets how long a deal is protected for the partner that registered it. The default protection period is 6 to 8 months.

5.  Set up approvals — Deal registration approvals use the advanced approval framework. An administrator completes the following tasks to define who approves deals:

    -   [Create an approval configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-configuration.md)
    -   [Create conditions that trigger approval workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-approval-trigger-conditions.md)
    -   [Create approval rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-rules.md)
    -   [Create approval chains](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-chain.md)
    **Note:** Approvers must be explicitly assigned the Deal registration approver role \(sn\_prm\_dr.deal\_reg\_approver\) to access approval requests.

6.  \(Optional\) Review the Deal Registration State Update email notification. It is sent to the channel partner manager, the external partner manager, and the person who submitted the deal whenever the state of a deal changes.


-   **[Install Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-deal-registration-management.md)**  
Install the plugin \(sn\_prm\_dr\), along with the demo data and installations that are related to ServiceNow® Store applications and plugins.
-   **[Data model for Deal Registration Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-deal-registration-management.md)**  
Learn about the tables in the Deal Registration data model, which track the deals that channel partners submit and the line items linked to each deal.
-   **[Configure Deal Registration table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-table.md)**  
Configure the deal registration \(sn\_prm\_dr\_deal\_registration\) table to track a deal registration's life cycle through states and workflow stages.
-   **[Configure Deal Registration Type table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-type-table.md)**  
Configure the deal registration type \(sn\_prm\_dr\_deal\_registration\_type\) table to specify the role or involvement of a channel partner in a deal registration.

**Parent Topic:**[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

**Related topics**  


[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

