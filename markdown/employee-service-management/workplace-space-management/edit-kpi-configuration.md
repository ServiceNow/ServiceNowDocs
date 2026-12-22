---
title: Edit, deactivate, or delete a KPI configuration
description: Change how a key performance indicator \(KPI\) is calculated or displayed in the Space Planning workspace, hide it, or remove it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/edit-kpi-configuration.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 1
keywords: [KPI configuration, deactivate KPI, delete KPI]
breadcrumb: [KPI configuration for Space Planning, Manage, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Edit, deactivate, or delete a KPI configuration

Change how a key performance indicator \(KPI\) is calculated or displayed in the Space Planning workspace, hide it, or remove it.

## Before you begin

Role required: sn\_wsd\_spcmgmt.admin

## About this task

Changes to a KPI configuration record apply to the details panel of the Space Planning workspace in Workplace Central.

## Procedure

1.  Navigate to **All** &gt; **Workplace Space Management** &gt; **Administration** &gt; **KPI Configuration**.

    When you create a configuration record under**Workplace Space Management** &gt; **Administration** &gt; **KPI Configuration** few dashboard widgets in Workplace Central draw metrics from the Utilization Vs Capacity data engine.

2.  On the KPI Configurations list, select the KPI configuration that you want to work with.

3.  Select the action that you want to perform.

<table id="choicetable_kpi_actions"><thead><tr><th align="left" id="d649063e132">

Action

</th><th align="left" id="d649063e135">

Steps

</th></tr></thead><tbody><tr><td id="d649063e141">

**Edit a KPI**

</td><td>

1.  On the KPI Configuration form, change the fields based on your requirement.

For a description of the field values, see [KPI Configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/kpi-configuration-form.md).

2.  Select **Update**.
 **Important:**

If you set the **Type** to SUM, AVG, or COUNT DISTINCT, select a **Computation field**. The combination of Type and Computation field must be unique across all KPI configurations. If a record with the same combination exists, the system doesn't save your changes and displays an error message.

</td></tr><tr><td id="d649063e186">

**Deactivate a KPI**

</td><td>

1.  Clear the **Active** check box.
2.  Select **Update**.
 The KPI no longer appears on the Space Planning details panel. The record stays in the list, so you can activate it again later.

</td></tr><tr><td id="d649063e213">

**Delete a KPI**

</td><td>

1.  On the KPI Configuration form, select **Delete**.
2.  If prompted, confirm the deletion.
 The record is removed from the KPI Configurations list.

</td></tr></tbody>
</table>
## Result

The Space Planning details panel reflects your change. KPIs are listed in order of their **Order** values.

For more information about KPIs, see [KPI configuration for Space Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/configurable-kpis-space-planning.md).

**Parent Topic:**[KPI configuration for Space Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/configurable-kpis-space-planning.md)

