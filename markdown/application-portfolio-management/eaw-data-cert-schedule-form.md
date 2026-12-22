---
title: Schedule form
description: Timing and frequency settings for running the certification task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/eaw-data-cert-schedule-form.html
release: australia
topic_type: reference
last_updated: "2026-07-03"
reading_time_minutes: 1
breadcrumb: [Form field information for Enterprise Architecture Workspace, Reference, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Schedule form

Timing and frequency settings for running the certification task.

<table id="table_yxp_gsr_dzb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Schedule

</td><td>

Recurring schedule for how often and when to run the task. The **On demand** option doesn't set any recurring schedule for running the policy.

 Your setting determines which other fields appear on the form.

</td></tr><tr><td>

Start time

</td><td>

Time in the day to start running the policy.

</td></tr><tr><td>

Day of the week

</td><td>

Day of the week to run the policy.

</td></tr><tr><td>

On

</td><td>

Day of the month to run the policy.

</td></tr><tr><td>

Start day and time

</td><td>

Date and time of first run of the policy.

</td></tr><tr><td>

Run policy scheduled job as

</td><td>

User account that the scheduled job impersonates when it runs the certification policy. The list displays only users who have been granted the **Run as** privilege for scheduled jobs. If the list is empty, ask your system administrator to assign the required privilege to the appropriate user accounts. **Note:**

-   The base system provides an out-of-box service account named DataManager Job Runner for this purpose. Using a dedicated service account rather than a personal user account helps ensure that certification tasks run consistently even if individual user accounts are deactivated. For more information, see [Components related to CMDB Data Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/components-cmdb-data-manager.md).
-   To run certification policies on tables that are not rooted in the CMDB, the service account in this field must have the **sn\_apm.apm\_analyst** role. Without this role, the scheduled job does not create certification tasks for non-CMDB tables. If you are using the out-of-box DataManager Job Runner account, ask your system administrator to assign the **sn\_apm.apm\_analyst** role to that account.

</td></tr></tbody>
</table>**Parent Topic:**[Form field information for Enterprise Architecture Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-form-field-information.md)

