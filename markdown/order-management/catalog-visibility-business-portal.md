---
title: Product catalog visibility on the Business Portal
description: Only authorized customers can view the product catalog on the Business Portal by default. After setting up your product catalog and pricing, use the CustomerPortalCatalogAccessUtil script include to extend catalog visibility to additional users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/catalog-visibility-business-portal.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 2
breadcrumb: [Business Portal, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Product catalog visibility on the Business Portal

Only authorized customers can view the product catalog on the Business Portal by default. After setting up your product catalog and pricing, use the CustomerPortalCatalogAccessUtil script include to extend catalog visibility to additional users.

On the Business Portal, the Product catalog menu item shows only to users who meet all of the following conditions:

-   The user is logged in.
-   The user has the sn\_customerservice.customer role.
-   The user is associated with a company.
-   The user doesn't have the sn\_customerservice.customer\_admin, sn\_customerservice.partner, or sn\_customerservice.partner\_admin role.

The canShowCatalogMenuItem method of the CustomerPortalCatalogAccessUtil script include checks these conditions. The script include belongs to the Product Catalog Management Portal \(sn\_prd\_pm\_portal\) application.

The menu rule controls only whether the menu item shows. It isn't an access control. To open the Product catalog page, users need the External product viewer \[sn\_prd\_pm.external\_product\_viewer\] role. The Data Model for Order Management application grants the role through the sn\_customerservice.customer, sn\_customerservice.consumer, and sn\_customerservice.unified\_consumer roles.

If customer contacts see the Product catalog menu item but get the `Sorry, the page you requested was not found.` message when they select it, they don't have the sn\_prd\_pm.external\_product\_viewer role. Earlier versions of Data Model for Order Management don't grant this role. Make sure that these users have the role, for example by upgrading Data Model for Order Management or by assigning the role to them.

To change who sees the Product catalog menu item, override the canShowCatalogMenuItem method of the CustomerPortalCatalogAccessUtil script include in your own application scope. You can find the script include in **All** &gt; **System Definition** &gt; **Script Includes**. Users that you add also need the sn\_prd\_pm.external\_product\_viewer role to open the Product catalog page.

You must also set up your product catalog and configure pricing to help ensure that the correct products and prices are available to customers on the portal. For more information, see [Configuring product offerings and catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md) and [Configuring product pricing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-pricing.md).

The Business Portal shows catalogs and categories in the display order that the catalog admin configures. Catalogs and categories without a configured order continue to display alphabetically.

**Related topics**  


[Customer self-service for Sales Customer Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-self-service-business-portal.md)

[Using Business Portal for self-service workflows in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-business-portal.md)

