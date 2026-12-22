---
title: Create a custom SAP named user type
description: Create a custom SAP named user type so that you can track and manage your SAP licenses based on the named user type that is specific to your SAP system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/create-named-user.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [create custom SAP named user type, SAP named user type, custom named user type, samp\_named\_user\_type, SAP license management]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a custom SAP named user type

Create a custom SAP named user type so that you can track and manage your SAP licenses based on the named user type that is specific to your SAP system.

## Before you begin

**Important:** You can create custom SAP named user types in both the Software Asset Management classic application and the Software Asset Workspace. Use the following steps to create custom SAP named user types in the Software Asset Management classic application. For details on how to create custom named user types in the Software Asset Workspace, see [Create a custom named user type in workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-named-usertypes-workspace.md).

Role required: sam\_admin

## About this task

**Note:** The custom SAP named user types that you create directly on your ServiceNow instance are not reflected in your SAP system. You must make the same changes in your SAP system.

## Procedure

1.  On the page header of your ServiceNow instance, select **All**.

2.  In the menu navigation filter, enter `samp_named_user_type_list.do`.

    The Named User Types \[samp\_named\_user\_type\] table opens.

3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the custom named user type.|
    |Price list|Default price list.|
    |Is developer|Option that indicates the user has a developer role.|
    |Grants access to|Applications that the named user type has access to.|
    |Value|Value associated with the named user type. This value can contain numbers, letters, or both.|
    |Rank|Priority of the named user type during reconciliation. Lower rank values take precedence.|
    |Is licensable|Option that indicates the named user type license status.|
    |Active|Option that indicates if the named user type is active.|

5.  Select **Submit**.


## Result

The named user type is added to the Named User Types \[samp\_named\_user\_type\] table.

## What to do next

After you add the custom named user type, create a software model that designates the custom named user type in the form.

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

[Map a role to a named user type]()

[Create custom SAP price lists]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[SAP USMM-based optimization]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

