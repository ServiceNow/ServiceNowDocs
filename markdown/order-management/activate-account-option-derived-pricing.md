---
title: Enable the Account scope option for derived pricing
description: Enable the Account option so that it is available for selection in the Scope column of the Derived Pricing Matrix. By default, this option in the Choice List table is not enabled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/activate-account-option-derived-pricing.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring derived pricing, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable the Account scope option for derived pricing

Enable the Account option so that it is available for selection in the Scope column of the Derived Pricing Matrix. By default, this option in the Choice List table is not enabled.

## Before you begin

Role required: admin

## About this task

The Account option is inactive when Pricing Management is installed. Activate it only if you use account-level derived pricing.

## Procedure

1.  Navigate to **All** &gt; **System Definitions** &gt; **Choices**.

2.  Do the following:

    -   In the **Table** column, search for: var\_\_m\_sys\_decision\_multi\_result\_element\_5d8794f9ff923610998fffffffffff16
    -   In the **Element** column, search for **scope**.
3.  Open the Account choice record.

4.  Deselect the **Inactive** option.

5.  Select **Save**.

    The **Account** option is displayed as a selectable option in the **Scope** column of the Derived Pricing Matrix.


