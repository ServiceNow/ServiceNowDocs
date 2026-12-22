---
title: Create a matrix version
description: Create a version of a published price or product eligibility matrix when you need to update the matrix, for example to add or delete a context variable used in the price matrix.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-matrix-versions.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a matrix version

Create a version of a published price or product eligibility matrix when you need to update the matrix, for example to add or delete a context variable used in the price matrix.

## Before you begin

**Note:** If domain separation is enabled, each domain, including parent and child domains, can have one published rule matrix for each matrix type. For users in a domain, a domain-specific matrix is used instead of the global matrix. To edit the decision table of a matrix or create a version of it, your current domain must match the domain of the matrix.

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## About this task

You can create a version of a published pricing matrix \(Standard Price Adjustment Matrix, Price List Defaulting Matrix, Cost Book Defaulting Matrix, or Configuration Component Price Adjustment Matrix\) and a product eligibility matrix. When you publish the new matrix version, it becomes the active version and the previous version is retired. After creating the version, you update the decision table for the matrix, then save and publish the matrix.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Pricing Matrices**.

4.  In the Pricing Matrices list, select the matrix to be updated.

5.  In the Details tab for the matrix, select **Create new version**.

    The following changes occur:

    -   The new version of the matrix opens in another tab.
    -   The new version is in the Draft state and contains a copy of the decision table from the previous version. Its System defined value is false.
    -   The previous version stays in the Published state until you publish the new version. When you publish the new version, the State of the previous version changes to Retired, the previous version becomes inactive, and its end date is set.
6.  Change the matrix as needed.

    For example, if you're updating context variables used in the Standard Price Adjustment Matrix, you can add or delete context variables in the **Context variables** section of the matrix.

    **Note:** Context variables that you add to the matrix are added to the decision table as inputs automatically. You can't delete a context variable from the matrix while its decision table has rows. To delete the context variable, first delete the decision table rows.

7.  Select **Save**.

8.  Update the decision table for the matrix by selecting **Edit Rule**.

    Update the decision rows that the new version copied from the previous version. To edit many rows at once, you can export the decision table to Excel, update the file, and import it. For details, see [Manage decision tables in Excel.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/manage-decision-tables-ms-excel.md) If the decision table has more than 1,000 rows, the copy runs in the background. You can follow its status by selecting the **View progress** link.

9.  Select **Save** and then **Publish**.

    You can refresh the list of matrices to see the new matrix version.


