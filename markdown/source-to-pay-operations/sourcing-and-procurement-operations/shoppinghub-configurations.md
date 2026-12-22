---
title: ShoppingHub configurations
description: ShoppingHub configurations control the shopper experience for procurement workflows, including request modifications and sourcing checkouts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-configurations.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 7
breadcrumb: [Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# ShoppingHub configurations

ShoppingHub configurations control the shopper experience for procurement workflows, including request modifications and sourcing checkouts.

The ShoppingHub configuration creates records that standardize the shopper experience across procurement workflows such as request modifications and sourcing checkouts. These records provide more control and flexibility over business processes.

When you enable Edit or Cancel configuration options, your shoppers can raise revision requests without contacting a support team from Service Catalog or ShoppingHub.

## ShoppingHub configuration types

Each record on the ShoppingHub Configuration table has a configuration type that determines what the record controls and which fields appear on the form.

|Configuration type|Use it to|
|------------------|---------|
|[Additional information configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-additional-information-configuration.md)|Collect product-specific answers from shoppers at checkout by linking a record producer to selected products.|
|[Checkout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-checkout-configuration.md)|Define the record producer that Shopping Hub uses to collect information at checkout.|
|[Procurement policy configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-policy-configuration.md)|Set the procurement policy link that shoppers see in the footer.|
|[User interface configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-user-interface-configuration.md)|Control the actions, messages, links, and images that shoppers see in ShoppingHub.|
|[Configure conditions for merging purchase requisitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-pr-merge.md)|Set the conditions under which purchase requisitions merge automatically or manually.|
|[Enable a shopper to purchase on behalf of another user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-purchase-behalf.md)|Enable selected shoppers to purchase on behalf of other users.|

## ShoppingHub configuration properties

You can enable or disable specific ShoppingHub features using system properties. These toggle-based settings provide detailed control over the shopper experience without requiring code changes.

<table id="oob-system-properties"><thead><tr><th>

System property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_spend\_uib.local\_currency.enable.menuoption

</td><td>

Enables or disables the **View prices in** currency selector in the ShoppingHub navigation menu. When set to **false**, the selector is hidden and prices revert to the default catalog currency.-   Type: true \| false
-   Default value: true

 For more information, see [Multi-currency support in Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/sh-multicurrency-overview.md).

</td></tr><tr><td>

sn\_spend\_uib.purchased\_behalf.enable.card\_actions

</td><td>

Enables or disables purchase action cards \(reorder, cancel\) on the My Purchases page for users who shop on behalf of another user. When set to **false**, action buttons are suppressed on purchases that belong to other users. Actions on the user's own purchases are not affected.-   Type: true \| false
-   Default value: true

 For more information, see:

 -   [Purchase on behalf of another user in Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-on-behalf-sh.md)
-   [Edit a purchase line from a purchase requisition or order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/edit-pur-req-line.md)
-   [Enable user actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-request-revisions.md)

</td></tr><tr><td>

sn\_shop.watchlist.user.limit

</td><td>

Maximum number of users that can be added to the watchlist during Quick Checkout and Full Checkout. If the limit is exceeded, shoppers see an error and the save is blocked.-   Type: Integer
-   Default value: 20

 For more information, see:

 -   [Add users to the watchlist of the purchase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/add-users-watchlist-purchase.md)
-   [Order a product with quick checkout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/order-a-product.md)
-   [Components installed with Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/installed-with-FSC.md)

</td></tr></tbody>
</table>To configure these properties, navigate to **System Properties** and search for the property name or filter by application scope \(`sn_spend_uib` or `sn_shop`\).

**Note:** Other ShoppingHub behavior such as catalog rules, approval policies, checkout record producers, and UI images is configured through the ShoppingHub Configuration table \(`sn_shop_shopnow_content`\), not through system properties.

-   **[Additional information configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-additional-information-configuration.md)**  
Additional Information configuration records connect a record producer to specific products so that shoppers answer line-level questions during checkout.
-   **[Checkout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-checkout-configuration.md)**  
Checkout configuration records define which record producer Shopping Hub uses to collect information from shoppers at checkout.
-   **[Procurement policy configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-policy-configuration.md)**  
The Procurement policy link in the Shopping Hub footer gives shoppers access to your procurement policy. You set the link URL in the portal footer settings.
-   **[User interface configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-user-interface-configuration.md)**  
User interface configuration records control what shoppers see and can do in Shopping Hub, such as the actions available on purchases, welcome messages, links, and images.
-   **[Configure conditions for merging purchase requisitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-pr-merge.md)**  
Configure the conditions under which the purchase requisitions \(PR\) should be merged.
-   **[Enable a shopper to purchase on behalf of another user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-purchase-behalf.md)**  
Configure the Shopping Hub to enable a shopper to purchase on behalf of another user.

**Parent Topic:**[Configuring Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configuring-spo.md)

**Related topics**  


[Sourcing and Procurement Operations product tile]()

[Sourcing and Procurement Operations product hub]()

[Install Sourcing and Procurement Operations]()

[Sourcing and Procurement Operations Configuration Console]()

[Configure Sourcing and Procurement Operations]()

[Setting up primary data for ShoppingHub]()

[Configure punchout for third-party site purchases]()

[Configuring work prioritization]()

[Add a button in Shopping Hub]()

[Add a footer link in Shopping Hub]()

[Customize your top suppliers on Shopping Hub]()

[Service portal configuration for ShoppingHub]()

[Install ShoppingHub Mobile]()

[Advanced Work Assignment for Source-to-Pay Operations]()

[Install Universal Request for Sourcing and Procurement Operations]()

[Additional information configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-additional-information-configuration.md)

[Checkout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-checkout-configuration.md)

[Procurement policy configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-policy-configuration.md)

[User interface configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-user-interface-configuration.md)

[Configure conditions for merging purchase requisitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-pr-merge.md)

[Enable a shopper to purchase on behalf of another user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-purchase-behalf.md)

