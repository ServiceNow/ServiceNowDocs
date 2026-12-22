---
title: Components installed with Workplace Space Management
description: Several types of components are installed with the Workplace Space Management application, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/components-installed-with-wsd-space-mgmt.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 3
breadcrumb: [Reference, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Workplace Space Management

Several types of components are installed with the Workplace Space Management application, including tables and user roles.

Demo data is available for this feature.

## Roles installed with Workplace Space Management

<table id="table_rpj_13j_qpb"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

sn\_wsd\_spcmgmt.admin

</td><td>

As a Workplace Space Management admin, you can access the application completely and perform any task that requires other space management roles.

</td><td>

sn\_wsd\_spcmgmt.manager

</td></tr><tr><td>

sn\_wsd\_spcmgmt.manager

</td><td>

As a Workplace Space Manager, you can access the application completely and perform any task that requires other space management roles.

</td><td>

sn\_wsd\_spcmgmt.space\_planner

</td></tr><tr><td>

sn\_wsd\_spcmgmt.space\_planner

</td><td>

Workplace space planners can create and update spaces, manage allocations and scenarios, deploy scenarios, browse buildings and stack plans, and monitor KPIs, space capacity and unassigned counts.

</td><td>

-   sn\_wsd\_core.task\_reader
-   sn\_wsd\_move.reader
-   sn\_wsd\_core.profile\_writer
-   sn\_wsd\_central.workspace\_user
-   view\_changer
-   sn\_wsd\_core.location\_writer

</td></tr><tr><td>

sn\_wsd\_spcmgmt.scenario\_reader

</td><td>

As a workplace scenario reader, you can view scenarios in read-only mode.

</td><td>

-   sn\_wsd\_central.workspace\_user
-   sn\_wsd\_case.case\_reader
-   sn\_wsd\_core.location\_reader

</td></tr><tr><td>

sn\_wsd\_spcmgmt.schedule\_plan\_reader

</td><td>

As a Schedule Plan reader, you can view schedule plans in read-only mode.

</td><td>

None

</td></tr><tr><td>

sn\_wsd\_spcmgmt.schedule\_plan\_writer

</td><td>

As a Schedule Plan writer, you can create and edit schedule plans.

</td><td>

sn\_wsd\_spcmgmt.schedule\_plan\_reader

</td></tr><tr><td>

sn\_wsd\_spcmgmt.project\_owner

</td><td>

As a Project Owner, you can create and manage Schedule Plans.

</td><td>

-   sn\_wsd\_spcmgmt.schedule\_plan\_writer
-   sn\_wsd\_core.workplace\_user
-   sn\_wsd\_core.task\_reader
-   sn\_wsd\_core.profile\_reader
-   sn\_wsd\_core.location\_reader
-   sn\_wsd\_central.workspace\_user
-   sn\_wsd\_core.shift\_reader

</td></tr></tbody>
</table>## Tables installed with Workplace Space Management

**Note:** Neighborhood is moved from Workplace Space Management version 1.17.0 to Workplace Core version 2.23.2. For more information, see [Components installed with Workplace Core](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/components-installed-with-workplace-service-delivery.md).

<table id="table_t5k_1kj_qpb"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Allocation\[sn\_wsd\_spcmgmt\_location\_cc\_dept\_map\]

</td><td>

Stores information about all the cost centers and departments that are created in the application.

</td></tr><tr><td>

Workplace Location Status Tracker\[sn\_wsd\_spcmgmt\_location\_status\_tracker\]

</td><td>

Stores information about all the status changes of the locations.

</td></tr><tr><td>

Neighborhood\[sn\_wsd\_spcmgmt\_neighborhood\]

</td><td>

Stores information about a neighborhood allocated to a cost center, department, or group.This table is deprecated from Workplace Space Management version 1.17.0.

</td></tr><tr><td>

Neighborhood user assignment rule\[sn\_wsd\_spcmgmt\_neighborhood\_user\_assignment\]

</td><td>

Stores information about a neighborhood user assignment rule to create and add new users to a neighborhood.This table is deprecated from Workplace Space Management version 1.17.0.

</td></tr><tr><td>

Neighborhood space\[sn\_wsd\_spcmgmt\_neighborhood\_m2m\_space\]

</td><td>

Stores information about a neighborhood space.This table is deprecated from Workplace Space Management version 1.17.0.

</td></tr><tr><td>

View by Configuration\[sn\_wsd\_spcmgmt\_viewby\_configuration\]

</td><td>

Stores information about the view by configurations created for Scenario Planning or Building Overview.

</td></tr><tr><td>

Schedule Plan\[sn\_wsd\_spcmgmt\_schedule\_plan\]

</td><td>

Stores information such as the start date, the end date, and the selected schedule for Schedule Plans.

</td></tr><tr><td>

Schedule Plan Space\[sn\_wsd\_spcmgmt\_schedule\_plan\_space\]

</td><td>

Stores information about the workspaces selected for Schedule Plans.

</td></tr><tr><td>

Schedule Plan User\[sn\_wsd\_spcmgmt\_schedule\_plan\_user\]

</td><td>

Stores information about the users selected for Schedule Plans.

</td></tr><tr><td>

Schedule Plan User Space\[sn\_wsd\_spcmgmt\_schedule\_plan\_user\_space\]

</td><td>

Stores information about the user-to-space mapping and validation issues for Schedule Plans.

</td></tr><tr><td>

Space Allocation Type Change Tracker\[sn\_wsd\_spcmgmt\_space\_allocation\_type\_change\_tracker\]

</td><td>

Stores information about changes made to types of allocation, which can be reviewed to plan and edit scenarios.

</td></tr><tr><td>

KPI Configuration\[sn\_wsd\_spcmgmt\_kpi\_configuration\]

</td><td>

Stores information about the KPIs that are configured for Workplace Space Management.

</td></tr></tbody>
</table>**Parent Topic:**[Workplace Space Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/workplace-space-mgmt-references.md)

**Related topics**  


[Allocation types and their impact]()

[User roles for Space Planning in Workplace Space Management Workplace Space Management]()

[Properties installed with Workplace Space Management]()

[View by Configuration form]()

[KPI Configuration form]()

[Default KPIs installed with Workplace Space Management]()

