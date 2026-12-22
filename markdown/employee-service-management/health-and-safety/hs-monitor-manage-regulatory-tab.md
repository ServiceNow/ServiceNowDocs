---
title: Monitor and manage the Regulatory list for a chemical substance
description: Use the Regulatory tab on a chemical substance record to quickly assess regulatory conformance status, review regulations, and track upcoming and overdue regulatory obligations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety/hs-monitor-manage-regulatory-tab.html
release: brazil
product: Health and Safety
classification: health-and-safety
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Chemical management, Use, Health and Safety Environmental Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Monitor and manage the Regulatory list for a chemical substance

Use the Regulatory tab on a chemical substance record to quickly assess regulatory conformance status, review regulations, and track upcoming and overdue regulatory obligations.

## Before you begin

Role required: sn\_hs\_chm.manager

## About this task

The **Regulatory** tab provides a visual summary of a chemical substance’s regulatory conformance status. It displays a timeline of regulatory dates, compliance and overdue metrics, and a grouped list of regulations organized by regulatory list. Regulations fetched from the 3E server are read-only. Regulations created manually are editable.

The regulatory tab shows the conformance status through the regulatory list timeline, compliance, incoming, and overdue cards, and the regulations by regulatory list section.

\[Omitted image "hs-regulatory-tab-chem-substance.png"\] Alt text: regulatory tab in chemical substance record

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety Workspace**.

2.  Select **Environmental Management** \(\[Omitted image "icon-hs-envt-mgmt.png"\] Alt text: environmental management\) icon.

3.  In the **Chemical substance** list, select **All** and then open a record.

4.  Select the **Regulatory** tab.

    The tab displays cards that summarize the current regulatory compliance status.

5.  To retrieve the latest regulatory data from the 3E server, select **Sync Regulatory list**.

    For more information, see [Sync regulatory list regulations for a chemical substance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/hs-sync-regulatory-list-chemical-substance.md).

6.  Review the regulatory status and metrics using the following cards:

    |Cards|Description|
    |-----|-----------|
    |Regulatory list timeline|Timeline that displays regulations organized by in-force date, spanning past and future dates. Regulation clusters appear as numbered icons on the timeline.|
    |Compliance|Chart showing the distribution of regulations by compliance status. The number inside the chart shows the total regulation count. Select a segment to drill down to a filtered list of regulations by that status.|
    |Incoming|Count of regulations with an upcoming in-force date that have not yet been reviewed.|
    |Overdue|Count of regulations whose in-force date has passed and that have not been marked as compliant.|
    |Regulations by Regulatory List|Regulations grouped by regulatory list.|

7.  Use the filter and sort controls to refine the regulations displayed.

<table id="table_j4s_kfx_bjc"><thead><tr><th>

Controls

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Condition filter

</td><td>

One or more conditions to filter the regulations list. It displays the number of active conditions.You can apply a predefined filter based on 3E regulatory topics for example, chemical control, hazard classification, inventories, and toxicology to display only regulations associated with that specific regulatory domain.

</td></tr><tr><td>

Sort by

</td><td>

Regulations list is sorted by the selected field.

</td></tr><tr><td>

Regulatory list

</td><td>

Regulations are grouped or filtered by regulatory list name.

</td></tr><tr><td>

New

</td><td>

Manually add a regulation record.

</td></tr><tr><td>

Refresh

</td><td>

Regulations list is re-queried to display the latest data.

</td></tr></tbody>
</table>8.  Select a regulatory list group to expand it and view the individual regulation records it contains.

    The expanded view displays columns like regulatory list, topic, numeric value, phrase text, text value, date value, UOM \(Unit of measurement\), parameter, sub-parameter, scope, country, and region.

9.  Select a regulation record to open it and review the details fetched from 3E.

    A regulation record displays the parameters, thresholds, in-force dates, and authoring information.

10. In the Regulatory list record, set the compliance status in the **Compliance** field.

    When the regulatory list is retrieved from 3E, the **Compliance** field is set to **Non-compliant** by default.


**Parent Topic:**[Chemical management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/hs-using-chemical-management.md)

