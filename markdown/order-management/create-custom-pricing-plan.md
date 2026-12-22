---
title: Create a configurable pricing plan
description: Create a configurable pricing plan by copying the default pricing plan provided in Pricing Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-custom-pricing-plan.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Configurable pricing plans, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a configurable pricing plan

Create a configurable pricing plan by copying the default pricing plan provided in Pricing Management.

## Before you begin

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Pricing Plans**.

4.  Select the default pricing plan and select **Copy**.

    The copy of the default pricing plan opens in a new tab in the Draft state.

5.  Provide the pricing plan details:

    1.  Enter the **Name** of the pricing plan.

    2.  If you want price adjustments to be applied after price overrides, select the **Apply adjustments after price override** option.

        If you select this option, after the system applies a price override, any remaining pricing steps are run. If you don't select this option, any pricing steps scheduled after the price override is applied are not run.

    3.  Enter a new **Description** for the custom pricing plan.

6.  Select **Save**.

    The configurable pricing plan is created with the **Name** that you provided.


## What to do next

[Add or change a pricing plan step](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-pricing-step.md).

