---
title: Use Advanced Shipment Notification in Enterprise Asset Management
description: Use Advanced Shipment Notification \(ASN\) to automate and create enterprise asset records for when your assets are in transit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/asn-eam.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Create and manage enterprise assets, Managing enterprise models and assets, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Use Advanced Shipment Notification in Enterprise Asset Management

Use Advanced Shipment Notification \(ASN\) to automate and create enterprise asset records for when your assets are in transit.

## Before you begin

-   Download the ASN template and then share it with your asset vendor to complete.
-   Before importing enterprise asset records using the ASN template, verify that each row includes the following values:
    -   A model number that matches the number of a model defined on your ServiceNow instance.
    -   A shipping address. If the row references a valid purchase order, the shipping address must match the stockroom that is specified in that purchase order. If the row doesn't reference a valid purchase order, the shipping address must include at least one address field, such as **Street**, **City**, **State**, **Zip code**, or **Country**, that matches one location in the Location \[cmn\_location\] table. If the address matches zero or multiple locations, the row is ignored.
    -   For non-consumable assets, a value for at least one identifier field, such as **Serial number**, **Asset tag**, or **MAC address**.

Role required: sn\_eam.enterprise\_admin or sn\_eam.asset\_manager

## About this task

Creating enterprise asset records manually is time consuming and can lead to errors. Use ASN to reduce the risk of shipments going missing or misplaced so that you can increase inventory accuracy.

-   **Unique identifiers for enterprise assets**

    When you create an enterprise asset record, you can associate the asset with a model category that's linked to a CI class with identification rules defined for identifier fields like **Asset tag**, **Serial number**, and **MAC address**. These identification rules help uniquely identify each asset through the required identifier fields so that you can maintain accurate asset records. You can define identification rules for a CI class in the CMDB Identification and Reconciliation engine \(IRE\). For more information about identification rules, see [Identification rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_IdentificationRules.md) and [Create a CI identification rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_CreateCIIdentificationRule.md).

    You must specify the value for at least one required identifier field in the ASN template. If any of the following scenarios occur, you must specify the value for the **Serial number** field:

    -   The asset is associated with a model category that is not linked to any CI class.
    -   The asset is associated with a model category that is linked to a CI class without any identification rules.
    -   The IRE is turned off.
    **Note:** Consider the following when specifying values for the required identifier fields:

    -   Each enterprise asset that is associated with the same model category must have a unique value for each identifier field.
    -   Specifying the values for the identifier fields is optional for enterprise assets in the Build or On order state.

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Asset Workspace**.

2.  From the Enterprise Asset Workspace, open the Procurement view.

3.  In the Procurement view, select the **Advanced shipment** tab.

4.  Select **New**.

    The Create New Shipment Notification Upload form opens.

5.  Enter a name for the ASN in the **Name** field.

6.  Select **Attach File** to upload the ASN template \(.xlxs\) that your asset vendor completed.

    **Note:** If you don't already have the ASN template for your asset vendor to complete, select **Download template** to download the template.

    The ASN template includes fields such as:

    -   **PO number**: Purchase order number for the enterprise asset.
    -   **Model number**: Model number of the product.
    -   **Serial number**: Unique identifier for the enterprise asset.
    -   **Asset tag**: Alphanumeric tag that your organization assigns to track the enterprise asset.
    -   **Quantity**: Number of units for consumable enterprise assets. For non-consumable enterprise assets, the quantity is automatically set to 1.
    -   **Carrier**: Name of the shipping carrier.
    -   **Tracking number**: Tracking number for enterprise assets that are in transit.
    **Note:** Starting with the Yokohama release, the ASN template includes the **MAC address** field. After a successful import, the MAC addresses that you provide in the template are added to the **MAC address** \[mac\_addr\] field in the Asset \[alm\_asset\] table.

    Starting with the Zurich release, the ASN template includes the **OT entity** field. When this field is set to **TRUE** for hardware models, it creates OT hardware assets in the OT Asset Workspace.

    **Note:** Consider the following when completing the ASN template:

    -   Use the `month/date/year` format for the **Ship date**, **Order date**, and **Warranty end date** fields. Invalid ship dates and order dates log as errors. However, the Enterprise Asset Management application still creates corresponding enterprise asset records.
    -   The Enterprise Asset Management application doesn't create records for the following enterprise assets:
        -   Enterprise assets that are associated with enterprise models in the Build state.
        -   User-assembled enterprise assets.
        -   Enterprise assets that are associated with software models.
        -   The asset tracking strategy of the associated enterprise model is set to **Don't create asset**.
    -   The purchase order number of each enterprise asset helps the Enterprise Asset Management application determine whether to create a corresponding enterprise asset record and link that record to a purchase order.
        -   If the purchase order number for an enterprise asset matches a valid purchase order, the application creates a corresponding record with a link to that purchase order. However, if the purchase order belongs to a different domain or is in a state other than Ordered or Pending Delivery, the Enterprise Asset Management application doesn't create a corresponding enterprise asset record.
        -   If the purchase order number for an enterprise asset doesn't match a valid purchase order, the application creates a corresponding enterprise asset record without a link to a purchase order.
    After the template uploads successfully, the template name appears in the **File** field.

7.  Select **Import**.

    The Enterprise Asset Management application performs a validation check on the uploaded template. After the template is validated successfully, the import process begins. The import process consists of the following stages:

    1.  The import initiates. The **Status** field of the ASN changes from **Draft** to **Pending**.
    2.  The Enterprise Asset Management application processes the data in the template. The **Status** field changes to **Extracting Rows**.
    3.  The Enterprise Asset Management application imports the data into your ServiceNow instance. The **Status** field changes to **Importing**.
    4.  The import finalizes. The **Status** field changes based on the outcome of the import:
        -   If the import completed with or without any errors, the **Status** field changes to **Completed**.
        -   If the import could not be completed, the **Status** field changes to **Failed**.
    After the import finalizes, the Shipment Upload Result section appears, summarizing the results of the import process. This summary displays the number of rows in the template that were inserted, ignored, and skipped.

8.  On the **Shipment Notification Upload Stagings** tab, verify the import state of each row in the uploaded ASN template.

    Each row has one of the following import states:

    -   **Inserted**: Indicates that the row passed all validation checks and was considered for asset creation.
    -   **Ignored**: Indicates that the row failed one or more validation checks and was excluded from asset creation. You can view all error details in the **Comment** field of each ignored row.

## Result

The Enterprise Asset Management application creates an enterprise asset record for each row that passed all validation checks and imported successfully. The application applies the following updates to each record, as applicable:

-   Each record is automatically set to the In Transit state.
-   Records for consumable enterprise assets are automatically updated with the quantity specified in the uploaded ASN template.
-   If the purchase order number in a row matches a valid purchase order, the corresponding enterprise asset record links to that purchase order. The status of the purchase order is also updated to **Pending Delivery**.

## What to do next

If any rows failed one or more validation checks, resolve all identified errors by updating the ASN template accordingly. Create another ASN to import data from the updated template.

**Note:** If you import data from an updated template, the Enterprise Asset Management application doesn't create duplicate records for any serialized enterprise assets. However, the application can create duplicate records for consumables.

**Parent Topic:**[Create and manage enterprise assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/create-manage-enterprise-assets.md)

