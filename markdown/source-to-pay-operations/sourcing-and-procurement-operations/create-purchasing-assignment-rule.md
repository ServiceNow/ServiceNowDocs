---
title: Create a purchasing assignment rule
description: Automatically assign a sourcing request, negotiation, or purchase requisition to a procurement specialist user or a task fulfiller’s group based on pre-defined conditions by using a purchasing assignment rule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/create-purchasing-assignment-rule.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 2
breadcrumb: [Sourcing and Purchasing Automation, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Create a purchasing assignment rule

Automatically assign a sourcing request, negotiation, or purchase requisition to a procurement specialist user or a task fulfiller’s group based on pre-defined conditions by using a purchasing assignment rule.

## Before you begin

To create a purchasing assignment rule, you must have set up your product catalog \(with the necessary product categories, product models, and supplier products\) and should be able to raise a purchase request. For more information on how to set up your product catalog, see [Create a product category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/create-product-model-categories.md), [Create a product model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/create-product-models.md), and [Add a supplier product](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/add-supplier-product.md). You should have also set up user attributes on the sys\_user record appropriately.

Role required: sn\_shop.procurement\_administrator

## About this task

You can create a purchasing assignment rule to route sourcing requests, negotiations, or purchase requisitions to an individual or group, from the Sourcing and Purchasing Automation module.

## Procedure

1.  Navigate to **All** &gt; **Sourcing and Purchasing Automation** &gt; **Administration ** &gt; **Purchasing Assignment Rules **.

2.  Select **New**.

3.  On the form, fill in the fields.

    \[Omitted image "create\_assignment\_rule.png"\] Alt text: Assignment rule.

    |Field|Description|
    |-----|-----------|
    |Name|The name you assign to the assignment rule.|
    |Application|The application containing this record. In this case, it displays the default application, which is Sourcing and Procurement Operations.|
    |Active|Option to decide if this rule is in use.|

4.  Select the **Applies To** tab and fill in the fields.

    \[Omitted image "create\_assignment\_rule\_appliesto.png"\] Alt text: Assignment rule.

<table id="table_ysk_5rb_glb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table

</td><td>

Name of the table for which conditions must be set.

</td></tr><tr><td>

Conditions

</td><td>

Combination of conditions that must be met before the task is assigned to a user or group. You must add at least one filter condition, select a field type, and specify a value, for the condition to be set.

 **Note:**

The rule is applied only if the task is not already assigned to another user or group.

Negotiations are assigned by default to the user who creates them. When a negotiation is created from the sourcing intake playbook, the creating user is System, so **Assigned to** is set to System and a purchasing assignment rule is not applied to the negotiation. You can assign the negotiation to a user or group by updating the **Assigned to** or **Assignment group** field on the negotiation record.

</td></tr></tbody>
</table>5.  Select the **Assign To** tab and fill in the fields.

    \[Omitted image "create\_assignment\_rule\_assignto.png"\] Alt text: Assignment rule.

    |Field|Description|
    |-----|-----------|
    |User|The user to whom the task is assigned.|
    |Group|The group to which the task is assigned.|

6.  Select the **Script** tab and fill in the fields.

    \[Omitted image "create\_assignment\_rule\_script.png"\] Alt text: Assignment rule.

    |Field|Description|
    |-----|-----------|
    |Script|A script to further customize the assignment rule. Scripts provide access to the current pool of variables.|

7.  Select **Submit**.


**Parent Topic:**[Sourcing and Purchasing Automation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-experience-workflow.md)

