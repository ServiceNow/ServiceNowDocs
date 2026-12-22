---
title: Assignment rules module
description: The Assignment rules module allows you to automatically set a value in the assigned\_to and assignment\_group fields when a set of conditions occurs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/table-administration-and-data-management/c\_AssignmentRulesModule.html
release: brazil
product: Table Administration and Data Management
classification: table-administration-and-data-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Assignment rules, Working with Task table, Table admin, Tables and data, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Assignment rules module

The Assignment rules module allows you to automatically set a value in the assigned\_to and assignment\_group fields when a set of conditions occurs.

You can modify and create assignment rules by navigating to **All** &gt; **Routing and Assignment** &gt; **Assignment Rule**. An assignment rule must also meet these additional criteria to run:

-   The task record has been created or updated. Assignment rules do not apply to unsaved changes on a form.
-   The task record must be unassigned. The record cannot have an existing value for either the assigned\_to or assignment\_group fields. Assignment rules cannot overwrite existing assignments \(including assignments set by a default value or a previously run assignment rule\).
-   The assignment rule is the first rule that matches the table and conditions. If more than one assignment rule matches the conditions, only the rule with the lowest order value runs.

**Parent Topic:**[Defining assignment rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/table-administration-and-data-management/c_DefineAssignmentRules.md)

**Related topics**  


[Data lookup rules]()

[Precedence between data lookup, assignment, and business rules]()

[Workflow assignments]()

[Baseline assignment rules example]()

[Create an assignment rule]()

[Create an assignment data lookup rule]()

