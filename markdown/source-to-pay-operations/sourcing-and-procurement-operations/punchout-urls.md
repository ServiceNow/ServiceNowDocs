---
title: Providing Order and Shipping Confirmation URLs to Punchout Suppliers
description: When integrating with a punchout supplier, customers are required to provide specific URLs for Order Confirmation and Shipping Confirmation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/punchout-urls.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 1
breadcrumb: [Configure punchout third-party site purchases, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Providing Order and Shipping Confirmation URLs to Punchout Suppliers

When integrating with a punchout supplier, customers are required to provide specific URLs for Order Confirmation and Shipping Confirmation.

These URLs must be configured correctly to confirm seamless communication between the customer's instance and the punchout supplier’s system.

<table id="table_ny3_1j2_52c"><thead><tr><th>

URL name

</th><th>

URL format

</th></tr></thead><tbody><tr><td>

Order Confirmation URL

</td><td>

`instance-name`/api/sn\_spend\_intg/punchout/orderconfirmation/`sys_id`

</td></tr><tr><td>

Shipping Confirmation URL

</td><td>

`instance-name`/api/sn\_spend\_intg/punchout/shippingconfirmation/`sys_id`

</td></tr></tbody>
</table>Where:

-   `instance-name` is the customer’s instance name.
-   `sys_id` is the unique system ID of the punchout supplier record stored in the Supplier \(sn\_fin\_supplier\) table.


## Order message URL for the return from the punchout site

When a shopper starts a punchout session, SPO adds the following URL to the PunchOutSetupRequest as the `BrowserFormPost` URL. You do not need to provide this URL to the supplier. When the shopper checks out the cart on the supplier site, the supplier site posts the `PunchOutOrderMessage` to this URL.

`instance-name`/api/sn\_spend\_intg/punchout/ordermessage/`sys_id`

The `sys_id` is the unique system ID of the punchout supplier record, as described for the other URLs. For information about how SPO processes the message, see [How L1 punchout works](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/level-one-punchout.md).

**Parent Topic:**[Configure punchout for third-party site purchases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-supplier-punchout.md)

