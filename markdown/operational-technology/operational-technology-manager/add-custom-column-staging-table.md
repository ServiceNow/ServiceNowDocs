---
title: Add a custom column to the staging table
description: Add a custom column to the SG OT Excel Stagings \[sg\_ot\_excel\_staging\] table to store an additional value imported from the Microsoft Excel spreadsheet.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/add-custom-column-staging-table.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [staging table, custom column, dictionary entry]
breadcrumb: [Customizing the device import process, Configuring the Service Graph Connector for Microsoft Excel, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add a custom column to the staging table

Add a custom column to the SG OT Excel Stagings \[sg\_ot\_excel\_staging\] table to store an additional value imported from the Microsoft Excel spreadsheet.

## Before you begin

Role required: itil, personalize\_dictionary, and ot\_staging\_user

## Procedure

1.  Create a column in the SG OT Excel Staging table.

    1.  Navigate to **All** &gt; **System Definition** &gt; **Tables**.

    2.  Find and select the **SG OT Excel Staging** table record.

        **Note:** Use the filter conditions to help you locate the SG OT Excel Staging table record. For example, you can set a filter of **\[Label\] \[contains\] \[SG OT Excel\]**.

    3.  On the **Columns** tab, select **New**.

    4.  In the **Type** field, select **String**.

    5.  In the **Column label** field, enter a label for the new column.

        The **Column name** field value is generated from the column label.

    6.  In the **Max length** field, enter the maximum number of characters for the column.

        For example, `100`.

    7.  Select **Submit**.

    After refreshing the SG OT Excel Staging table record, the new column appears under the **Columns** tab.

2.  Add the column to the SG OT Excel Stagings list view.

    1.  Navigate to **All**.

    2.  In the **Filter** field, enter `sg_ot_excel_staging.list` then press the Enter key.

    3.  Select the Personalize List \[Omitted image "gear.png"\] Alt text: icon.

    4.  Under **Available**, locate and select the column you created.

    5.  Use the **Add** arrow to add the column to **Selected**.

    6.  Select **OK**.

        The column you created is now available in the SG OT Excel Stagings table.


## What to do next

Add a matching column to the SG-OT Excel Pre Import \[sn\_otsm\_sgc\_sg\_ot\_excel\_pre\_import\] table so the imported value has a source field to map from. For more information, see [Add a matching column to the pre-import table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/add-column-pre-import-table.md).

**Parent Topic:**[Customizing the device import process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/customizing-device-import-proces-sgc-excels.md)

