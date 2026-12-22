---
title: Close an incident communication plan
description: Close an incident communication plan after its execution or when it's no longer needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-communications-management/close-an-inci-comm-plan.html
release: brazil
product: Incident Communications Management
classification: incident-communications-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing incident communications, Incident Communications Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Close an incident communication plan

Close an incident communication plan after its execution or when it's no longer needed.

## Before you begin

Role required: itil, ia\_admin, or admin

## About this task

-   The business rule **Cascade Closure of ICPs** on the incident table controls the closure behavior for incident communication plans. Any user with the ia\_admin or admin role, or an itil user assigned to the plan, can close or cancel an incident communication plan.
-   If a user with the itil role closes or cancels a parent incident, all related incident communication plans are closed or canceled.

    **Note:** Use the incident management property **Close open Incident Communication Plans when Incident is closed or canceled** \(**com.snc.incident.incident\_alert.closure**\) to control this behavior.


## Procedure

1.  Navigate to **All** &gt; **Incident Communications Management** &gt; **Open**.

    **Note:** If the UI16 module link redirection feature is enabled in Service Operations Workspace \(SOW\) and the UI16 module supports the redirect configuration, navigating through UI16 paths automatically redirects you to the equivalent list or record pages in SOW instead of displaying the UI16 forms or lists. For more information, see [Redirect UI16 module links to Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/redirect-ui16-module-links-sow.md).

2.  Open the incident communication plan record that you want to close.

3.  In the **State** field, select **Closed**.

4.  Select **Save**.


**Parent Topic:**[Managing incident communications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-communications-management/working-with-inci-comm-mgmt.md)

