---
title: Create a clone preserver
description: Create clone preservers to protect specific data on the target instance from being overwritten during a clone operation. Preservers enable you to retain existing target data while cloning source data for other tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/create-new-clone-preserver.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [clone preserver, data preserver, preserve data, clone conditions, target instance]
breadcrumb: [Configure, Instance Clone, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Create a clone preserver

Create clone preservers to protect specific data on the target instance from being overwritten during a clone operation. Preservers enable you to retain existing target data while cloning source data for other tables.

## Before you begin

Role required: clone\_admin

Preserving large amounts of data can significantly increase your clone duration. When creating a preserver, use conditions to preserve only the data that you need. For more ways to reduce clone duration, see [General guidelines for optimizing your clone duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/clone-duration-optimization.md).

**Note:** If you have custom applications, you must also manually preserve unpublished application content separately.

**Warning:**

-   Create preservers on the source instance.
-   The table that you preserve must exist on both the source instance and the target instance.

## About this task

The **Preservers** tab displays a list of all available data preservers. Each preserver defines a table and optional conditions that protect specified data on the target instance from being overwritten during a clone.

## Procedure

1.  Navigate to **All** &gt; **Clone Admin Console** &gt; **Clone Home**.

2.  Select **Configuration** from the secondary navigation bar.

3.  Select **Preservers**.

4.  On the **Preservers** page, select **New**.

5.  Enter a descriptive label in the **Name** field to identify this preserver.

    Use a descriptive name that clearly identifies the table and its purpose. For example: `Firewall Devices CMDB` or `User Preferences Data`. This name appears in the Preservers list so you can find it quickly.

    **Note:** The data preserver must have a table selected before it can be submitted.

6.  Select the **Table** to be preserved.

7.  If the data being preserved is a UI property, select the **Theme** check box.

8.  Select **Set conditions** to filter which records the preserver retains.

    In the Set conditions dialog, select a field and an operator, enter a value, and then select **Set**. For example, to preserve only recent records, use the condition **\[Created\] \[on\] \[Last week\]**.

9.  Select **Save**.


## Result

The clone preserver is now active and protects the specified data from being overwritten during clone operations that target this instance.

## Preserve test results on a test instance

You refresh your test instance with a clone from production, and you want to keep the test results that are already on the test instance. In this example, the test results are stored in a sample custom table named `u_test_results_table`. Before creating the preserver, confirm that `u_test_results_table` exists on both the source instance and the target instance. On the source instance, create a preserver with the following settings:

-   **Name**: Test results
-   **Table**: `u_test_results_table`
-   **Condition**: \[Created\] \[on\] \[Last week\]

After the clone, the test results created in the last week are kept on the test instance.

## What to do next

To view all active preservers, return to the **Preservers** tab. To use this preserver in a clone request, it is automatically applied based on your clone profile configuration.

To change or delete a preserver, open it from the **Preservers** page and make your changes, or select **Delete** from the actions menu next to **Save**. You can't change or delete some default preservers.

