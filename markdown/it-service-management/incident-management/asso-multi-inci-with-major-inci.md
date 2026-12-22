---
title: Associate multiple incidents with a major incident
description: You can associate one or more incidents with a major incident using the Actions menu.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-management/asso-multi-inci-with-major-inci.html
release: brazil
product: Incident Management
classification: incident-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Working on major incident management, Managing major incidents, Incident Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Associate multiple incidents with a major incident

You can associate one or more incidents with a major incident using the Actions menu.

## Before you begin

Role required: itil, sn\_incident\_write, or admin

## About this task

When a major incident occurs, there are usually multiple incidents created for the same issue and there might be multiple major incident candidates created for a single issue. All the incidents for a single issue can be associated with the appropriate major incident.

## Procedure

1.  Navigate to **All** &gt; **Incident** &gt; **Open**.

    **Note:** If the UI16 module link redirection feature is enabled in Service Operations Workspace \(SOW\) and the UI16 module supports the redirect configuration, navigating through UI16 paths automatically redirects you to the equivalent list or record pages in SOW instead of displaying the UI16 forms or lists. For more information, see [Redirect UI16 module links to Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/redirect-ui16-module-links-sow.md).

2.  Select the incidents to associate with a major incident.

3.  On the Actions menu, select **Link to Major Incident**.

    \[Omitted image "link-inci-to-major-inci.png"\] Alt text: Associate multiple incidents with a major incident

    **Note:** An incident that is already accepted as major incident can't be added to another major incident and is excluded from the incident list.

4.  In the Choose a Major Incident dialog box, select the major incident with which you want to associate the incidents.

5.  Select **OK**.

    The incidents are added as child incidents of the major incident.


**Parent Topic:**[Working on major incident management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-management/work-on-mim.md)

