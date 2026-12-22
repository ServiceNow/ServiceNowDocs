---
title: Using Notify with Incident Communications Management
description: Use Notify with incident communication plan to send SMS messages or start conference calls.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/c\_NotifyWithIncidentAlert.html
release: australia
product: Notify
classification: notify
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Using Notify, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Using Notify with Incident Communications Management

Use Notify with incident communication plan to send SMS messages or start conference calls.

Certain configuration steps are required to use Notify with an incident communication plan.

-   Both Notify and Incident Communications Management must be active.
-   Notify must be configured and able to initiate and receive phone calls and SMS messages.
-   The property **com.snc.iam.notify\_number** must be set to an active Notify number with outgoing voice and SMS capability.
-   This Notify number must belong to a number group configured with inbound and outbound conference call workflows.

**Note:** The Conference Call Group number group is configured with conference call workflows by default.

-   **[Initiate a conference call from an incident communication plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/t_IALaunchAConferenceCall.md)**  
Use Notify to initiate a conference call from an incident communication plan by inviting one or more users.
-   **[Join and end a conference call from incident communications management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/join-end-conference-call-from-icp.md)**  
After a conference call is initiated, join the call to participate in the discussion or end the call when the conference is no longer required.
-   **[Send communication updates for an incident communications plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/t_IASendSMSNotifications.md)**  
Update users on the latest communication on an incident through selected communication channels.

**Parent Topic:**[Using Notify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/using-notify.md)

**Related topics**  


[Incident Communications Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-service-management/c_IncidentAlertManagement.md)

[Numbers and number groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/c_NumberGroups.md)

[Using Notify for making conference calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/c_NotifyConferenceCalls.md)

