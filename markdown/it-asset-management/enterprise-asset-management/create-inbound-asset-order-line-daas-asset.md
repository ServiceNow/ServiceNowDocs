---
title: Create an inbound asset order line for a requested Device as a Service \(DaaS\) asset
description: Create an inbound asset order line for each DaaS asset that you want to provide to your customers through an inbound asset order. Use each order line to track and manage the tasks that you must complete to provide the given asset to the customer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/create-inbound-asset-order-line-daas-asset.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing inbound asset orders for requested DaaS assets, Enterprise Asset Management for Providers, Industry-specific EAM solutions, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an inbound asset order line for a requested Device as a Service \(DaaS\) asset

Create an inbound asset order line for each DaaS asset that you want to provide to your customers through an inbound asset order. Use each order line to track and manage the tasks that you must complete to provide the given asset to the customer.

## Before you begin

Role required: sn\_eam\_provider.provider\_asset\_manager

## Procedure

1.  From the Enterprise Asset Workspace, open the Asset operations view.

2.  Open the Inbound asset order lines list.

<table id="choicetable_my1_vjg_bhc"><thead><tr><th align="left" id="d189530e82">

Navigation option

</th><th align="left" id="d189530e85">

Procedure

</th></tr></thead><tbody><tr><td id="d189530e91">

**Provider inbound asset order**

</td><td>

1.  From the navigation menu of the Asset operations view, navigate to **Provider** &gt; **Provider inbound asset order**.
2.  From the list of available inbound asset orders, select the order that you want to create an inbound asset order line for.
3.  On the inbound asset order record, select the **Inbound asset order lines** tab.


</td></tr><tr><td id="d189530e124">

**Provider inbound asset order line**

</td><td>

From the navigation menu of the Asset operations view, navigate to **Provider** &gt; **Provider inbound asset order line**.

</td></tr></tbody>
</table>3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Model|Model of the asset that you want to provide to the customer.|
    |Assigned to|User who is assigned to provide the asset to the customer.|

5.  Select **Save**.


## Result

-   The inbound asset order line is added to the associated inbound asset order.
-   An Asset selection task is automatically generated for the inbound asset order line.

## What to do next

Perform all tasks that are required for completing the inbound asset order line so that you can complete and close the associated inbound asset order. For detailed instructions, see [Completing an inbound asset order for requested Device as a Service \(DaaS\) assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/completing-inbound-asset-order-daas-assets.md).

**Parent Topic:**[Managing inbound asset orders for requested Device as a Service \(DaaS\) assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/managing-inbound-asset-orders-daas-assets.md)

