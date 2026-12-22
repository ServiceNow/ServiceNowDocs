---
title: Export pricing entities
description: Export pricing entities as a JSON file and save the file to your local download directory so that it can be imported to another ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/export-pricing-entities.html
release: brazil
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 2
breadcrumb: [Exporting and importing pricing entities, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Export pricing entities

Export pricing entities as a JSON file and save the file to your local download directory so that it can be imported to another ServiceNow instance.

## Before you begin

Before you export a pricing matrix with an updated decision table, ask your admin to export the named update set in the Price Management scope to the target instance.

Before you export an attribute adjustment, make sure that the following conditions are met:

-   The attribute adjustment is in the Published state. Attribute adjustments in the Draft state aren't exported.
-   Your admin has completed and exported the update set that contains the attribute adjustment rule. If the rule changed after the update set was exported, export the update set again.

Export and import Validation Definitions before Rule Matrix, similar to Context Variables. When you export Matrix Validations, the export also includes the Validation Definition.

Role required: sn\_csm\_pricing.pricelist\_administrator

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Export** &gt; **Export Entities**.

    The Export Entities list shows the previous export jobs.

4.  Start an export job by selecting **Export Hierarchy**.

    The Export Entities form opens in the Export-UI tab.

5.  From the **Entity Type** drop-down menu, select the pricing entity to be exported from your source instance.

    The pricing entities include: Rule Matrix, Matrix Validation, Validation Definition, Price List, Price List Line, Attribute Adjustment, Cost Book, Cost Book Line, Pricing Plan, Attribute Adjustment.

6.  Select the items that you want to export and then select **Export**.

    **Note:**

    -   Entities such as pricing matrices may have specific versions. Be sure to select a specific version of the entity to be exported and import that version to the target instance.
    -   For pricing matrices with updated decision tables that reference new product offerings, ask your admin to export the named update set that includes the updated decision tables.
    -   When you export an attribute adjustment, a map of its characteristic option sys\_ids to their Code values is saved on the attribute adjustment record on the source instance. You can view this information in the **Metadata sysid to code map** column on the Pricing - Attribute Adjustments list view. The pricing import on the target instance uses this map to update the rule.
7.  Give the export job a file name and description and select **Submit**.

    The export process begins and a message displays the catalog export ID.

8.  Find and view the exported JSON file by refreshing the **Export Entities** list and selecting the export job.

    The exported file appears in the **Attachments** pane.

9.  Select the attachment to download the exported file.

    The file is downloaded as a JSON file and saved to your local download directory.

10. Verify that the export includes all the records that you selected.

    In the export job, check the number of exported records.

    If an attribute adjustment is missing, open it, confirm that it's in the Published state, and export it again.


## What to do next

[Import pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-pricing-entities.md).

