---
title: Configuring Partner Relationship Management
description: Set up Partner Relationship Management by installing it and completing the configuration tasks that enable enterprises and channel partners to manage the complete partner sales life cycle.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-prm.html
release: brazil
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 3
keywords: [configure]
breadcrumb: [Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring Partner Relationship Management

Set up Partner Relationship Management by installing it and completing the configuration tasks that enable enterprises and channel partners to manage the complete partner sales life cycle.

## Before you begin

Confirm the following before starting the setup:

-   The application and all associated ServiceNow Store applications have valid entitlements.
-   Business Location \(sn\_bus\_loc\) and its dependent applications are available for installation. They are installed with Partner Relationship Management \(sn\_prm\).
-   You have reviewed the Partner Relationship Management listing in the ServiceNow Store for information on dependencies and release compatibility.

## Configuration sequence

Complete the following tasks in order using the Application Manager to set up Partner Relationship Management:

1.  [Install Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-partner-relationship-management.md)—Install Partner Relationship Management \(sn\_prm\). The sales applications are optional. Install them only if you need sales functionality.

    **Note:** Installing Partner Relationship Management also installs Business Location \(sn\_bus\_loc\). Installing Quote Management, Order Management, or Opportunity Management for Channel Partners also installs Sales Common for Channel Partners and the Business Location sales applications. Dependent plugins and applications are listed in the Review Installation Details dialog box. Install any of the plugins that require installation before proceeding.

2.  [Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md)[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)—Set up partner programs, segments, and role-based access so channel partners can access the Partner portal and enterprise teams can use the CRM Workspace.

3.  [Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)—Set up the deal registration workflow, approval rules, and conflict-resolution logic so channel partners can register deals directly from the Partner portal.

4.  \(Optional\) [Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md)—Set up partner segments \(for example, Silver, Gold, Platinum\) to organize channel partners by tier and apply accurate pricing, discounts, and enablement resources.


-   **[Install Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-partner-relationship-management.md)**  
Install Partner Relationship Management \(sn\_prm\) to enable enterprises and channel partners to manage the complete partner sales life cycle, from deal registration through order fulfillment.
-   **[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)**  
The Partner Relationship Management application uses roles to manage access, identify users, and establish relationships between enterprises and channel partners.
-   **[Data model for Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-partner-relationship-management.md)**  
The Partner Relationship Management data model organizes tables for channel partners, partner programs, deal registrations, and segments, and defines how those tables relate to each other.
-   **[Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md)**  
ServiceNow® Store Segment Management is a Store application that lets you group entities into segments and track their progression toward the next tier.
-   **[Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)**  
Setup Deal Registration by installing it and completing the configuration tasks that enable channel partners to register deals and your teams to review and approve them.
-   **[Sales applications for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-sales-applications.md)**  
Install the optional sales applications to manage quotes, orders, and opportunities for your channel partners and Partner Relationship Management.

**Parent Topic:**[Configuring Sales Customer Relationship Management applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configuring.md)

**Related topics**  


[Install Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-partner-relationship-management.md)

[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)

[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

