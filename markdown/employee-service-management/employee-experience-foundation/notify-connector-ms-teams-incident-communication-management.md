---
title: Use Notify connector for Microsoft Teams with Incident Communication Management
description: Enable the Notify integration for Incident Communications Management so you can start conference calls from a major incident record.Initiate a conference call in Microsoft Teams from an incident communication plan so you can discuss the resolution of an incident.Add a participant to a conference call on a task record from the incident communication plan.Mute a participant in a conference call to avoid unnecessary background disruption.End a conference call from an incident communication plan. Only the host bot exits the call; other participants stay until they disconnect.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/notify-connector-ms-teams-incident-communication-management.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Use Notify connector for Microsoft Teams, Use Microsoft Teams integration for Agent Experience, Use, ServiceNow for Microsoft Teams and Microsoft 365, Employee Center \(Pro\), Employee Service Management]
---

# Use Notify connector for Microsoft Teams with Incident Communication Management

Enable the Notify integration for Incident Communications Management so you can start conference calls from a major incident record.

The property **com.snc.iam.enable\_notify** must be enabled in Notify Properties to make calls from a major incident record.

1.  Navigate to **Notify** &gt; **Administration** &gt; **Notify Properties**.
2.  Select the option **Enable Notify integration for Incident Communications Management. Entering phone number in 'com.snc.iam.notify\_number' property is equivalent to setting this to true** \(com.snc.iam.enable\_notify\).

    Select and hold \(or right-click\) the "Enable Notify integration for Incident Communications Management. Entering phone number in 'com.snc.iam.notify\_number' property is equivalent to setting this to true" text and select **Edit Property** to view the property details.

3.  Select **Save**.

**Parent Topic:**[Use Notify connector for Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/c-agent-ex-use-nc.md)

## Start a conference call from an incident communication plan

Initiate a conference call in Microsoft Teams from an incident communication plan so you can discuss the resolution of an incident.

### Before you begin

Role required: incident\_communication\_manager

### Procedure

1.  Navigate to **All** &gt; **Incident Communications Management** &gt; **Open**.

2.  Open the relevant incident communication plan.

3.  Select the **Initiate Conference Call** related link.

4.  In the dialog box, select the participants for the conference.

5.  After you finalize the participant list, select **Start Call**.


### Result

A notification is sent to all the selected users in Microsoft Teams that a call is initiated. Each user can accept the call to join the conference call.

As the host, you can view the users who have answered the call.

## Add conference call participants from incident communication plan

Add a participant to a conference call on a task record from the incident communication plan.

### Before you begin

Role required: ia\_admin, or admin

### Procedure

1.  Navigate to **Incident Communications Management** &gt; **All**.

2.  Open the relevant incident communication plan.

3.  Select the **Conference** tab.

4.  Select \(+\) Participants under **Active Participants**.

5.  In the dialog box, select the participants to add to the conference call.

6.  Select **Add Participants**.


### Result

A notification is sent to all the selected users in Microsoft Teams that a call is initiated. Each user can accept the call to join the conference call.

As the host, you can view the users who have answered the call.

## Mute a participant in a conference call

Mute a participant in a conference call to avoid unnecessary background disruption.

### Before you begin

There must be an active conference call with one or more participants.

Role required: ia\_admin, or admin

### Procedure

1.  Navigate to **Incident Communications Management** &gt; **All**.

2.  Open the relevant incident communication plan.

3.  Select the **Conference** tab.

4.  Select **Mute** next to the participant to mute.


## End a conference call made through an incident record

End a conference call from an incident communication plan. Only the host bot exits the call; other participants stay until they disconnect.

### Before you begin

Role required: ia\_admin or admin

### Procedure

1.  Navigate to **Incident Communications Management** &gt; **All**.

2.  Open the relevant incident communication plan.

3.  Select the **Conference** tab.

4.  Select **End Conference Call**.


### Result

When you end a call, only the host \(bot\) exits the call. The other participants stay in the call until they manually disconnect. After the host \(bot\) exits the call, call details are no longer logged.

