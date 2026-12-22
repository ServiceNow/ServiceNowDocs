---
title: Create robust transform definitions
description: Specify your own Robust Transform Engine \(RTE\) to transfer data from a source table to a target table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/system-import-sets/create-robust-transform-definitions.html
release: brazil
product: System Import Sets
classification: system-import-sets
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Robust Import Set Transformers, Import sets, Imports, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create robust transform definitions

Specify your own Robust Transform Engine \(RTE\) to transfer data from a source table to a target table.

## Before you begin

Role required: import\_transformer

## Procedure

1.  Navigate to **All** &gt; **System Import Sets** &gt; **Administration** &gt; **Robust Import Set Transformers**.

2.  Select an existing robust import set transformer, or click **New** to create a new robust import set transformer.

    For procedures, see [Create a robust import set transformer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/system-import-sets/create-robust-import-set-transformer.md).

3.  At the **Transformer Definition** field, click the search icon.

4.  On the Robust Transform Definitions window, click **New**.

5.  On the Robust Transformer Definition pop-up, select **ETL Definition**.

6.  Complete the form.

    |Field|Description|
    |-----|-----------|
    |Active|Selected if the robust transform engine is active. Deselected if the robust transform engine is not active.|
    |Description|A description of the robust transform engine.|
    |Application|Application scope for this record.|
    |Name|The name of the robust transform engine.|

7.  Click **Submit**.


