---
title: Create an onboarding order for enterprise assets in the Enterprise Asset Workspace
description: Create an onboarding order in the Asset operations view to initiate the onboarding of multiple enterprise assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/onboard-eam-assets-workspace.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Onboarding multiple enterprise assets in the Enterprise Asset Workspace, Managing enterprise models and assets, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an onboarding order for enterprise assets in the Enterprise Asset Workspace

Create an onboarding order in the Asset operations view to initiate the onboarding of multiple enterprise assets.

## Before you begin

Role required: sn\_eam.enterprise\_asset\_technician

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Asset Workspace** &gt; **Asset operations**.

2.  From the **Onboarding** list, select **Onboarding order**.

3.  Select **New**.

4.  On the form, fill in the fields.

<table id="table_yg4_wyp_pbc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Requested for

</td><td>

Person for whom the asset is requested.This field is optional.

</td></tr><tr><td>

Stockroom

</td><td>

Stockroom where onboarded asset will be stored.This field is required.

**Note:** When you select the stockroom, the **Location** field is automatically populated with the stockroom location.

</td></tr><tr><td>

Due date

</td><td>

Date by when the asset onboarding should be complete.This field is optional.

</td></tr></tbody>
</table>5.  Determine whether you want to onboard assets of an existing model or a new model.

<table id="choicetable_t5m_rzp_pbc"><thead><tr><th align="left" id="d84907e174">

Type of asset model

</th><th align="left" id="d84907e177">

Action

</th></tr></thead><tbody><tr><td id="d84907e183">

**Existing model**

</td><td>

In the **Model** field, select the asset model.

</td></tr><tr><td id="d84907e195">

**New model**

</td><td>

1.  Select the **Is new model** check box.
2.  Enter the values in the following fields:
    -   **Manufacturer name**
    -   **Model name**
    -   **Model number**
    -   **Short description**


</td></tr></tbody>
</table>6.  Select **Save**.


## Result

-   An onboarding order in the Draft stage is created and displayed in the Onboarding order list.
-   The **Add asset details** option is displayed on the onboarding order.

## What to do next

Add asset details to the onboarding order. For details, see [Add details of the enterprise assets to an onboarding order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/add-eam-assets-onboard-order.md).

**Parent Topic:**[Onboarding multiple enterprise assets in the Enterprise Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/onboarding-multi-asset-from-ws.md)

**Related topics**  


[Add details of the enterprise assets to an onboarding order]()

