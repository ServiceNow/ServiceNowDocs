---
title: Create custom SAP price lists
description: Create custom SAP price lists so that you can track and manage SAP licenses based on the contracts that are specific to your SAP system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/create-sap-pricelist.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [create custom SAP price list, SAP price list, SAP named user types, samp\_price\_list, default named user type, SAP license management]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create custom SAP price lists

Create custom SAP price lists so that you can track and manage SAP licenses based on the contracts that are specific to your SAP system.

## Before you begin

**Note:** The custom SAP named user types that you create directly on your ServiceNow instance aren’t reflected in your SAP system. You must make the same changes in your SAP system.

**Important:** You can create custom SAP price lists in both the Software Asset Management classic application and the Software Asset Workspace. Use the following steps to create custom SAP price lists in the Software Asset Management classic application. For details on how to create custom SAP price lists in the Software Asset Workspace, see [Create custom SAP price lists in workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-prcielists-workspace.md).

Role required: sam\_admin

## Procedure

1.  On the page header of your ServiceNow instance, select **All**.

2.  In the menu navigation filter, enter `samp_price_list_list.do`.

    The Price Lists \[samp\_price\_list\] table opens.

3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the price list.|
    |Id|Unique identifier for the price list.|
    |Default named user type|Default named user type for the price list.|
    |Active|Option that indicates if the price list is active.|

5.  Select **Submit**.

    You automatically return to the Price Lists \[samp\_price\_list\] table.

6.  Associate SAP named user types with the custom SAP price list.

    1.  From the Price Lists \[samp\_price\_list\] table, select the custom SAP price list that you created.

        The Custom Price List record opens.

    2.  In the Named User Types related list, select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the named user type.|
        |Price List|Price list that you want to associate the named user type with. This field populates automatically.|
        |Is developer|Option that indicates if users with this named user type have a developer role.|
        |Grants access to|Applications that the named user type has access to.|
        |Value|Alphanumeric value that identifies the named user type.|
        |Rank|Priority of the named user type during reconciliation. Lower rank values correlate with a higher priority during reconciliation.|
        |Is licensable|Option that indicates if the named user type can be licensed.|
        |Active|Option that indicates if the named user type is active.|

    4.  Select **Submit**.

    5.  Repeat steps b to d for each custom named user type that you want to add.


**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[SAP publisher pack integration architecture]()

[Tables installed with the SAP publisher pack]()

[Transform maps for the SAP publisher pack]()

[SAP integration setup]()

[Establish an SAP connection using basic authentication]()

[Establish an SAP connection using OAuth 2.0]()

[Create software models for SAP]()

[Create entitlements for SAP]()

[Create a custom SAP named user type]()

[Map a role to a named user type]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[SAP USMM-based optimization]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

