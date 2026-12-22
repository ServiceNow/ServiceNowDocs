---
title: Configure document expiration monitoring attributes
description: Configure document attributes such as grace period, lead time, and reminder frequency to manage document that are near or past their original expiry date.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/configure-document-expiration-monitoring-attributes.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Supplier Document Management, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Configure document expiration monitoring attributes

Configure document attributes such as grace period, lead time, and reminder frequency to manage document that are near or past their original expiry date.

## Before you begin

Role required: sn\_slm.admin

## Procedure

1.  Navigate to **All** &gt; **Supplier Lifecycle Operations** &gt; **Administration** &gt; **Supplier document expiration monitoring attributes**.

    The Decision Builder opens and displays the Decision table to configure the grace period, lead time, and reminder frequency.

<table id="table_a3r_mzq_k3c"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Grace period

</td><td>

Additional time allotted to complete the document upload task after the initial due date is past. The default duration for this attribute is 30 days.**Note:** A supplier case is created once the grace period elapses. For more information, see [Case playbook for specific supplier case types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/gen-playbook-cases.md).

</td></tr><tr><td>

Reminder frequency

</td><td>

The frequency at which email reminders are sent within the grace period for completing the document task. The default reminder frequency is set to 7 days.

</td></tr><tr><td>

Lead time

</td><td>

The number of days before the document expiry date when a document upload task is created. The default time is 30 days.**Note:** A supplier task is created once the configured lead time elapses.

</td></tr></tbody>
</table>2.  In the decision table, go to the document attribute that you want to configure and set the time period in terms of days.

3.  Select **Save**.


**Parent Topic:**[Supplier Document Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supp-doc-mgmt-overview.md)

**Related topics**  


[Create a supplier document configuration]()

[Run a supplier document configuration manually]()

[Uploading supplier documents]()

