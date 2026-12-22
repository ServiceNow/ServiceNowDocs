---
title: Initiate a chat from Sidebar in Service Operations Workspace
description: Initiate a Sidebar chat to work towards the resolution of an incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/initate-sidebar-chat-sow.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Collaboration in Service Operations Workspace, Managing IT services in your organization, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Initiate a chat from Sidebar in Service Operations Workspace

Initiate a Sidebar chat to work towards the resolution of an incident.

## About this task

You can integrate Slack and Microsoft Teams with Sidebar. For more information about configuring Sidebar, see [Sidebar](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/sidebar-landing.md).

## Before you begin

Role required: itil

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Operations Workspace**.

2.  From the navigation list, select **List**.

3.  Navigate to **Incidents** &gt; **Open**.

4.  Select an incident.

5.  Select **Collaborate** from the contextual side panel.

6.  Select the **Chat** tab, and then select the plus \(+\) icon.

7.  Select **Start Sidebar discussion**.

8.  On the form, fill in the fields.

<table id="table_hs5_cbp_byb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Subject

</td><td>

Option to provide a title for the sidebar discussion.

 **Note:** The chat count is displayed at the beginning of the subject.

</td></tr><tr><td>

Add participants

</td><td>

Options to add participants for the sidebar discussion.**Note:**

If On-Call Scheduling is defined for a group, only members who are on-call are added as participants. If it is not set up, then all members of the group are included as participants.

Additionally, if On-Call Scheduling is active, and no members are available in a shift, no one is added to the chat.

The Sidebar discussion is applicable only for incident, change, and problem.

</td></tr><tr><td>

Include a brief message for participants

</td><td>

Provide a brief summary about the issue to be discussed in the sidebar discussion.

</td></tr></tbody>
</table>9.  Select **Start discussion**.

    **Note:** If the caller doesn't read the messages within 24 hours, an email is sent as a reminder to view the messages and resume the discussion.


**Parent Topic:**[Collaboration in Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/collaboration-sow.md)

