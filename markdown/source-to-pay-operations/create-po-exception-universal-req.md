---
title: Create purchase order exception from Universal Request
description: Operational buyers can convert universal requests into purchase order exceptions during triage, cutting down on manual effort and ensuring that purchase order related issues are tracked and resolved more efficiently.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/create-po-exception-universal-req.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Create purchase order exception from Universal Request

Operational buyers can convert universal requests into purchase order exceptions during triage, cutting down on manual effort and ensuring that purchase order related issues are tracked and resolved more efficiently.

## Before you begin

Role required: Operational buyer

-   You must have the following plugin installed: Universal Request for Source-to-Pay Operations Plugin \[sn\_fsc\_ur\_common\].
-   You must enable the Universal Request functionality.
-   You must maintain users in the Purchase Order Management Universal Request Group associated with the universal request service set.

## Procedure

1.  Navigate to **All** &gt; **Source-to-Pay workspace**.

2.  Select the list icon.

3.  Navigate to **Universal request** &gt; **All**.

4.  Select a Universal Request.

5.  Select **Create purchase order exception**.

6.  In the Create New Purchase Order Exception form, fill in the details.

    For a description of the field values, see [Create new purchase order exception form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/create-new-poe-form.md).

    The universal request number from which the purchase order exception is created appears in the **Universal Request** field on the purchase order exception form.

7.  Select **Save**.


## Result

A purchase order exception record is created, which links to the original universal request.

**Parent Topic:**[Use Purchase Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/use-purch-order-mgmt.md)

**Related topics**  


[Reporting delivery plan issues]()

[Resolving purchase order exceptions]()

[Managing purchase order confirmations]()

[Multiple confirmations and supersession for purchase order lines]()

[Universal Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/universal-request.md)

[Create new purchase order exception form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/create-new-poe-form.md)

