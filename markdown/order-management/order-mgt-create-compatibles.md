---
title: Add compatibles and publish a compatibility rule
description: Add one or more compatibles to a compatibility rule to define the target specifications that the source specification requires or excludes, and then publish the rule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-create-compatibles.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Compatibility rules, Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add compatibles and publish a compatibility rule

Add one or more compatibles to a compatibility rule to define the target specifications that the source specification requires or excludes, and then publish the rule.

## Before you begin

Create a compatibility rule in the Draft state. You can add or change compatibles only while the rule is in the Draft state. To learn more, see [Create a compatibility rule with source conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-compatibility-rules.md).

Role required: sn\_prd\_pm.product\_catalog\_manager, sn\_prd\_pm\_adv.catalog\_creator

## About this task

A compatible defines a target specification that the source specification of the rule requires or excludes. A rule must have at least one compatible before you can publish it.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Rules** &gt; **Compatibility Rule**.

4.  In the Compatibility Rule list, select the compatibility rule that you want to create a compatible for.

5.  Select the **Compatibles** tab.

6.  Select **New**, and then fill in the fields in the Compatibles section.

<table id="table_db1_lb1_stb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the compatible.

</td></tr><tr><td>

Compatibility rule

</td><td>

Compatibility rule that the compatible belongs to. This field is automatically set to the rule that you opened.

</td></tr><tr><td>

Rule

</td><td>

Read-only name that is filled in automatically after you save the compatible, for example, Compatible rule for Mobile Plan.

</td></tr><tr><td>

Description

</td><td>

Description of the compatible.

</td></tr><tr><td>

Relationship type

</td><td>

Relationship between the source specification and the target specification. Available options include:-   Requires: An item of the source specification must be ordered with the target specification. This is the default option.
-   Excludes: An item of the source specification can't be ordered with the target specification.


</td></tr><tr><td>

Min quantity

</td><td>

Minimum number of items of the target specification that are required with the source specification. The value must be 1 or more. The default is 1.

</td></tr><tr><td>

Max quantity

</td><td>

Maximum number of items of the target specification that are allowed with the source specification. The value must be 1 or more and greater than or equal to the Min quantity value. The default is 1.

</td></tr></tbody>
</table>7.  In the Target Specification section, define the target specification.

    1.  In the **Specification** field, select the product, service, or resource specification.

        Each target specification can be used only once in a rule, and it can't be the same as the source specification of the rule. When the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property is set to true, you can't save a compatible if the source specification of the rule still has compatibility rules created without the condition builder; delete those existing rule configurations first, otherwise the compatible isn't saved and a message id displayed.

    2.  In the Available columns list, select the characteristics that you want to use in the target conditions.

8.  Select **Save**.

    The **Rule** field is filled in, and a Conditions section appears for the target specification.

9.  In the Conditions section, build one or more conditions on the selected characteristics of the target specification.

    1.  In the **Select field** list, select a characteristic.

    2.  In the **Select operator** list, select an operator, such as **is**, **is not**, or **is one of**.

    3.  Select one or more characteristic options as the value.

    4.  To add another condition, select **and** or **or**.

    5.  To add a separate group of conditions, select **New condition set**.

10. Select **Save**.

11. Select the **Details** subtab to return to the compatibility rule.

    The compatible opens in its own subtab next to the subtab of the rule.

12. To add more compatibles, repeat the previous steps from the **Compatibles** tab.

13. In the **Details** subtab of the compatibility rule, select **Publish**.

    If the rule has no compatibles, publishing fails and a message appears.

14. In the confirmation dialog, select **OK**.

    You can't change the rule after you publish it.


## Result

The state of the rule changes to Published, and the form becomes read-only. The **Archive** button replaces the **Publish** and **Save** buttons. Only published rules are used in order capture and fulfillment.

**Parent Topic:**[Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md)

