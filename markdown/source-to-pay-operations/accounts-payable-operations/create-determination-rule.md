---
title: Create a determination rule
description: Create a determination rule to derive an invoice attribute that the out-of-the-box rules don't cover.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/create-determination-rule.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 1
keywords: [create determination rule]
breadcrumb: [Determination rules in Accounts Payable Operations, Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Create a determination rule

Create a determination rule to derive an invoice attribute that the out-of-the-box rules don't cover.

## Before you begin

Role required: sn\_ap\_apm.admin

## Procedure

1.  Navigate to **Accounts Payable Operations** &gt; **Admin** &gt; **Determination rules**.

2.  Select **New**.

3.  Complete the form.

    For descriptions of the fields, see [Determination rule fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rule-fields.md). At a minimum, enter a name, an order number, the target object, and the config script, and select the **Active** check box.

4.  Select **Submit**.


## Result

The rule runs for matching invoices in the order that you set. Each run adds a success or failure message to the invoice work notes.

**Parent Topic:**[Determination rules in Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rules.md)

