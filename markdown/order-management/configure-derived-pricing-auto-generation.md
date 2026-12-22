---
title: Turn off auto-generation of derived pricing lines
description: Turn off the automatic addition of derived product lines for the whole instance or for a single quote when sellers manage these lines manually.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-derived-pricing-auto-generation.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
keywords: [derived pricing]
breadcrumb: [Configuring derived pricing, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Turn off auto-generation of derived pricing lines

Turn off the automatic addition of derived product lines for the whole instance or for a single quote when sellers manage these lines manually.

## Before you begin

The application scope must be set to Pricing Management. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

Starting with Pricing Management application version 18.0.3, the pricing engine automatically adds derived product lines to quotes during pricing initialization by default. Disable this feature only if sellers manage derived product lines manually. When disabled, sellers must add each derived product line and align its start and end dates with the source lines. The pricing engine excludes derived lines whose dates don't align with their source lines.

Auto-generation runs only when the **sn\_csm\_pricing.auto\_add\_target\_lines** property is turned on and **Auto create VLP lines** is selected on the quote. Both are on by default.

To turn off auto-generation for the instance, add the **sn\_csm\_pricing.auto\_add\_target\_lines** property in the System Properties \[sys\_properties\] table and set its value to `false`. For instructions, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Warning:** Decide whether sellers add derived product lines automatically or manually during implementation. After sellers start adding these lines manually, don't set the **sn\_csm\_pricing.auto\_add\_target\_lines** property back to `true`. The pricing engine can't reconcile manually added lines with its automatic date alignment, so it can change the dates on existing derived product lines or remove them.

To turn off auto-generation for a single quote instead, open the quote in CRM Workspace, clear **Auto create VLP lines** in the Pricing section of the Details tab, and save the quote. Sellers can then edit, copy, and delete the derived lines on that quote, and they must align the derived line dates with the source lines themselves.

**Important:** After you clear **Auto create VLP lines** and save the quote, the check box becomes read only, so you can't select it again on that quote. The setting applies to the quote only. When you create an order from the quote, the pricing engine still generates derived lines on the order.

## Result

The pricing engine applies the updated settings on the next pricing transaction.

