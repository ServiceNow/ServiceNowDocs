---
title: Create a compatibility rule with source conditions
description: Create a compatibility rule in the product catalog to define the horizontal relationships between your product, service, and resource specifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-compatibility-rules.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Compatibility rules, Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a compatibility rule with source conditions

Create a compatibility rule in the product catalog to define the horizontal relationships between your product, service, and resource specifications.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager, sn\_prd\_pm\_adv.catalog\_creator

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Rules** &gt; **Compatibility Rule**.

4.  Select **New**, and then fill in the fields in the Compatibility Rule section.

<table id="table_db1_lb1_stb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-assigned number for the compatibility rule.

</td></tr><tr><td>

Name

</td><td>

Name of the compatibility rule.

</td></tr><tr><td>

Description

</td><td>

Optional description of the compatibility rule.

</td></tr><tr><td>

State

</td><td>

State of the compatibility rule:-   **Draft \(Default\)**

Unpublished draft compatibility rule that is created when you fill in the fields and save the compatibility rule.

-   **Published**

Published compatibility rule that is created when you formally publish it after defining the source and target specifications for a product, service, or resource.

**Note:** Only published compatibility rules are considered for the order capture and fulfillment process.

-   **Archived**

Compatibility rule that is no longer used in the product catalog.

</td></tr><tr><td>

Rule

</td><td>

Read-only name that is filled in automatically after you save the rule, for example, Compatibility rule for Home Internet.

</td></tr></tbody>
</table>5.  In the Source Configuration section, in the **Specification** field, select the product, service, or resource specification that is the source of the rule.

6.  In the Available columns list, select the characteristics that you want to use in the rule conditions.

    The characteristics move to the Selected columns list. Some characteristics might be selected by default. Characteristics of type array aren't supported in conditions.

7.  Select **Save**.

    The **Rule** field is filled in, the Conditions section appears below the Source Configuration section, and the **Source Characteristics**, **Compatibility Rule Conditions**, and **Compatibles** tabs become available.

    If a Source Configuration tab appears instead of the Conditions section, the specification uses the older configuration. Define the source with characteristic and option pairs instead. For instructions, see [Define the source specifications in the compatibility rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-source-specifications.md).

8.  In the Conditions section, build one or more conditions on the selected characteristics.

    **Note:** Starting with the August 2025 release, how compatibility rules are configured can be controlled by the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property. When the property is set to `true`, the condition builder supports characteristics of type object. When the property is enabled, you can't create a compatibility rule with the condition builder for a specification that already has compatibility rules created without it. Delete those existing rule configurations first; otherwise, your save fails and a message appears.

    1.  In the **Select field** list, select a characteristic.

    2.  In the **Select operator** list, select an operator, such as **is**, **is not**, or **is one of**.

    3.  Select one or more characteristic options as the value.

    4.  To add another condition, select **and** or **or**.

    5.  To add a separate group of conditions, select **New condition set**.

9.  Select **Save**.


## What to do next

Create one or more compatibles for the rule, and then publish the rule. For instructions, see [Add compatibles and publish a compatibility rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-compatibles.md).

**Parent Topic:**[Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md)

