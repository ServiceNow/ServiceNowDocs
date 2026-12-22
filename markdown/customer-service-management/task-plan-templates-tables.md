---
title: Task Plan Templates tables
description: The Task Plan Templates application includes tables that store task plan templates and their template items, conditions, dependencies, document references, executions, access grants, categories, and configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/task-plan-templates-tables.html
release: brazil
topic_type: concept
last_updated: "2026-09-04"
reading_time_minutes: 3
breadcrumb: [Task Plan Templates, Case management, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Task Plan Templates tables

The Task Plan Templates application includes tables that store task plan templates and their template items, conditions, dependencies, document references, executions, access grants, categories, and configurations.

The Task Plan Templates application includes the following tables.

<table id="table_k3h_r5w_lfc"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Task Plan Template\[sn\_task\_plan\_template\]

</td><td>

Stores task plan template records. A task plan template defines the plan to create the associated template items, such as case tasks and child cases.

A task plan template is a collection of independent template items which can be applied manually or automatically to an existing entity such as a case.

</td></tr><tr><td>

Template Item\[sn\_task\_plan\_template\_item\]

</td><td>

Stores template item records.Template items are the tasks or the records that are created when you apply a task plan template.

A task plan template can have multiple template items and template items can have child template items. This structure enables you to define a hierarchy of parent and child records of any task type.

You can add attachments to a template item. The attachments are available on the tasks and records created from the template item when the task plan template is applied to a case.

</td></tr><tr><td>

Template Item Condition\[sn\_task\_plan\_template\_item\_condition\]

</td><td>

Stores template item condition records.You can add conditions to a template item that determines when a template item is applicable.

</td></tr><tr><td>

Task Plan Template Dependency\[sn\_task\_plan\_template\_dependency\]

</td><td>

Stores the dependency definitions between template items.Each record includes the predecessor, the successor, the dependency type, the minimum and maximum lag times, and the assignment criteria.

</td></tr><tr><td>

Task Plan Template Document\[sn\_task\_plan\_template\_document\]

</td><td>

Stores the document references added to template items.When a task plan template generates records, each generated record receives the document references of its source template item.

</td></tr><tr><td>

Task Plan Template Execution\[sn\_task\_plan\_template\_execution\]

</td><td>

Stores a record each time a task plan template is applied.Each record tracks the status of the template application and any errors for the template items.

</td></tr><tr><td>

Task Plan Template Access\[sn\_task\_plan\_template\_access\]

</td><td>

Stores the access granted to a task plan template.Each record grants access to a user, a group, a business organization, or business organizations that match organization criteria. For business organizations, you can also specify a member type.

</td></tr><tr><td>

Task Plan Category\[sn\_task\_plan\_category\]

</td><td>

Stores the categories that you can use to group task plan templates.Each category has a name, a description, and an active status.

</td></tr><tr><td>

Task Plan Template Category\[sn\_task\_plan\_template\_category\]

</td><td>

Stores the associations between task plan templates and categories.A task plan template can belong to more than one category. You add categories to a template from the Task Plan Template Categories related list on the Task Plan Template form.

</td></tr><tr><td>

Task Plan Template Configuration\[sn\_task\_plan\_config\]

</td><td>

Stores task plan template configurations.A configuration prefills field values on the task plan templates that are created from it.

</td></tr><tr><td>

Task Plan Configuration Category\[sn\_task\_plan\_config\_category\]

</td><td>

Stores the associations between task plan template configurations and categories.

</td></tr><tr><td>

Template Item Configuration\[sn\_task\_plan\_template\_item\_config\]

</td><td>

Stores template item configurations.A template item configuration prefills field values on the template items that are created from it.

</td></tr><tr><td>

Task Plan Feature\[sn\_task\_plan\_feature\]

</td><td>

Stores the features that can be added to task plan templates and template items, such as dependencies and document references.Each feature record identifies the table that stores the records for that feature. The application uses this table internally.

</td></tr><tr><td>

Task Plan Template Feature\[sn\_task\_plan\_template\_feature\]

</td><td>

Base table for the feature records that are added to a task plan template or a template item.The Task Plan Template Dependency \[sn\_task\_plan\_template\_dependency\] and Task Plan Template Document \[sn\_task\_plan\_template\_document\] tables extend this table.

</td></tr></tbody>
</table>**Related topics**  


[Task Plan Template form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/task-plan-template-form.md)

[Template item form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/task-plan-template-item-form.md)

[Template item condition form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/task-plan-template-item-condition-form.md)

