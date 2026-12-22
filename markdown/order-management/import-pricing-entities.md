---
title: Import pricing entities
description: Import pricing entities to a target instance by using the ServiceNow Platform import function.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/import-pricing-entities.html
release: brazil
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 3
breadcrumb: [Exporting and importing pricing entities, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Import pricing entities

Import pricing entities to a target instance by using the ServiceNow Platform import function.

## Before you begin

Before you start, check your target instance and verify that certain required entities have been imported. For example, the product offerings and product offering catalogs associated with your pricing entities must have been previously imported to your target instance. Similarly, if you're importing price list lines or cost book lines, the price list or cost book for those lines must have been previously imported to your target instance. And if you're importing a new price list matrix, your admin must have imported the associated decision table to your target instance in a named update set.

If you're importing an attribute adjustment, verify the following before you start:

-   The update set that contains the attribute adjustment rule is committed on the target instance.
-   The characteristics and characteristic options that the rule uses are imported. The import finds the rule by its sys\_id, so the rule must exist on the target instance first.

The application scope must be set to Price Management. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

You can't create or update price lists or price list lines with a transform map in another application scope, such as Global. Both tables allow only delete access from other scopes. Use the Pricing Import Data Source instead.

Role required: sn\_csm\_pricing.pricelist\_administrator

## Procedure

1.  Go to the target instance where you want to import the pricing data.

2.  Start the import process.

    -   To import pricing entities, navigate to **All** &gt; **Pricing** &gt; **Export/Import** &gt; **Import**.
    -   To import context rules, navigate to **All** &gt; **Context Rule Management** &gt; **Import**.
    The record for the Pricing Import Data Source opens. Alternatively, you can access this record by navigating to **All** &gt; **Platform Analytics Administration** &gt; **System Import Sets** &gt; **Administration** &gt; **Data Sources** and entering `Pricing Import Data Source` in the **Name** field.

3.  Attach the JSON file by selecting the **Attachments** \[Omitted image "paperclip-fill-24.svg"\] Alt text: icon in the header bar.

    The Import Data Source pop-up opens.

4.  Select **Choose file** and select the JSON file you want to import.

5.  When the file is uploaded, close the Attachments pop-up.

6.  Under Related Links, select **Load All Records**.

    The data from the imported file loads, and a Progress bar opens showing the imported job. The imported data is loaded into the import set temporary table sn\_csm\_pricing\_import\_data\_source or sn\_csm\_ctxrul\_mgt\_import\_data\_source if you're importing context rules.

    **Note:** During the import of a pricing matrix on the target instance, an import post script associates the reference entities in the decision table that was imported in an update set to the appropriate pricing matrix. During the import of an attribute adjustment, the decision rows and the product characteristics of the attribute adjustment are updated to the sys\_ids of the matching characteristic options on the target instance.

7.  In the Next steps section, select **Run Robust Transform**, then select **Transform**.

    The progress bar shows the transform status. When the transform is complete, the imported data is loaded into the appropriate pricing tables.

8.  In the Next steps section, select the import set link to view the resulting import set.

    The imported data is available in the appropriate tables.

9.  In the Import Set record, open the **Import Log** tab to check for any errors and verify that the transform was completed successfully.

10. If you imported attribute adjustments, verify that each one refers to the right price list line.

    1.  Open the attribute adjustment by its Code.

        The target instance assigns a new number.

    2.  Check the **Price list line** field.

        If the field looks empty, open the price list line and check its name. The field shows the name of the line, so a line without a name looks empty even when it's set.

11. Verify that you can edit the attribute adjustment rule.

    1.  Select **Edit Rule** to open the decision table in Workflow Studio.

    2.  In a decision row, open the value list for each characteristic input and check that it lists the characteristic options.

    3.  If the value list is empty, update the reference qualifier of the input with the target sys\_ids of the characteristic and its options, then save the decision table.


## What to do next

Certain imported pricing entities, such as price lists, cost books, and attribute adjustments, are in the draft state in the target instance. To make the imported entities active in the instance, publish them.

