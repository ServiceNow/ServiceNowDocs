---
title: Automatic expense line creation
description: You can automatically create expense lines to facilitate the accurate reporting of expenses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/expense-line/c\_CreateExpenseLinesAutomatically.html
release: brazil
product: Expense Line
classification: expense-line
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Expense lines and expense allocations, Expense Line, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Automatic expense line creation

You can automatically create expense lines to facilitate the accurate reporting of expenses.

If enabled, the following processes generate expense lines automatically.

-   Active CI rate cards are processed monthly to generate expense lines for each CI in the rate card. If a CI relationship is changed, existing expense lines are not affected. Changes are reflected in the next scheduled expense line.
-   Active distribution costs are processed monthly to generate expense lines based on distribution rule targets.
-   Closed tasks on task rate cards are processed to generate expense lines.

Expense lines can also be imported from external systems or generated from scripts. To generate an expense from a server-side script, use the ExpenseLine API.

**Parent Topic:**[Expense lines and expense allocations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/expense-line/c_ExpenseLinesAndAllocations.md)

**Related topics**  


[Create an allocation rule]()

[Create expense lines manually]()

[Delete an expense line]()

[Create a sample allocation rule]()

[Use a scripted allocation]()

[Create or edit a CI relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_CreateCIRelationship.md)

