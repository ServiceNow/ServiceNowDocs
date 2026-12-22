---
title: Configuring the Business Portal
description: Enable B2B customers to self-serve key processes such as order creation, order case management, invoice management, request for quote \(RFQ\) creation by configuring the Business Portal \(sn\_b2b\_portal\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-management-configure-business-portal.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 3
breadcrumb: [Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring the Business Portal

Enable B2B customers to self-serve key processes such as order creation, order case management, invoice management, request for quote \(RFQ\) creation by configuring the Business Portal \(sn\_b2b\_portal\).

## Configuration overview

1.  Install the following applications and features in the specified order using the Application Manager to set up the Business Portal:

    1.  Product Catalog Management Portal: sn\_prd\_pm\_portal
    2.  Customer Service Portal: sn\_csm\_portal

        **Note:** The Business Portal application \(sn\_b2b\_portal\) is automatically installed when you install the Customer Service Portal.

    3.  UI Components for Customer Portals: sn\_ciwf\_ui\_cmpnt
    4.  Sales Cart plugin: sn\_sales\_cart
    5.  Customer Request for Quote plugin: sn\_cust\_rfq
2.  [Enable the Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-management-enable-business-portal.md)

    Enable the Business Portal \(sn\_b2b\_portal\) so customers can browse products and create orders.

3.  [Product catalog visibility on the Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/catalog-visibility-business-portal.md)

    By default, the Product catalog menu item is displayed only to users who have the sn\_customerservice.customer role and are associated with a company. Through Data Model for Order Management, these users also get the sn\_prd\_pm.external\_product\_viewer role, which the Product catalog page requires. After setting up your product catalog and pricing, use the CustomerPortalCatalogAccessUtil script include to change who sees the menu item.

4.  [Configuring Sales Cart for Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-sales-cart.md)

    Provide easy order creation and checkout processes to your customers through the Sales Cart application. Sales Cart also provides REST APIs for integrating with external order management systems.

5.  \(Optional\) [Install Customer Request for Quote](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-rfq-plugin.md)

    Enable B2B customers to request for quotes \(RFQ\) from the Business Portal. Installing this application also installs the Request for Quote module in the CRM Workspace, which enables sales agents to generate quotes from the RFQs.

6.  \(Optional\) [Install apps for self-service order and invoice case management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/activating-self-service-order-case-management-business-portal.md)

    Install the applications or features that provide the self-service options that you want to offer customers for managing order and invoice cases on the Business Portal.

7.  [Enable Contracts and Entitlements on the Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-contracts-entitlements-business-portal.md)

    Enable Contracts and Entitlements so customers can view their contracts and entitlements on the Business Portal.


## Enable AI-powered workflows on the Business Portal

-   [Configuring the Manage Order Operations application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-manage-order-operations.md)

    Enable B2B customers to submit order cases using from the Business Portal using chat and voice options.

-   [Configuring the Manage Invoice Operations application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-manage-invoice-operations.md)

    Enable B2B customers to submit invoice cases using from the Business Portal using chat and voice options. Billing specialists and agents can use the invoice dispute assist agentic workflow from the CRM Workspace to resolve invoice cases.


**Related topics**  


[Using Business Portal for self-service workflows in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-business-portal.md)

[Business Portal reference for Sales Customer Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-business-portal-reference.md)

