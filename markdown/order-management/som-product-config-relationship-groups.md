---
title: Create product offering relationship groups
description: Use relationship groups to organize child offer options or relationships into logical groups and set up cardinality rules at the group level in Sales Customer Relationship Management. Groups of product offerings then appear on the product configurator.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-product-config-relationship-groups.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 5
breadcrumb: [Relating and bundling product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create product offering relationship groups

Use relationship groups to organize child offer options or relationships into logical groups and set up cardinality rules at the group level in Sales Customer Relationship Management. Groups of product offerings then appear on the product configurator.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin, sn\_prd\_pm.product\_catalog\_manager

## About this task

Create product offering relationship groups to organize product bundles into groups in the product configurator.

For example, an internet and OTT Bundle Product Offering is configured to have three product offering relationship groups: modem group, internet group, and the plan streaming channel group.

Bundled product offerings can be other bundles or individual product offerings.

Assign child product offerings in a bundle to the product offering relationship group, which presents the options in logical groups on the product configurator to the agent. The following example shows how product offering groups appear in the product configurator.

\[Omitted image "l2c-rel-groups-product-configurator.png"\] Alt text: The image shows the product configurator in the Sales Customer Relationship Management application that lets agents select options when building product orders.

**Important:** If the product offering has a value in the **Product model** field, its relationship groups are deleted every time you save the offering, and its relationships are no longer assigned to a group. Create relationship groups only for product offerings that don't use a product model.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select the product offering you’re working with.

4.  Select the **Product Offering Relationship Groups** tab.

5.  Select **New**.

6.  On the form, fill in the fields.

<table id="table_e5p_dh5_g1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the relationship group.

</td></tr><tr><td>

Description

</td><td>

A description of the relationship group.

</td></tr><tr><td>

Product offering

</td><td>

Reference to the current product offering in context.

</td></tr><tr><td>

Order

</td><td>

Order in which the relationship group is displayed in the product configurator. The default value is 100. Each relationship group on a product offering must have a unique order value, for example 100, 200, and 300.

</td></tr><tr><td>

Max options

</td><td>

Maximum number of options that can be selected within the relationship group during configuration. The value must be 0 or more and greater than or equal to the Min options value. If you leave the field empty, it's set to 1. After the group has relationships, you can't set Max options higher than the number of relationships in the group. Before you move the product offering to In Test or publish it, add at least as many relationships to the group as the Max options value. Otherwise, the status change fails with the message `The number of Product Offering Relationships in Relationship Groups *group name* is less than their defined Max option.`

For example, a Streaming group with Min options set to 1 and Max options set to 2 needs at least two relationships, and agents select one or two streaming offerings from it.

 When an order is submitted or approved, it fails validation if more options than this value are selected in the group.

</td></tr><tr><td>

Min options

</td><td>

Minimum number of options that must be selected within the relationship group. The value must be 0 or more. If you leave the field empty, it's set to 1. Set it to 0 to make the group optional. If the group contains mandatory relationships, Min options must equal the number of mandatory relationships, for example 2 for a group with two mandatory relationships. When an order is submitted or approved, it fails validation if fewer options than this value are selected in the group.

</td></tr></tbody>
</table>7.  Select **Save**.

    The relationship group is created as part of the product offering.

    If the relationship group doesn't save, an error message names the problem:

    -   `The maximum option should not be negative number.` or `The minimum option should not be negative number.`

        Enter 0 or a positive number.

    -   `The maximum option should be greater than or equal to minimum option.`

        Increase the Max options value or decrease the Min options value.

    -   `Relationship group order must be unique. Another relationship group already has order *number*.`

        Enter an Order value that no other relationship group on the product offering uses.

    -   `You exceeded the minimum number of allowed mandatory product offering relationships for the product offering option group.`

        Set Min options to the number of mandatory relationships in the group.

    -   `You exceeded the maximum number of allowed product offering relationships for the product offering option group.`

        Decrease the Max options value, or add relationships to the group first.


## What to do next

-   [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)
-   [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)
-   [Add product catalog categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-categories.md)
-   [Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md)
-   [Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)
-   [Add a unit of measure to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-unit-of-measure.md)
-   [Create a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-create-new-version.md)

**Parent Topic:**[Relating and bundling product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/relating-bundling-product-offerings.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

