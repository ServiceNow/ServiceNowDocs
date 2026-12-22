---
title: Create an allocation rule
description: Expense allocation rules enable you to associate expenses with an item, such as a user, group, or department.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/expense-line/t\_CreateAnAllocationRule.html
release: brazil
product: Expense Line
classification: expense-line
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Expense lines and expense allocations, Expense Line, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an allocation rule

Expense allocation rules enable you to associate expenses with an item, such as a user, group, or department.

## Before you begin

To use expense allocation rules, activate [Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/r_CostManagement.md).

Role required: admin, financial\_mgmt\_admin, or financial\_mgmt\_user

## About this task

**Note:** Expense Allocations are generated through the out-of-the-box scheduled job, Process Expense Allocation.

## Procedure

1.  Navigate to **All** &gt; **Cost** &gt; **Administration** &gt; **Expense Allocation Rules**.

2.  Click **New**.

3.  Complete the form.

    |Field|Description|
    |-----|-----------|
    |Name|The allocation rule name.|
    |Table|The table to which the allocation rule is associated.|
    |Allocation field|The field on the table to populate with the expense allocation.|
    |Inherited|Check box that indicates whether the expense allocation is inherited.|
    |Active|Check box that indicates whether the expense allocation is available to use.|
    |Percentage|The percentage of the expense line allocated to the table and field combination. Not available if the **Advanced** check box is selected.|
    |Summary type|The expense allocation category: **Grow Business**, **Run Business**, or **Transform Business**. Categorizing expense allocations can be useful for reporting.|
    |Condition|The condition under which the expense allocation is applied. Not available if the **Advanced** check box is selected.|
    |Advanced|Check box that indicates whether to display the **Script** field.|
    |Script|The script field that determines expense allocations. This field is only available if the **Advanced** check box is selected.|

4.  Click **Submit**.


**Parent Topic:**[Expense lines and expense allocations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/expense-line/c_ExpenseLinesAndAllocations.md)

**Related topics**  


[Automatic expense line creation]()

[Create expense lines manually]()

[Delete an expense line]()

[Create a sample allocation rule]()

[Use a scripted allocation]()

[Condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_ConditionBuilder.md)

