---
title: Add dataset records to an instance table
description: Add the records in a dataset to an instance table, for example to load recast data into a table on a sub-production instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-data-kit/add-records-to-table.html
release: brazil
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [add to instance table, insert with original sys\_ids, push to instance, Now Assist Data Kit]
breadcrumb: [Using AI Data Kit, AI Data Kit, Managing data for AI, Enable AI Experiences]
---

# Add dataset records to an instance table

Add the records in a dataset to an instance table, for example to load recast data into a table on a sub-production instance.

## Before you begin

Role required: sn\_data\_kit.admin

## About this task

Dataset records can be AI-generated or imported. To keep evaluation data separate from production data, add the records to tables on a sub-production instance.

If you pushed the dataset from another instance, you can insert the records with the sys\_ids of their source records. Any record whose sys\_id already exists in the table is skipped.

To keep the references between records, add the referenced records first, with their original sys\_ids. For example, to keep the **Assigned to** values on incidents, add the user records first, and then add the incidents. The page recommends this order for each reference field in the dataset. If you don't add the referenced records first, you can link the records manually later.

## Procedure

1.  Navigate to **All** &gt; **AI Data Kit** &gt; **Home**.

2.  In the An overview of your data assets section, on the **Datasets** tab, select the dataset.

3.  Select the arrow next to **Add to data collection**, and then select **Add to instance table**.

4.  In the **Target table** field, select the table to add the records to.

    When you select a table, the dataset columns are mapped to table columns automatically.

5.  To keep the sys\_ids of the source records, select the **Insert with original sys\_ids** check box.

    This check box is available only for datasets that were pushed from another instance.

6.  In the Map columns from dataset section, review the table column for each dataset column, and fix any flagged issues.

    To change a mapping, select a different table column from the list. For a complex column, such as work notes or comments, select **Add script**.

7.  Select **Add to table**.

    The records are added to the table. If you inserted the records with their original sys\_ids, a message shows how many records were skipped because their sys\_id already exists.


