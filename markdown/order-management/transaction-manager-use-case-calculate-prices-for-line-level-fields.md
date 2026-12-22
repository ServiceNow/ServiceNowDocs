---
title: Calculate prices for line-level fields
description: ServiceNow Quote Experience can apply rules to line-level fields that dynamically calculate prices according to changes to the field, such as when products are added or removed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/transaction-manager-use-case-calculate-prices-for-line-level-fields.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 4
breadcrumb: [ServiceNow Quote Experience: Use cases, ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Calculate prices for line-level fields

ServiceNow Quote Experience can apply rules to line-level fields that dynamically calculate prices according to changes to the field, such as when products are added or removed.

## Before you begin

Role required: None

## About this task

In ServiceNow Quote Experience, rules can be applied to line-level fields to cover various price calculations relevant to selected products. These calculations adapt dynamically to changes, such as the addition or removal of products.

This use case involves three types of price calculations:

-   Annual List Price: The list price multiplied by the number of months chosen in the subscription period.
-   Unit Net: The price of a product after the discount amount has been deducted.
-   Extended Net: The unit net of the product multiplied by the quantity of the product.

## Procedure

1.  Create the custom fields required for your use case.

    Navigate to ServiceNow CPQ Admin &gt; Transaction &gt; Associated Fields. For detailed steps on creating fields, see [Quote transaction fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-tm-fields.md).

    The following fields are used in this example:

    -   **Start Date**

        Custom header \(dateTime type\) field that stores the subscription start date.

    -   **End Date**

        Custom header field \(dateTime type\) that stores the subscription end date.

    -   **Subscription Term \(Months\)**

        Custom header \(Number type\) field that calculates the difference between the start date and end date, displaying the subscription term. For detailed steps on DateTime field calculations, see [Date and time field fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-tm-date-time-field-behavior.md).

    -   **Target Line Item Discount**

        Custom header \(Number type\) field where users select the discount rate.

    -   **Quantity**

        Line-level system field specifying the quantity of the product chosen.

    -   **List Price**

        Line-level system field specifying the product's price.

    -   **Discount Percent**

        Line-level system field storing the discount rate. This field is automatically populated with the value selected in the **Target Line Item Discount** field using a rule.

    -   **Annual List Price**

        Custom transaction line level field \(Number type\) used to store results of price calculations for annual list price.

    -   **Unit Net**

        System field labeled as "Net Price" in the system but renamed "Unit Net" by layout definition. This field stores results of price calculations.

    -   **Extended Net**

        System field that stores the total unit net price for the product in the line entry.

    \[Omitted image "cpq-txn-mgr-use-case-calc-prices-custom-fields.jpeg"\] Alt text: Steps to Configure Line-Level Price Calculations

2.  Add the configured fields to the appropriate layout for visibility.

    For detailed steps, see [Set up layouts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/layout_csv_101.md).

3.  Create the following three rules.

    -   Calculate Annual List Price
    -   Calculate Unit Net Price
    -   Calculate Extended Net Price
    1.  In **Related Rules**, select **New Rule**.

    2.  Enter the name of the rule and select **Transaction Line** as the rule type.

    3.  Select **Save**.

    \[Omitted image "cpq-txn-mgr-use-case-calc-prices-new-rule.jpeg"\] Alt text: Steps to Configure Line-Level Price Calculations

4.  Create and configure rule actions for each rule.

    1.  Select **Determination** as the action type for the rule.

    2.  Define the rule's conditions and action items.

    3.  Add the advanced script to perform the calculation for the Annual List Price rule.

        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-case-1.jpeg"\] Alt text: Steps to Configure Line-Level Price Calculations

    4.  Select **Save**.

    5.  Repeat the preceding substeps to configure the Unit Net and Extended Net rules.

        Unit Net rule configuration:

        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-case-2.jpeg"\] Alt text: Use Case 2 \(Unit Net\): Edit Net pricing calc

        Extended Net rule configuration:

        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-case-3.jpeg"\] Alt text: Use Case 3 \(Extended Net\): Edit Calculate annual extended net price

5.  Associate the rules to rule groupings.

    1.  Add a rule grouping for the stage in which the rules should run.

        On the Admin page, select **Rule Groupings**, then select **Add Rule Grouping**. Enter the variable name as the stage \(for example, Draftstage\), then select **Save**.

        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-new-rule-grouping.png"\] Alt text: Edit Calculate annual extended net price

    2.  Associate the newly created rules.

        1.  Select **Associate**.
        2.  Select the name of the rule you created.
        3.  Select **Done**.
        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-associate-rule.png"\] Alt text: Edit Calculate annual extended net price

    3.  Link the rule grouping to the stage where the rules should run.

        On the transaction page, select **Stages**. Select **Draft**, and then select **Rule groupings**. Search for the new rule grouping, select it, and then select **Save**.

        \[Omitted image "cpq-txn-mgr-use-case-calc-prices-draft.png"\] Alt text: Edit Calculate annual extended net price

6.  Deploy the configured blueprint to make the rules active, and then test the implementation in the UI to confirm the scripts are working as expected.

    The following examples show the expected results:

    -   Annual List Price: Entering the start date and end date header fields auto-populates Annual List Price \(List Price × Subscription Term, for example, $2,500.00 × 4 Months 11 Days = $10,885.00\).
    -   Unit Net: Setting the target line item discount to 5% auto-populates the Unit Net price \(List Price − Discount/100 × List Price, for example, $2,500.00 − \(0.05 × $2,500.00\) = $2,375.00\).
    -   Extended Net: Setting the quantity of each entry auto-updates the Extended Net price \(Unit Net × Quantity, for example, $2,375.00 × 10 = $23,750.00\).
    [Final output](https://api.media.atlassian.com/file/0b8f679f-9b7c-4588-945d-7175d097d500/artifact/video_1280.mp4/binary/cdn?client=71a95134-cb5f-4d3c-a7e7-bf5197602cec&collection=contentId-1923481616&max-age=2592000&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI3MWE5NTEzNC1jYjVmLTRkM2MtYTdlNy1iZjUxOTc2MDJjZWMiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xOTIzNDgxNjE2IjpbInJlYWQiXX0sImV4cCI6MTc2MzQwMjI3MiwibmJmIjoxNzYzMzk5MzkyLCJhYUlkIjoiNzEyMDIwOmE3MmMwNDYwLWM0OWEtNDAyZS1iNWJjLWE5NWIxZjk4ZjMxNCJ9.j9CHqPDPWPN-towOqICAF484FBEZOzgkFg9upnWT7js)


**Parent Topic:**[ServiceNow Quote Experience: Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-use-cases.md)

