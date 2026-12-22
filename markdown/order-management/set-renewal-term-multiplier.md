---
title: Set term multiplier for contract renewal uplift
description: Use the sn\_csm\_pricing.renewal\_uplift\_term system property to select the contract duration basis used to calculate the renewal uplift term, either per year or per term.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-renewal-term-multiplier.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Blended pricing for contract consolidation of subscription renewals, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set term multiplier for contract renewal uplift

Use the sn\_csm\_pricing.renewal\_uplift\_term system property to select the contract duration basis used to calculate the renewal uplift term, either per year or per term.

## Before you begin

Role required: admin or pricing admin

## Procedure

1.  Navigate to **All** and in the filter enter `sys_properties.list`.

2.  Open the **sn\_csm\_pricing.renewal\_uplift\_term** system property.

    The default value is per\_term, which applies the adjustment once for the contract term.

3.  Do one of the following in the **Value** field:

    -   To use a yearly basis for the uplift term multiplier, enter `per_year` in the **Value** field.
    -   To change the uplift term multiplier to per term, enter `per_term` in the **Value** field.
4.  Select **Update**.

    Uplift calculations use the specified multiplier to calculate the contract duration basis. With per\_year, a percentage renewal adjustment is multiplied by the term in years, rounded up. For example, an 18-month term counts as two years. Adjustment amounts aren't multiplied.


