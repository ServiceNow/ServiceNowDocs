---
title: Move conflicts for projects created via Excel upload
description: Review the conflicts and decide whether you want to resolve or ignore them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-central/excel-upload-conflicts.html
release: australia
product: Workplace Central
classification: workplace-central
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Reference, Workplace Central, Workplace Service Delivery, Employee Service Management]
---

# Move conflicts for projects created via Excel upload

Review the conflicts and decide whether you want to resolve or ignore them.

If you create a move project from an excel file, the Move information table displays the business and data conflicts. You can review the conflicts to decide whether you want to resolve or ignore them. You can also remove the move record from the table.

<table id="table_fhh_vdy_rfc"><thead><tr><th>

Conflict

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Missing required data

</td><td>

The record doesn't contain information for the specified mandatory columns.-   Employee name
-   Employee email
-   From building
-   From floor
-   From space
-   To building
-   To floor
-   To space

</td></tr><tr><td>

Invalid/Non existent Employee

</td><td>

The user name isn't available in the system.

</td></tr><tr><td>

Invalid/Non existent email

</td><td>

The email address isn't available in the system.

</td></tr><tr><td>

Incorrect to building/floor/space

</td><td>

The building, floor, or space that the user is moving to is incorrect or invalid.

</td></tr><tr><td>

Incorrect from building/floor/space

</td><td>

The building, floor, or space that the user is moving from is incorrect or invalid.

</td></tr><tr><td>

Same source and destination

</td><td>

The From and To location of the record is the same.

</td></tr></tbody>
</table><table id="table_wls_gyx_rfc"><thead><tr><th>

Conflict

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Inactive Destination

</td><td>

The location record of the selected destination is inactive.

</td></tr><tr><td>

Occupied Destination

</td><td>

The selected destination is already occupied by another user.

</td></tr><tr><td>

Allocation Mismatch

</td><td>

The user's allocation doesn't match the allocation of the selected destination.For more information about allocations, see [Allocate a cost center, department, or workplace entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-space-management/add-cost-center-department-floor.md).

</td></tr><tr><td>

Flexible Destination

</td><td>

The selected destination is a flexible or shared location, not a fixed assignment.For more information about flexible and permanent spaces, see [Configure a workspace or desk as flexible or permanent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-space-management/assign-a-flex-perm-space.md).

</td></tr><tr><td>

Capacity Exceeded

</td><td>

The selected destination exceeds its capacity when the move is completed.For more information about defining the capacity of a location, see [Define the capacity of workplace areas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-core/define-capacity-of-workplace-areas-wsd.md).

</td></tr><tr><td>

Duplicate destination location

</td><td>

If the uploaded Excel sheet has the same location listed in two different rows, this conflict will occur.

</td></tr></tbody>
</table>**Parent Topic:**[Workplace Central reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/workplace-central-references.md)

**Related topics**  


[Components installed with Workplace Central]()

[Space Optimization - Key features and actions]()

[Workplace Central Event planner]()

[Scenario and Building - Views, states, settings, and key features]()

[Space request approvals, states, actions, and key features]()

[Move management key features and actions]()

[Case Management - Key features, Actions &amp; Case details]()

[Schedule Plan details form]()

[Scenario details form]()

[Space Deployment Plan]()

[User Deployment Plan]()

[Excel column lengths for move projects]()

[Workplace Central troubleshooting]()

[Workplace Task form - Space Assignment task]()

[Neighborhood User Assignment Rule form]()

[User Workplace Profile form]()

[Workplace entity features in Workplace Central]()

[Open and restricted neighborhoods]()

[Resolving custom variant issues in Workplace Central]()

