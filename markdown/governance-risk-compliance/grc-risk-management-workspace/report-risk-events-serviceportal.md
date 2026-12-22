---
title: Report risk events from the Service Portal
description: When you identify any event that might have a financial or non financial impact on your organization, report it from the Service Portal. You can also report any event that has already occurred with a financial or non financial impact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/report-risk-events-serviceportal.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use Risk Events, Use, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Report risk events from the Service Portal

When you identify any event that might have a financial or non financial impact on your organization, report it from the Service Portal. You can also report any event that has already occurred with a financial or non financial impact.

## Before you begin

Role required: ServiceNow user

## About this task

You can log your risk event under any of the following event types:

-   Risk event with financial impact
-   Risk event with non-financial impact

## Procedure

1.  In the Service Portal, click **Catalog** &gt; **Browse by Categories**.

2.  Select **Governance Risk and Compliance** and then click **Report Risk Event**.

3.  On the form, fill in the following fields:

<table id="table_epy_qrq_f5"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Title

</td><td>

Enter the title of the risk event reported.

</td></tr><tr><td>

Description

</td><td>

Enter the description of the risk event reported.

</td></tr><tr><td>

Show my entities only

</td><td>

When selected, only the entities owned by you are displayed. This value is taken from the **Owner** field on the **Entity** form. By default, this option is selected.

</td></tr><tr><td>

Entity where the event occurred

</td><td>

Select the entity that will absorb or report the loss. Select only one entity from the list.

</td></tr><tr><td>

Other entities affected

</td><td>

Select other related entities that are affected by the event.**Note:** You can select more than one entity.

</td></tr><tr><td>

Event type

</td><td>

Select one of the following:-   Financial Impact- This indicates that the event has an associated financial loss. Enter the amount in your local currency.
-   Non-financial Impact- This indicates that while the event does not have any financial loss, it does have a non-financial impact on the organization. For example, a non-financial impact can be negative market news or a decline in employee morale.


</td></tr><tr><td>

Currency

</td><td>

Select the currency for the loss. This field appears only when the event type is Financial.

</td></tr><tr><td>

Date of discovery

</td><td>

Select the date when the risk event was discovered.

</td></tr><tr><td>

How was the event discovered

</td><td>

Select how the event was discovered. For example, if the risk event was reported by a customer, select **Customer Feedback/Complaint**.

</td></tr><tr><td>

Root cause

</td><td>

Enter your analysis for the cause of the event. For example, if a fire occurs in a server room, the root cause may be an increase in temperature or an electrical short circuit.

</td></tr><tr><td>

Action taken

</td><td>

Enter what was done to reduce the impact of this risk event. For example, if the fire in the server room was caused by an electrical short circuit, then the action taken is a replacement of the defective equipment.

</td></tr></tbody>
</table>4.  Select **Submit**.

5.  To view all the risk events you have reported, navigate to **GRC &gt; My Risk Events**.


## Result

The risk event is created in the system and is ready to be analyzed by the risk manager. When an action is taken on the event, you will receive notifications on the status. You can respond to queries or track the status of the event during its life cycle.

**Parent Topic:**[Use Risk Events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/use-risk-events.md)

