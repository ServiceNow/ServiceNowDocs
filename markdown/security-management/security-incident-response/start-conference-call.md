---
title: Start a conference call
description: Start a conference call from a task or a major security by inviting one or more users to join a conference call. The conference call would start only when at least two participants join.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/start-conference-call.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Major Security Incident Management Conference Call Integration, Integrate, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Start a conference call

Start a conference call from a task or a major security by inviting one or more users to join a conference call. The conference call would start only when at least two participants join.

## Before you begin

Role required: sn\_msi.workspace\_manager

Make sure you’ve done the following on the ServiceNow® instance:

-   Installed and activated the Notify plugin \(com.snc.notify\).
-   Installed the Notify UI Components for Configurable Workspaces app.
-   Installed and activated the Visual Task Board plugin \(com.devsnc.snb\_vtb\).

For more information, see [Request IntegrationHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/request-ih-overview.md).

## About this task

The call participants can include the following:

-   Users who have been assigned specific responsibilities.
-   Ad hoc or on-demand contacts
-   Other third-party contacts

## Procedure

1.  Navigate to **Workspaces** &gt; **Major Security Incident Management**.

2.  From the Major Security Incident list, select a major security incident.

3.  Select the **Start a conference call** action.

4.  You can also start a conference call by selecting the \[Omitted image "msim-conf-call-icon.png"\] Alt text: Conference call icon on the right-context menu and selecting the + icon.

    The Start conference call pop-up appears.

    \[Omitted image "msim-conf-call.png"\] Alt text: MSIM Conference call option on the major security incident

5.  In the Conference bridge field, choose a **Conference bridge** that you want to connect from.

    For example, Microsoft Teams, Zoom, or Cisco Webex.

6.  In the Title field, provide a title that describes the reason for the conference call.

7.  In the Add participants field, select the participants for the conference call.

    You can use the search option to find and add the required participants or select the participants from the **Recommendations** list, which provides participant recommendations to add to the conference call.

    The user \(host\) who initiates the conference call is automatically added to the list of selected participants. All the users associated with the major security incident are available by default under the **Recommendations** list.

    **Note:** Make sure the participants that you select have a valid email address.

    \[Omitted image "msim-start-conf-call.png"\] Alt text: Steps to start a conference call for the major security incident

8.  After selecting the participants, provide a brief description of the reason for starting the conference call in the Description field.

    The description that you provide will be added to the conference record.

9.  After the participant list is finalized, select **Start**.

    The conference call starts in the selected conference bridge. All the participants are notified through email, and they're also notified through the respective conference bridge that was selected.

10. Select the **Click here** option on top of the major security incident to join the conference call.

    The participants can use the link from the email notification or the notification from the selected conference bridge to join the call.

11. Open the associated major security incident to view the conference call details.

    When the final participant leaves the conference, the conference call ends or select **End call** to end the conference call.


**Parent Topic:**[Major Security Incident Management Conference Call Integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/integrate-msim-conference-calls.md)

**Related topics**  


[Add participants to a conference call]()

[Mute participants in a conference call]()

[View conference call details]()

[Integrate MSIM Conference Calls with Microsoft Teams]()

[Integrate MSIM Conference Calls with Zoom]()

[Integrate MSIM Conference Calls with Cisco Webex]()

