---
title: Create conditions that trigger approval workflows
description: Define one or more conditions that apply company policies, such as legal guidelines or pricing rules, to trigger an approval workflow. Also enable the Smart re-approval feature, which allows previous approvals to be used for a resubmitted approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-approval-trigger-conditions.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 5
breadcrumb: [Create an approval configuration, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create conditions that trigger approval workflows

Define one or more conditions that apply company policies, such as legal guidelines or pricing rules, to trigger an approval workflow. Also enable the Smart re-approval feature, which allows previous approvals to be used for a resubmitted approval.

## Before you begin

Before creating conditions, consider the business thresholds that determine when an approval is required, such as a quote discount percentage or a minimum deal size amount.

Verify that you have the associated items \(fields\) that represent the business thresholds in the entity table for the approval configuration, such as the Quote \[sn\_quote\_mgmt\_core\_quote\] table or through dynamic attributes defined in a Dynamic Schema. For more information on dynamic attributes, see [Dynamic Schema](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/dynamic-schema.md).

Conditions check the fields of the record being approved, such as the quote. They don't check the fields of quote line items.

**Note:** If you have the approval rule admin role, you can use scripts to specify approval conditions if the **Advanced condition** option is turned on. Only users with the approval rule admin role can enter scripted conditions.

Role required: sn\_adv\_appr\_mgmt.approval\_rule\_admin, sn\_adv\_appr\_mgmt.approval\_rule\_writer

## About this task

Use conditions to define company policies or guidelines for certain functional areas such as finance or legal departments. The advanced approval engine evaluates these conditions and if applicable, triggers the appropriate approval workflow.

Conditions are based on attributes for a Sales Customer Relationship Management entity or dynamic attributes defined in a Dynamic Schema. For example, quote attributes are derived from the Quote \[sn\_quote\_mgmt\_core\_quote\] table and can include items such as discount percentage, total quote value \(ACV or ARR\), total margin, payment terms, contract term length, country or geographic location, currency, product SKUs, customer risk flags, ramp pricing indicators, and custom fields.

**Note:** If you use the advanced condition feature, you can't enter conditions using the condition builder.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Advanced Approvals** &gt; **Approval Trigger Conditions**.

4.  In the **Name** field, enter the name for the conditions that trigger an approval.

    For example, if you want to trigger approvals for quotes that have low margins, you might name the condition `Low Margin Quote`.

5.  In **Approval configuration**, select the configuration for the Sales and Order Management entity, such as Quote.

    The Condition section opens for adding trigger conditions.

6.  If you don't want the trigger condition to be active, unselect the **Active** field.

    By default, the trigger condition is Active.

7.  In the **Description** field, enter a description of the condition.

    This field is required.

8.  In the Condition section, add one or more conditions that must be met to trigger approvals.

    Specify a condition by selecting the **Field** and **Operator**, and entering a value for the operator. For example, you can specify a condition that requires approvals when the quote discount is 20% or higher: **\[Discount percentage\] \[greater than or is\] \[20\]**

    For basic information on setting conditions, see [Condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_ConditionBuilder.md). For more information on the available operators, see [Operators available for filters and queries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/r_OpAvailableFiltersQueries.md).

9.  If you have the approval rule admin role and want to specify trigger conditions using scripts, turn on the **Advanced condition** field.

    The Condition section is replaced by the **Scripted condition** field. Use the JavaScript Syntax Editor to enter the script with the trigger conditions.

    The script receives `headerGr`, the record being evaluated, such as the quote, and `conditionGr`, this trigger condition. Set `answer` to `true` to start approvals for the approval rules that use this condition, or to `false` to skip them. The `answer` variable starts as `false`, so if the script doesn't set it, the rules are skipped.

    If the script fails with an error, the condition is treated as not met and no message appears in the approval preview. The error is written to the system log. Test the script and keep it short, because it runs each time approvals are previewed or requested.

10. For approval resubmissions, indicate whether approvals granted previously for an approval request can be used by selecting **Smart re-approval**.

    The Smart condition section opens for specifying any conditions that must be met for previous approvals to be reused for resubmitted approval requests. Smart re-approval is set for each trigger condition and is off by default.

11. In the Smart condition section, add one or more conditions for Smart approval resubmissions that must be met to control whether previous approvals can be reused for the approval request.

    The previous approval is reused when none of the fields in the trigger condition changed since the step was last approved. If a field changed, the previous approval is reused only if the record meets the Smart condition; otherwise, the step goes to the approvers again. A number field counts as changed only when its value increases. For example, to reuse the previous approval while the discount stays at 75% or less, add the condition **\[Discount percentage\] \[less than or is\] \[75\]**.

12. If you have the approval rule admin role and want to specify trigger smart conditions using scripts instead of using the condition builder, turn on the **Advanced smart condition** field.

    The Smart condition section is replaced by the **Scripted smart condition** field. Use the JavaScript Syntax Editor to enter the script with the conditions for re-approvals.

    The script receives `headerGr`, the record being evaluated, such as the quote, and `conditionGr`, this trigger condition. Set `answer` to `true` to reuse the previous approval, or to `false` to require approval again. The script runs only when a field captured at the last approval has changed. If no captured field has changed, the previous approval is reused without running the script.

13. Select **Save**.

    After you save, reopen the condition and check that each value in the condition was saved. A value that you're still typing when you save might not be saved.


## What to do next

[Create approval rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-rules.md).

