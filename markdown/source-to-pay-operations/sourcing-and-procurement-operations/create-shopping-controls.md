---
title: Create shopping controls
description: Set conditions to control the visibility of supplier products for an employee or a department who visits the Shopping Hub portal. Shopping Hub administrators can manage access to products based on categories, suppliers, or any attribute related to a supplier product.​
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/create-shopping-controls.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-10-28"
reading_time_minutes: 3
breadcrumb: [Set up master data, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Create shopping controls

Set conditions to control the visibility of supplier products for an employee or a department who visits the Shopping Hub portal. Shopping Hub administrators can manage access to products based on categories, suppliers, or any attribute related to a supplier product.​

## Before you begin

Role required: sn\_shop.shopping\_hub\_admin

## About this task

Users who meet these conditions cannot see products from specified suppliers or product categories while browsing or searching on the Shopping Hub portal.

For example, you define a shopping control for an employee, Jane Doe, to exclude visibility for all products of the Apparel and Bags category. So, Jane Doe cannot see any products of this category on the Shopping Hub portal.

Also, these supplier products are not visible on the Shopping Hub portal when another employee shops as a delegate on behalf of Jane Doe.

Shopping controls can be overridden with employee credits. For details, see [Shopping controls overridden by credits](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/shopping-controls-overridden.md).

## Procedure

1.  Navigate to **All** &gt; **ShoppingHub** &gt; **Administration** &gt; **Shopping Controls**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_icw_knt_zkb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Control number

</td><td>

It is an automatically generated, read-only number which uniquely identifies a the shopping control.

</td></tr><tr><td>

Short description

</td><td>

Description of the shopping controlFor example, **Shopping Control for Jane Doe**.

</td></tr><tr><td>

Active

</td><td>

Check box to determine if this shopping control is active.

</td></tr><tr><td class="sub-head" colspan="2">

Employee Exclusion Criteria section

</td></tr><tr><td>

User criteria

</td><td>

Existing user criteria to apply to the shopping control.

</td></tr><tr><td>

User conditions

</td><td>

Conditions that identify the user to whom the shopping controls apply. For example, **User ID** **\[User ID\] \[is\] \[jane.doe\]**.

</td></tr><tr><td class="sub-head" colspan="2">

Supplier Product Criteria section

</td></tr><tr><td>

Exclude supplier products if

</td><td>

Conditions that identify products not visible to employees who meet the defined user conditions.For example,

 **\[Product Category\] \[is\] \[Computer Displays\] OR**

 **Max known price** **is** **1000 USD**.

</td></tr></tbody>
</table>    A shopping control applies only to the supplier products that meet the conditions that you define. If a condition uses the **ERP source** field, supplier products with an empty or different ERP source value are not affected by the control.

    **Note:**

    How shopping controls are applied:

    -   A scheduled job, **\[PSM\] Execute Shopping Controls**, runs once a day. It applies active controls to users and to supplier products, and it updates the cart lines of shoppers whose products are now restricted. To apply a control right away, select **Implement control**.
    -   A shopper's controls are loaded when their session starts. A change to a control reaches a shopper who is already signed in after they start a new session.
    -   A shopper can be covered by more than one control. A product is hidden from the shopper when any one of those controls applies to it.
    -   Shopping controls apply to every product list that a shopper sees in Shopping Hub, such as categories, suppliers, product pages, and pricing. They do not apply to search results only.
    -   A product that a control restricts is flagged in the shopper's cart as no longer accessible, unless the shopper has an applicable credit.
4.  Select **Submit**.


## What to do next

-   Apply the shopping control to your users and product catalog:
    1.  Open the shopping control record you created.
    2.  Select **Implement control**.
    3.  Reload the form:
        -   The User Control related list is populated with the records of users as defined in Employee Exclusion Criteria.
        -   The Supplier Products related list is populated with the records of supplier products that meet the conditions in Supplier Product Criteria.
-   You can choose to deactivate any active shopping control.

    1.  Clear the **Active** check box.
    2.  Select **Update**
    Any user who references this shopping control is then updated so that this control is no longer applied to that user. On reloading the form, you can see that the User Control and Supplier Products related lists are empty.


**Parent Topic:**[Setting up primary data for ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/set-up-master-data-shopping-hub.md)

