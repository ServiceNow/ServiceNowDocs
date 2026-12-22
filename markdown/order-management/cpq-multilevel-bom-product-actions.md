---
title: Display a multi-level BOM in ServiceNow CPQ using product actions
description: Nest child products under a parent line in a bill of materials \(BOM\) so that users can expand or fold the parent to show or hide its sub-products.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-multilevel-bom-product-actions.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Display a multi-level BOM in ServiceNow CPQ using product actions

Nest child products under a parent line in a bill of materials \(BOM\) so that users can expand or fold the parent to show or hide its sub-products.

## Before you begin

The products that make up the BOM must be defined in ServiceNow CPQ.

Role required:

## About this task

When a bill of materials \(BOM\) has a parent-child hierarchy, you might want the parent line to show the total price of its children. For example, in a laptop pricing configurator, the Laptop product can be a parent with supplemental products grouped beneath it in a nested menu. Each component has an additional price, and the prices combine to form the total BOM price.

Use a simple product action for a BOM with a single hierarchy. Use an advanced function when you have many products that require scripted configuration, or multiple SKUs that each need the correct hierarchy.

Image 1 shows the laptop BOM with sub-products hidden:

\[Omitted image "cpq-multilevel-bom-sub-products-hidden.png"\] Alt text: Complete BOM

Image 2 shows the laptop BOM expanded to display all sub-products:

\[Omitted image "cpq-multilevel-bom-sub-products-shown.png"\] Alt text: Complete BOM

## Procedure

1.  Navigate to the **Rules** section of ServiceNow CPQ, build a new rule, and then add a new product action.

2.  Choose the type of product action to build the hierarchy.

    -   To use a simple product action:

        1.  Add a simple product action rule.
        2.  Add your product list in order, as you would for a basic BOM.

            \[Omitted image "cpq-multilevel-bom-config-1.png"\] Alt text: Basic BOM

        3.  Set a unique identifier for the parent field. The unique identifier lets you assign a parent ID and create nested products. In the example, the unique identifier is set for the Laptop product.
        4.  For each child product, enter the unique identifier of the parent product in the **Parent Product** field. In the example, `LAP_sc_parent` is the unique identifier for the Laptop parent product, so you enter `LAP_sc_parent` in the **Parent Product** field for each child product.

            \[Omitted image "cpq-multilevel-bom-config-2.png"\] Alt text: Simple selection

    -   To use an advanced function:

        1.  Add your product list in order, as you would for a basic BOM.
        2.  Select **Advanced** as the product action type, and then click **Create Advanced Function**.

            \[Omitted image "cpq-multilevel-bom-advanced-1.png"\] Alt text: Product action

        3.  In the Help bar, find the `ProductList.parentProduct` option on the right side of the page. Select **Insert Example** to start your script. The example generates a unique identifier for each parent product dynamically by using the Set Index field.

            \[Omitted image "cpq-multilevel-bom-advanced-2.png"\] Alt text: Advanced function


## Result

The BOM displays the parent product with its child products nested beneath it. Users can expand or fold the parent line to show or hide the sub-products, and the total price includes the price of each child product.

