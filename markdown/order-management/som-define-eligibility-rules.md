---
title: Define product eligibility rules in a product eligibility matrix
description: Define product eligibility rules by using the Product Offering Catalog Eligibility, Product Offering Category Eligibility, or Product Offering Eligibility Matrix.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-define-eligibility-rules.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configuring product offer eligibility, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Define product eligibility rules in a product eligibility matrix

Define product eligibility rules by using the Product Offering Catalog Eligibility, Product Offering Category Eligibility, or Product Offering Eligibility Matrix.

## Before you begin

[Create the rule entity filters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-rule-entity-filter.md) and define any new [custom context variables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-context-variable.md) needed to define the eligibility rules.

The Product and Pricing Rules plugin \(com.sn\_csm\_price\_mtrx\) is installed.

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

When you define eligibility rules, consider the two modes for determining eligibility:

-   Ineligible: Determine all the catalogs, categories, and product offers that are considered ineligible by default, then set your eligibility rules as needed.
-   Eligible: Determine all the catalogs, categories, and product offers that are considered eligible by default, then set your ineligibility rules as needed.

Use the **Default result** row of the decision table for the product eligibility matrix to control the default mode.

The November 2024 release provides Version 2 of the product eligibility matrices, which now support eligibility rules based on transaction line attributes. You can also use service location context variables to set product eligibility rules for service locations: Service City, Service State, Service Country, and Service Zip.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Context Rule Management** &gt; **Rule Matrices**.

4.  Select the product eligibility matrix for the rule to be defined.

    -   To set the eligibility rules for a product catalog, select the Product Offering Catalog Eligibility Matrix.
    -   To set the eligibility rules for a product category, select the Product Offering Category Eligibility Matrix.
    -   To set the eligibility rules for a product offering, select the Product Offering Eligibility Matrix.
5.  Select **Edit Rule**.

    The Decision Table for the selected eligibility matrix opens in Workflow Studio and shows the inputs and the decision table for setting the conditions that control the eligibility.

6.  In the decision table, set the rule to control the eligibility.

    1.  In the **Default result** row in the decision table, review the eligibility mode being used and update it if needed.

    2.  Select **Add new decision row**.

    3.  In the row, select the column for the input \(context variable\) to be applied, such as the Billing State or Account.

    4.  In the **Active** column, set the value to true.

    5.  In the Results section, under the **Eligibility Result** column, select the eligibility state to be applied, for example Ineligible or Eligible.

    6.  Under the **Rule Entity Filter** column, select the filter to be applied.

7.  Select **Save**.

    Review the **Validation Status** and **Validation Messages** columns to see if you're missing mandatory inputs, outputs or other information. If so, enter the appropriate information and select **Save**.

    The filtered product entity \(product catalog, category, or offering\) is displayed or hidden to sales and order agents, depending on the filter.


**Parent Topic:**[Configuring product offer eligibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-sales-eligibility.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

