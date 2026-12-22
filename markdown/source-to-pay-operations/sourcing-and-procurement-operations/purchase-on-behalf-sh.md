---
title: Purchase on behalf of another user in Shopping Hub
description: Shoppers can purchase products and services on behalf of another user in Shopping Hub. When purchasing on behalf of another user, shoppers can also view the carts and purchases associated with that user. A shopper who is authorized to purchase on behalf of other users is referred to as a super shopper.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-on-behalf-sh.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-20"
reading_time_minutes: 5
breadcrumb: [Shopping Hub, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Purchase on behalf of another user in Shopping Hub

Shoppers can purchase products and services on behalf of another user in Shopping Hub. When purchasing on behalf of another user, shoppers can also view the carts and purchases associated with that user. A shopper who is authorized to purchase on behalf of other users is referred to as a super shopper.

## Key benefits

This functionality provides the following benefits:

-   As an administrator, you can use shopping controls to define purchasing eligibility. When a super shopper purchases on behalf of another user, the shopping controls defined for that user apply to the purchase.
-   Shopping Hub checks whether the product can be shipped to the delivery location of the user on whose behalf you make the purchase. If shipping isn't supported, you can't submit the purchase.
-   Shoppers purchasing on behalf of other users can easily view those users’ carts and purchases by selecting the user name from the filter list.

## System properties for purchasing on behalf of another user

<table id="table_txk_l3d_d3c"><thead><tr><th>

System property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_spend\_uib.purchased\_behalf.enable.card\_actions

</td><td>

Controls the availability of purchase card actions for purchases made on behalf of other users in My purchases.-   Default value: true
-   When set to true, all supported card options are available for purchases made on behalf of other users.
-   When set to false, only the **View purchase** option is available.

</td></tr></tbody>
</table>## How to configure

Role required: sn\_shop.shopping\_hub\_admin

Plugin required: Shopping Hub \(sn\_spend\_uib\)

verify that you configure the super shopper to purchase on behalf of other users. For more information, see [Enable a shopper to purchase on behalf of another user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-purchase-behalf.md).

## How it works

The following points describe how this capability works:

To make a purchase on behalf of another user, select a product and then select the **Purchase on behalf of** check box. From the **On behalf of** list, select the user for whom the purchase is being made \(for example, Andrew Griffin\).

\[Omitted image "sh-purchase-behalf-field.png"\] Alt text: Shopping Hub product page showing "Purchase on behalf of" check box with "Andrew Griffin" selected.

**Important:** If a shopper selects another product immediately after completing a purchase on behalf of a user, the **On behalf of** list automatically defaults to that same user, so the shopper does not need to reselect them for consecutive purchases. This default no longer applies after the shopper clears the **On behalf of** selection, and it resets when a new session begins.

After **Request to buy** is selected, the system displays the relevant details configured for the selected user, such as cost center and delivery location. These details can be modified before the request is submitted.

\[Omitted image "sh-purchase-behalf-details.png"\] Alt text: Request to buy dialog showing purchase details for Andrew Griffin with delivery and cost center options.

After the request is submitted, the purchase is available in My purchases. By default, the page displays purchases made by you. You can use the filter to view purchases made on behalf of other users.

Tasks aren't automatically assigned to the person the item was purchased for. To verify they can confirm receipt of the item, make sure the selected address includes the business owner’s name in the **Recipient** field. For all other tasks, the procurement specialist can reassign ownership to the business owner.

\[Omitted image "sh-purchase-behalf-my-purchases.png"\] Alt text: My purchases page with the filter drop-down showing a list of users.

If the **sn\_spend\_uib.purchased\_behalf.enable.card\_actions** system property is set to true, all available card options are displayed for purchases made on behalf of other users. If the property is set to false, only the View purchase option is available.

\[Omitted image "sh-purchase-behalf-cards.png"\] Alt text: My purchases page showing card actions menu with ask, Add to cart, and View purchase options.

You can also view the carts of users on whose behalf you're making purchases.

\[Omitted image "sh-purchase-behalf-cart.png"\] Alt text: Shopping cart interface showing user drop-down with Shirley Ross and Warren Summers options.

If a user is selected from the **Shopping for** list \(for example, Warren Summers\), the **Purchase on behalf of** check box is inactive. In this case, Shopping Hub automatically sets the purchasing capability to the selected user only.

\[Omitted image "sh-purchase-behalf-list.png"\] Alt text: Shopping Hub interface showing "Shopping as" drop-down with Warren Summers selected

\[Omitted image "sh-purchase-behalf-disabled.png"\] Alt text: Shopping Hub product page with inactive "Purchase on behalf of" check box showing Warren Summers selected.

## Purchase on behalf of and Shopping as

Shopping Hub provides two ways to purchase for another user.

|Aspect|Shopping as|Purchase on behalf of|
|------|-----------|---------------------|
|How access is granted|A delegate record with **Shopping as** selected. For more information, see [Configure delegate for a shopper](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-delegate-for-a-shopper.md).|A ShoppingHub Configuration record of type **Purchase on behalf of**. For more information, see [Enable a shopper to purchase on behalf of another user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-purchase-behalf.md).|
|How the shopper uses it|The shopper selects the user from the **Shopping as** list on the Shopping Hub homepage. The shopping session then switches to that user.|The shopper selects the **Purchase on behalf of** check box and the user on a product, for each purchase.|
|What applies to the purchase|The selected user's shopping controls, available categories and suppliers, punchout suppliers, default delivery location, and currency.|The selected user's default delivery location.|
|Business owner and submitted by|The selected user is the business owner, and the shopper is listed in **Submitted by**.|The selected user is the business owner, and the shopper is listed in **Submitted by**.|

You can use both options in your organization. A shopper can create purchases for another user who is either a **Shopping as** delegate or a user that the shopper is authorized to purchase on behalf of.

**Parent Topic:**[Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shopping-hub-overview.md)

