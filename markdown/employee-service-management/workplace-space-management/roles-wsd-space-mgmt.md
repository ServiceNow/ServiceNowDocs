---
title: User roles for Space Planning in Workplace Space Management Workplace Space Management
description: Review the user roles in Workplace Space Management and the tasks that each role can perform, from administering the application to viewing space scenarios in read-only mode.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/roles-wsd-space-mgmt.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [roles, sub-roles, space management admin, space manager, space planner, scenario reader]
breadcrumb: [Reference, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# User roles for Space Planning in Workplace Space Management Workplace Space Management

Review the user roles in Workplace Space Management and the tasks that each role can perform, from administering the application to viewing space scenarios in read-only mode.

Workplace Space Management provides the following roles. Each role gives users access to a different set of tasks, so you can assign users only the access that they need. A role can also contain other roles, called sub-roles. A user who has a role automatically gets the access of all of its sub-roles.

For the complete list of roles that are installed with the application, see [Components installed with Workplace Space Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/components-installed-with-wsd-space-mgmt.md).

<table id="table_wsm_roles_sub_roles"><thead><tr><th>

Role

</th><th>

Role name

</th><th>

What the role can do

</th><th>

Sub-roles

</th></tr></thead><tbody><tr><td>

Space Management Admin

</td><td>

`sn_wsd_spcmgmt.admin`

</td><td>

Has full, unrestricted access to the entire application. Can configure the application and perform tasks that require any of the other space management roles.

</td><td>

`sn_wsd_spcmgmt.manager`

</td></tr><tr><td>

Workplace Space Manager

</td><td>

`sn_wsd_spcmgmt.manager`

</td><td>

Oversees day-to-day workspace operations, strategic allocations, utilization reviews, and overall space effectiveness. Doesn't need administrator permissions.

</td><td>

None

</td></tr><tr><td>

Workplace Space Planner

</td><td>

`sn_wsd_spcmgmt.space_planner`

</td><td>

Drafts layout scenarios, previews floor changes, and deploys office redesigns or move plans.

</td><td>

-   `sn_wsd_core.task_reader`
-   `sn_wsd_move.reader`
-   `sn_wsd_core.profile_writer`
-   `sn_wsd_central.workspace_user`
-   `view_changer`
-   `sn_wsd_spcmgmt.manager`
-   `sn_wsd_core.location_writer`

</td></tr><tr><td>

Scenario Reader

</td><td>

`sn_wsd_spcmgmt.scenario_reader`

</td><td>

Has read-only access. Stakeholders and department heads can view proposed floor plans and space scenarios but can't edit them.

</td><td>

-   `sn_wsd_central.workspace_user`
-   `sn_wsd_case.case_reader`
-   `sn_wsd_core.location_reader`

</td></tr></tbody>
</table>**Parent Topic:**[Workplace Space Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/workplace-space-mgmt-references.md)

**Related topics**  


[Allocation types and their impact]()

[Components installed with Workplace Space Management]()

[Properties installed with Workplace Space Management]()

[View by Configuration form]()

[KPI Configuration form]()

[Default KPIs installed with Workplace Space Management]()

