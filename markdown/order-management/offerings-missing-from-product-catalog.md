---
title: Offerings missing from the product catalog
description: When the product catalog doesn't show the catalogs or product offerings that agents expect, agents can't add those products to orders, quotes, or other sales records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/offerings-missing-from-product-catalog.html
release: brazil
topic_type: topic
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Product Catalog Management reference, Lead-to-cash foundation, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Offerings missing from the product catalog

When the product catalog doesn't show the catalogs or product offerings that agents expect, agents can't add those products to orders, quotes, or other sales records.

## Symptom

When an agent opens the Catalog tab, one of the following happens:

-   The Catalog panel shows only categories and no product offerings.
-   No catalog appears when the agent creates an order or a quote.
-   A specific product offering doesn't appear in the catalog.

Check the following causes in the order listed.

## Cause

The user doesn't have the sn\_sales\_common.sales\_agent role. The Catalog tab appears only for users with this role.

## Resolution

System administrator

## Procedure

1.  Assign the sn\_sales\_common.sales\_agent role to the user.

    The Catalog tab appears for the user.


## Cause

The product offering isn't in the Published state, or its **Sellable** option isn't selected. An offering appears in the catalog only when it's published and sellable.

## Resolution

Product catalog manager \(sn\_prd\_pm.product\_catalog\_manager\)

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and open the missing product offering.

4.  If the **Sellable** option is cleared, select it and select **Save**.

5.  If the offering isn't in the Published state, select **Publish**.

    The product offering appears in the catalog.


## Cause

Extended life cycle states are turned on, and the offering is in the In Test or Staged state. These offerings appear in the catalog only when both the **sn\_prd\_pm.enable\_extended\_product\_lifecycle** and **sn\_prd\_pm.enable\_product\_lifecycle\_prepublish\_visibility** properties are set to `true`.

## Resolution

Product catalog administrator \(sn\_prd\_pm.product\_catalog\_admin\)

## Procedure

1.  Set the **sn\_prd\_pm.enable\_extended\_product\_lifecycle** and **sn\_prd\_pm.enable\_product\_lifecycle\_prepublish\_visibility** properties to `true`.

    For instructions, see Enable extended life cycle states for product offerings.

    Offerings in the In Test and Staged states appear in the catalog.


## Cause

The default catalog isn't set up correctly. Only one published catalog can be the default, and a default catalog must have an empty end date and a start date of today or earlier. If two catalogs are marked as the default, for example after you import data or load demo data, one of them doesn't appear in the catalog list.

## Resolution

Product catalog manager \(sn\_prd\_pm.product\_catalog\_manager\)

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offering Catalogs**.

4.  If more than one catalog has the **Default** option selected, clear the option on every catalog except the one you want as the default.

5.  In the default catalog, make sure that the **Start date** is today or earlier and the **End date** field is empty, and select **Save**.

    The default catalog appears first in the catalog list, before the other catalogs.


## Cause

An eligibility rule hides the catalog, category, or product offering from the agent or the account.

## Resolution

Product catalog manager \(sn\_prd\_pm.product\_catalog\_manager\)

## Procedure

1.  Review the eligibility rules that apply to the catalog, category, or product offering, and update any rule that excludes it.

    For more information, see Configuring product offer eligibility.

    The catalog, category, or product offering appears for eligible agents and accounts.


## Cause

The product offering has no pricing method. An offering without a pricing method is excluded from the price list lookup, so it doesn't appear in the catalog.

## Resolution

Product catalog manager \(sn\_prd\_pm.product\_catalog\_manager\)

## Procedure

1.  Open the product offering, select a value in the **Pricing method** field, and select **Save**.

    The product offering appears in the catalog.


## Cause

A custom page variant or a customized script include overrides the default catalog behavior after an upgrade.

## Resolution

System administrator

## Procedure

1.  Review the custom page variants and customized script includes that affect the catalog, and update them to match the upgraded version.

    The catalog shows the expected catalogs and product offerings.


**Parent Topic:**[Product Catalog Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-reference.md)

